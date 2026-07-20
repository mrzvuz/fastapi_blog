# Kubernetes (K8s) Cheat Sheet

> A practical reference for using **Kubernetes** to deploy, scale, and manage containerized applications.

---

# Table of Contents

1. What is Kubernetes?
2. Why Kubernetes?
3. Kubernetes Architecture
4. Installing kubectl
5. Installing kind
6. Installing k9s
7. Cluster Information
8. Pods
9. Deployments
10. ReplicaSets
11. Services
12. Namespaces
13. ConfigMaps
14. Secrets
15. Volumes
16. Persistent Volumes
17. Ingress
18. Jobs & CronJobs
19. Scaling
20. Rolling Updates
21. Debugging
22. YAML Structure
23. Useful Commands
24. Best Practices
25. Common Errors

---

# What is Kubernetes?

Kubernetes (K8s) is a container orchestration platform.

Instead of managing individual Docker containers, Kubernetes manages entire applications composed of many containers.

Responsibilities:

- Scheduling
- Scaling
- Self-healing
- Networking
- Storage
- Rolling updates
- Service discovery

---

# Docker vs Kubernetes

Docker

```
Runs containers
```

Kubernetes

```
Manages containers
```

Think of Docker as building a car.

Think of Kubernetes as managing an entire fleet.

---

# Kubernetes Architecture

```
                kubectl
                    │
                    ▼
             API Server
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
 Scheduler     Controller      etcd
                    │
                    ▼
          Worker Nodes
                    │
             ┌──────┴──────┐
             ▼             ▼
            Pod           Pod
```

---

# Core Components

| Component | Purpose |
|------------|----------|
| API Server | Kubernetes entry point |
| Scheduler | Chooses node |
| etcd | Cluster database |
| Controller Manager | Maintains desired state |
| kubelet | Runs on every node |
| kube-proxy | Networking |

---

# Install kubectl

macOS

```bash
brew install kubectl
```

Version

```bash
kubectl version --client
```

---

# Install kind

```bash
brew install kind
```

Create cluster

```bash
kind create cluster
```

Delete cluster

```bash
kind delete cluster
```

---

# Install k9s

```bash
brew install k9s
```

Launch

```bash
k9s
```

---

# Cluster Information

```bash
kubectl cluster-info
```

Nodes

```bash
kubectl get nodes
```

Current context

```bash
kubectl config current-context
```

Contexts

```bash
kubectl config get-contexts
```

---

# Pods

List

```bash
kubectl get pods
```

Wide output

```bash
kubectl get pods -o wide
```

Describe

```bash
kubectl describe pod POD_NAME
```

Delete

```bash
kubectl delete pod POD_NAME
```

Logs

```bash
kubectl logs POD_NAME
```

Shell

```bash
kubectl exec -it POD_NAME -- bash
```

---

# Pod YAML

```yaml
apiVersion: v1

kind: Pod

metadata:

  name: nginx

spec:

  containers:

    - name: nginx

      image: nginx
```

Apply

```bash
kubectl apply -f pod.yaml
```

---

# Deployments

List

```bash
kubectl get deployments
```

Create

```bash
kubectl create deployment nginx --image=nginx
```

Describe

```bash
kubectl describe deployment nginx
```

Delete

```bash
kubectl delete deployment nginx
```

---

# ReplicaSets

Show

```bash
kubectl get rs
```

Deployment manages ReplicaSets automatically.

---

# Scaling

```bash
kubectl scale deployment nginx \
--replicas=5
```

---

# Services

List

```bash
kubectl get svc
```

Expose

```bash
kubectl expose deployment nginx \
--type=NodePort \
--port=80
```

Service Types

```
ClusterIP

NodePort

LoadBalancer

ExternalName
```

---

# Namespaces

List

```bash
kubectl get namespaces
```

Create

```bash
kubectl create namespace dev
```

Use

```bash
kubectl get pods -n dev
```

---

# ConfigMaps

Create

```bash
kubectl create configmap app-config \
--from-literal=DEBUG=true
```

List

```bash
kubectl get configmaps
```

