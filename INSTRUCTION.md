# ToDo App Kubernetes Deployment

## Prerequisites
- Kubernetes cluster (minikube, kind, etc.)
- kubectl configured

## Apply Manifests

Apply all manifests in the `.infrastructure` folder:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod.yml
