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

The catalogue, cart, user, shipping, and payment deployments use three probe types:

- **Startup probe:** waits for slow application startup before liveness and readiness checks begin.
- **Readiness probe:** removes an unhealthy pod from Service endpoints.
- **Liveness probe:** restarts a container that stops responding.

The probes call `/health` on the container's named HTTP port. Typical timings allow up to 300 seconds for startup, check readiness every 5 seconds, and check liveness every 10 seconds.

The frontend also exposes nginx `/health`, using nginx stub status.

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