---

# Secrets

Create

```bash
kubectl create secret generic db-secret \
--from-literal=password=secret
```

List

```bash
kubectl get secrets
```

---

# Volumes

Persistent storage attached to Pods.

---

# Persistent Volume

```
PV

↓

PVC

↓

Pod
```

---

# Ingress

Routes external traffic into the cluster.

```
Internet

↓

Ingress

↓

Service

↓

Pod
```

---

# Jobs

Run once

```bash
kubectl create job backup \
--image=busybox
```

---

# CronJobs

Scheduled jobs

```yaml
schedule: "0 2 * * *"
```

---

# Rolling Update

```
Old Pods

↓

New Pods

↓

No Downtime
```

Restart

```bash
kubectl rollout restart deployment nginx
```

Status

```bash
kubectl rollout status deployment nginx
```

Undo

```bash
kubectl rollout undo deployment nginx
```

---

# Debugging

Events

```bash
kubectl get events
```

Describe

```bash
kubectl describe pod POD
```

Logs

```bash
kubectl logs POD
```

Previous logs

```bash
kubectl logs POD --previous
```

---

# Apply

```bash
kubectl apply -f deployment.yaml
```

Delete

```bash
kubectl delete -f deployment.yaml
```

---

# Port Forward

```bash
kubectl port-forward pod/POD_NAME 8080:80
```

---

# YAML Structure

```
apiVersion

kind

metadata

spec

status
```

---

# Labels

```yaml
labels:

  app: fastapi
```

Query

```bash
kubectl get pods \
-l app=fastapi
```

---

# Common Resources

```
Pod

Deployment

Service

ConfigMap

Secret

Namespace

Ingress

Job

CronJob

PersistentVolume

PersistentVolumeClaim
```

---

# Useful Commands

```bash
kubectl get all
```

```bash
kubectl get pods
```

```bash
kubectl get deployments
```

```bash
kubectl get svc
```

```bash
kubectl describe pod POD
```

```bash
kubectl logs POD
```

```bash
kubectl exec -it POD -- bash
```

```bash
kubectl apply -f file.yaml
```

```bash
kubectl delete -f file.yaml
```

---

# k9s Shortcuts

| Key | Action |
|------|---------|
| `:` | Command mode |
| `/` | Search |
| `l` | Logs |
| `d` | Describe |
| `e` | Edit |
| `s` | Shell |
| `Ctrl+d` | Delete |
| `Esc` | Back |

---

# Typical FastAPI Deployment

```
Docker Image

↓

Deployment

↓

Pods

↓

Service

↓

Ingress

↓

Users
```

---

# Best Practices

- Use Deployments instead of standalone Pods.
- Store configuration in ConfigMaps.
- Store secrets in Secrets.
- Use Namespaces for environments.
- Define resource requests and limits.
- Use readiness and liveness probes.
- Keep manifests in Git.
- Prefer `kubectl apply` over `create` for iterative development.
- Label resources consistently.
- Monitor cluster health regularly.

---

# Common Errors

### ImagePullBackOff

Container image cannot be pulled.

---

### CrashLoopBackOff

Application starts then crashes repeatedly.

---

### Pending

Pod cannot be scheduled.

---

### ErrImagePull

Incorrect image name or authentication problem.

---

### ContainerCreating

Volume or network still being created.

---

# Kubernetes Object Hierarchy

```
Cluster

↓

Node

↓

Namespace

↓

Deployment

↓

ReplicaSet

↓

Pod

↓

Container
```

---

# Docker vs Kubernetes

| Docker | Kubernetes |
|----------|------------|
| Builds images | Runs clusters |
| Runs containers | Runs Pods |
| Dockerfile | YAML manifests |
| docker run | kubectl apply |
| docker ps | kubectl get pods |

---

# Remember

Kubernetes has five primary responsibilities:

1. Schedule containers across nodes.
2. Automatically recover failed containers.
3. Scale applications up and down.
4. Expose applications through networking.
5. Perform rolling updates with minimal downtime.

Docker packages your application. Kubernetes keeps it running reliably at scale.