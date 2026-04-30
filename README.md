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
- **Ingress**: `pb.barchy.online`
- **Storage**: `1Gi` PVC for database and uploaded files.

### 🚀 K8s Demo App
A demonstration Vite application deployed via CI/CD.
- **Image**: `mallubeast/k8s-demo:latest`
- **Port**: `3000` (TCP) via LoadBalancer.
- **CI/CD**: Automatically builds and deploys via GitHub Actions and Tailscale.

## Architecture

The services are deployed as standard `Deployments` with persistent storage provided via `PersistentVolumeClaims`. 

- **Pi-hole** uses a `LoadBalancer` service type to ensure high-performance DNS resolution and easy access to the web interface.
- **PocketBase** is exposed via an **Ingress** controller at `pb.barchy.online`.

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
kubectl apply -f pocketbase-ingress.yaml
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
- **PocketBase Admin**: `https://pb.barchy.online/_/`
- **K8s Demo App**: `http://<LoadBalancer-IP>:3000`

## CI/CD
The `k8s-demo` application is automatically deployed using GitHub Actions via a secure Tailscale tunnel.

```mermaid
graph LR
    subgraph GitHub_Cloud [GitHub Cloud]
        A[Push to Main] --> B[GitHub Actions]
    end

    subgraph Security_Layer [Zero Trust Network]
        B -- 🔑 Tailscale Key --> C((Tailscale Mesh))
    end

    subgraph Home_Lab [Private Home Lab]
        C --> D[VAIO Server]
        D --> E[K8s Cluster]
    end

    style B fill:#24292e,color:#fff
    style C fill:#ff5233,color:#fff
    style D fill:#007acc,color:#fff
```

The workflow:
1. Connects to your home network via **Tailscale**.
2. Deploys the latest manifests to your cluster on the **VAIO** server.

**Workflow Path**: `k8s-demo/.github/workflows/deploy.yml`

## License
MIT
