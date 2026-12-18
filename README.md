# Kubernetes Health and Volume Demo

This repository contains Kubernetes manifests for the RoboShop microservices application. It demonstrates how to deploy a frontend, backend APIs, databases, messaging infrastructure, ConfigMaps, Secrets, probes, resource limits, and a LoadBalancer service in the `roboshop` namespace.

## Architecture

The frontend exposes the application through an nginx LoadBalancer. nginx routes `/api/*` requests to backend services over cluster-internal DNS.

| Component | Kubernetes kind | Service port | Purpose |
| --- | --- | --- | --- |
| Frontend | Deployment + LoadBalancer | 80 | Serves the web application and proxies API requests |
| Catalogue | Deployment + ClusterIP | 8080 | Product catalogue; uses MongoDB |
| User | Deployment + ClusterIP | 8080 | User data; uses MongoDB and Redis |
| Cart | Deployment + ClusterIP | 8080 | Shopping cart; uses Redis and Catalogue |
| Shipping | Deployment + ClusterIP | 8080 | Shipping calculations; uses Cart and MySQL |
| Payment | Deployment + ClusterIP | 8080 | Payment processing; uses Cart, User, and RabbitMQ |
| MongoDB | Deployment + ClusterIP | 27017 | Catalogue and user data |
| Redis | Deployment + ClusterIP | 6379 | Cart and user session/cache data |
| MySQL | Deployment + ClusterIP | 3306 | Shipping data |
| RabbitMQ | Deployment + ClusterIP | 5672 | Payment message queue |

## Request Flow

```text
User
  |
  v
Frontend LoadBalancer :80
  |
  +-- /api/catalogue/ -> catalogue:8080 -> mongodb:27017
  +-- /api/user/      -> user:8080      -> mongodb:27017
  +-- /api/cart/      -> cart:8080      -> redis:6379
  +-- /api/shipping/  -> shipping:8080  -> cart:8080 + mysql:3306
  +-- /api/payment/   -> payment:8080   -> cart:8080 + user:8080 + rabbitmq:5672
```

All components are intended to run in the `roboshop` namespace.

## Health Probes

Kubernetes probes run periodic checks against containers. The catalogue, cart, user, shipping, and payment deployments use HTTP health checks to call `/health` on the container's named port.

| Probe | Purpose | Pod behavior when unhealthy | Typical settings |
| --- | --- | --- | --- |
| Startup | Give the application time to initialize before other probes start | Kubernetes does not start readiness or liveness checks until this probe succeeds | `periodSeconds: 10`, `failureThreshold: 30` allows up to 300 seconds |
| Readiness | Check whether the container can serve requests | Kubernetes removes the Pod from Service endpoints; the container is not restarted | `periodSeconds: 5`, `failureThreshold: 3`, `successThreshold: 1` |
| Liveness | Detect a container that is running but deadlocked or unable to respond | Kubernetes restarts the container after repeated failures | `periodSeconds: 10`, `failureThreshold: 3`, `successThreshold: 1` |

The probe configuration follows this pattern:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: <named-container-port>
  periodSeconds: 10
  failureThreshold: 30
  timeoutSeconds: 2

readinessProbe:
  httpGet:
    path: /health
    port: <named-container-port>
  periodSeconds: 5
  failureThreshold: 3
  successThreshold: 1
  timeoutSeconds: 2

livenessProbe:
  httpGet:
    path: /health
    port: <named-container-port>
  periodSeconds: 10
  failureThreshold: 3
  successThreshold: 1
  timeoutSeconds: 2
```

Probe settings control detection, not recovery speed. `timeoutSeconds` limits one check; `periodSeconds` controls the interval; `initialDelaySeconds` delays the first check; `failureThreshold` determines how many consecutive failures trigger an action. A startup probe failure is handled according to the container restart policy, and liveness and readiness checks remain disabled until startup succeeds.

The frontend exposes nginx `/health` using the nginx `stub_status` module. It is useful for HTTP-level and load-balancer checks, but the frontend Deployment in this repository does not currently define Kubernetes liveness or readiness probes.

### Check probe status

```bash
# Show readiness and container restarts
kubectl get pods -n roboshop

# Inspect probe failures and events
kubectl describe pod <pod-name> -n roboshop
kubectl get events -n roboshop --sort-by=.lastTimestamp

# Test a probe endpoint inside a running container
kubectl exec -n roboshop <pod-name> -- wget -qO- http://localhost:<container-port>/health

