# Kubernetes Deployment Examples

This repository contains Kubernetes YAML manifests for deploying Nginx applications.

## Files Overview

### 1. `deployment.yaml`
A Kubernetes Deployment configuration that creates 3 replicas of an Nginx container.

**Features:**
- 3 replicas for high availability
- Nginx container running on port 80
- Environment variable `POD_NAME` injected from pod metadata
- Custom startup script that displays the pod name in the index.html

**Usage:**
```bash
kubectl apply -f deployment.yaml
```

### 2. `pod-deployment.yaml`
A simple Pod definition for a single Nginx container.

**Features:**
- Single Nginx pod
- Container port 80 exposed

**Usage:**
```bash
kubectl apply -f pod-deployment.yaml
```

### 3. `pod-service.yaml`
A Kubernetes Service of type NodePort that exposes the Nginx application.

**Features:**
- Service type: NodePort
- Port: 80
- Target port: 80
- Node port: 30080
- Selects pods with label `app: nginx`

**Usage:**
```bash
kubectl apply -f pod-service.yaml
```

## Quick Start

1. **Deploy the application:**
   ```bash
   kubectl apply -f deployment.yaml
   ```

2. **Expose the service:**
   ```bash
   kubectl apply -f pod-service.yaml
   ```

3. **Check deployment status:**
   ```bash
   kubectl get deployments
   kubectl get pods
   kubectl get services
   ```

4. **Access the application:**
   - If using NodePort, access via `<node-ip>:30080`
   - Or use port-forward:
     ```bash
     kubectl port-forward service/my-service 8080:80
     ```
     Then access at `http://localhost:8080`

## Prerequisites

- Kubernetes cluster (local or cloud)
- `kubectl` CLI tool installed and configured

## Clean Up

To remove all resources:
```bash
kubectl delete -f deployment.yaml
kubectl delete -f pod-service.yaml
kubectl delete -f pod-deployment.yaml
```

## Notes

- The deployment uses the `nginx:latest` image
- The service selects pods with the label `app: nginx`
- NodePort 30080 is used for external access (ensure this port is available)

