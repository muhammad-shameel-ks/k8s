# K8s Self-Hosted Services

A collection of Kubernetes manifests for deploying and managing self-hosted infrastructure services. This repository focuses on lightweight, high-availability deployments for home lab or small-scale production environments.

## Services

### 🛡️ Pi-hole
A network-wide ad and tracker blocker.
- **Image**: `pihole/pihole:latest`
- **DNS Port**: `53` (UDP)
- **Web Admin**: `8080` (TCP)
- **Storage**: `1Gi` PVC for persistent configuration.

### ⚡ PocketBase
An open-source backend for SaaS and mobile apps in one file.
- **Image**: `ghcr.io/muchobien/pocketbase:latest`
- **API Port**: `8090` (TCP)
- **Storage**: `1Gi` PVC for database and uploaded files.

### 🚀 K8s Demo App
A demonstration Vite application deployed via CI/CD.
- **Image**: `mallubeast/k8s-demo:latest`
- **Port**: `3000` (TCP) via LoadBalancer.
- **CI/CD**: Automatically builds and deploys via GitHub Actions and Tailscale.

## Architecture

The services are deployed as standard `Deployments` with persistent storage provided via `PersistentVolumeClaims`. 

- **Pi-hole** uses a `LoadBalancer` service type to ensure high-performance DNS resolution and easy access to the web interface.
- **PocketBase** is exposed via `NodePort`, making it suitable for internal network access or integration with an Ingress controller.

## Prerequisites

- A running Kubernetes cluster (v1.20+).
- A configured **StorageClass** that supports dynamic provisioning (default `accessModes: ["ReadWriteOnce"]`).
- (For Pi-hole) A **LoadBalancer** provider (e.g., [MetalLB](https://metallb.universe.tf/)) to assign external IPs to the DNS service.

## Installation

Apply the manifests to your cluster using `kubectl`:

### Deploy Pi-hole
```bash
kubectl apply -f pihole.yaml
```

### Deploy PocketBase
```bash
kubectl apply -f pocketbase.yaml
```

### Deploy K8s Demo
```bash
kubectl apply -f k8s-demo/k8s/deploy.yaml
```

## Management

### Check Deployment Status
```bash
kubectl get deployments
kubectl get pods
```

### Access Services
- **Pi-hole Web**: `http://<LoadBalancer-IP>:8080/admin`
- **PocketBase Admin**: `http://<Node-IP>:8090/_/`
- **K8s Demo App**: `http://<LoadBalancer-IP>:3000`

## CI/CD
The `k8s-demo` application is automatically deployed using GitHub Actions. The workflow:
1. Connects to your home network via **Tailscale**.
2. Deploys the latest manifests to your cluster.

**Workflow Path**: `.github/workflows/deploy.yml`

## License
MIT