# Test the frontend health endpoint
curl http://<EXTERNAL-IP>/health
```

Common probe failures include an application that starts later than `failureThreshold * periodSeconds`, an incorrect `/health` path or port, a short timeout, or a container that cannot accept local HTTP requests.

## Volumes and Configuration Storage

Kubernetes volumes give containers access to configuration and other filesystem data. A volume mount is separate from an environment variable and is commonly used when an application expects a configuration file at a specific path.

| Storage type | Repository usage | Persistence |
| --- | --- | --- |
| ConfigMap | Frontend nginx configuration; service host/port environment variables | Data is stored in the cluster and is not container filesystem storage |
| Secret | RabbitMQ and MySQL credentials | Data is stored in the cluster and should be protected with RBAC and encryption at rest |
| `emptyDir` | Not currently configured | Ephemeral; data is deleted when the Pod is removed |
| PersistentVolumeClaim | Not currently configured | Durable storage that can survive Pod replacement |

The frontend ConfigMap contains `nginx.conf`. The intended mount uses the ConfigMap volume as a file at `/etc/nginx/nginx.conf`:

```yaml
containers:
  - name: frontend
    volumeMounts:
      - name: nginx-conf
        mountPath: /etc/nginx/nginx.conf
        subPath: nginx.conf
        readOnly: true

volumes:
  - name: nginx-conf
    configMap:
      name: frontend
```

ConfigMaps and Secrets are also injected with `envFrom` in the application manifests. For example, `configMapRef` supplies values such as service hostnames, while `secretRef` supplies RabbitMQ credentials. `envFrom` is appropriate for environment variables; use a volume mount when a workload needs a file or directory.

The MongoDB, MySQL, and Redis manifests do not currently define PersistentVolumeClaims or persistent volume mounts. Their data is therefore ephemeral: restarting a container may retain data in the writable container layer, but replacing or recreating the Pod can lose it. A production deployment should add a `PersistentVolumeClaim` and mount it to the database's documented data directory, for example with a `volumeMounts` entry in the database container and a matching `volumes[].persistentVolumeClaim.claimName` entry in the Pod spec.

To inspect configuration storage in the cluster:

```bash
kubectl get configmaps,secrets -n roboshop
kubectl describe configmap frontend -n roboshop
kubectl exec -n roboshop <frontend-pod-name> -- ls -l /etc/nginx/nginx.conf
kubectl exec -n roboshop <frontend-pod-name> -- cat /etc/nginx/nginx.conf
```

## Configuration and Secrets

- ConfigMaps provide service discovery names and application environment variables.
- Kubernetes Secrets store RabbitMQ credentials and MySQL-related configuration.
- The frontend mounts its nginx configuration from a ConfigMap.
- MongoDB and RabbitMQ use their custom container images from `vnreddy1234`.
- Redis uses the public `redis:7.4.12` image and RabbitMQ uses `rabbitmq:3.13`.

## Prerequisites

- A Kubernetes cluster
- `kubectl` configured for the cluster
- A LoadBalancer implementation, such as a cloud provider load balancer
- Network access to the container images

## Deployment

Create the namespace and then apply the manifests:

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f mongodb/manifest.yaml
kubectl apply -f mysql/manifest.yaml
kubectl apply -f redis/manifest.yaml
kubectl apply -f rabbitmq/manifest.yaml
kubectl apply -f catalogue/manifest.yaml
kubectl apply -f user/manifest.yaml
kubectl apply -f cart/manifest.yaml
kubectl apply -f shipping/manifest.yaml
kubectl apply -f payment/manifest.yaml
kubectl apply -f frontend/manifest.yaml
```

You can apply the repository in one pass after correcting any manifest validation issues:

```bash
kubectl apply -f .
kubectl apply -R -f cart catalogue frontend mongodb mysql payment rabbitmq redis shipping user
```

The two commands above are alternatives. `kubectl apply -f .` only applies files directly in the repository root, so the recursive command is needed for component directories.

## Verify the Deployment

```bash
# List resources in the namespace
kubectl get all -n roboshop

# Check pod and container status
kubectl get pods -n roboshop
kubectl describe pods -n roboshop

# Check frontend external access
kubectl get service frontend -n roboshop
```

If `EXTERNAL-IP` is assigned, open `http://<EXTERNAL-IP>/`. The nginx health endpoint is available at `http://<EXTERNAL-IP>/health`.

## Manifest Status

Some manifests contain Kubernetes field-name or indentation mistakes, for example misspelled keys such as `matadata`, `repicas`, `matchlabels`, `labes`, `tire`, `metatdata`, `namae`, `envfFrom`, and `configMapRef` inside `envFrom`.

Correct these manifest errors before relying on the recursive deployment commands. The intended structure is already represented by the object names and labels in this README.

Useful validation before deployment:

```bash
kubectl apply --dry-run=client --validate=true -f 01-namespace.yaml
kubectl apply --dry-run=client --validate=true -R -f .
```

## Cleanup

```bash
kubectl delete namespace roboshop
```
