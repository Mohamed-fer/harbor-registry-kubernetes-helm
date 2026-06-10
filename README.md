# 🐳 Harbor Private Registry — Deployment on Kubernetes via Helm

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-3.x-0F1689?style=flat&logo=helm&logoColor=white)
![Harbor](https://img.shields.io/badge/Harbor-2.x-60B932?style=flat&logo=harbor&logoColor=white)
![TLS](https://img.shields.io/badge/TLS-Enabled-green?style=flat&logo=letsencrypt&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

> **Production-ready** private container registry deployed on a self-hosted Kubernetes cluster using Helm, with HTTPS, persistent storage (NFS), and Docker image push/pull workflow.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration-valuesyaml)
- [Verification](#-verification)
- [Harbor Web UI](#-harbor-web-ui)
- [Docker Workflow](#-docker-workflow)
- [Kubernetes Integration](#-kubernetes-integration)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Author](#-author)

---

## 🌐 Overview

This project demonstrates the deployment of **Harbor** — an open-source enterprise container registry — on a self-hosted Kubernetes cluster using Helm.

Harbor provides:
- 🔒 Role-based access control (RBAC)
- 🛡️ Image vulnerability scanning (Trivy)
- 🔁 Image replication across registries
- 📦 Helm chart hosting
- 🔐 HTTPS with TLS certificates

| Component | Details |
|---|---|
| **Cluster** | Kubernetes v1.28+ (kubeadm) |
| **Nodes** | 1 Master + 3 Workers |
| **Helm Version** | 3.x |
| **Harbor Version** | 2.x |
| **Storage Backend** | NFS Persistent Volumes |
| **Ingress** | NGINX Ingress Controller |
| **TLS** | cert-manager / Self-signed |
| **Access URL** | `https://harbor.cgpr.local:31077` |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                    │
│                                                         │
│  ┌─────────────┐     ┌──────────────────────────────┐  │
│  │   NGINX     │────▶│        Harbor Namespace       │  │
│  │   Ingress   │     │                               │  │
│  │  Controller │     │  ┌──────────┐ ┌───────────┐  │  │
│  └─────────────┘     │  │  Harbor  │ │  Harbor   │  │  │
│                       │  │   Core   │ │  Portal   │  │  │
│  ┌─────────────┐     │  └──────────┘ └───────────┘  │  │
│  │    NFS      │────▶│  ┌──────────┐ ┌───────────┐  │  │
│  │   Server    │     │  │   Redis  │ │ PostgreSQL │  │  │
│  │  (Storage)  │     │  └──────────┘ └───────────┘  │  │
│  └─────────────┘     │  ┌──────────┐ ┌───────────┐  │  │
│                       │  │  Trivy   │ │  Registry │  │  │
│                       │  │(Scanner) │ │  (images) │  │  │
│                       │  └──────────┘ └───────────┘  │  │
│                       └──────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## ✅ Prerequisites

- Kubernetes cluster (kubeadm) with at least 3 nodes
- Helm 3.x installed
- NGINX Ingress Controller deployed
- NFS StorageClass configured
- DNS or `/etc/hosts` entry for `harbor.cgpr.local`
- cert-manager (optional, for TLS)

### Verify your environment

```bash
# Check cluster nodes
kubectl get nodes -o wide
```

```bash
# Check Helm version
helm version
```

---

## 🚀 Installation

### Step 1 — Add Harbor Helm Repository

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update
```

```bash
# Verify repo added
helm repo list | grep harbor
```

### Step 2 — Create Namespace

```bash
kubectl create namespace harbor
```

### Step 3 — Customize values.yaml

```bash
# Pull default values
helm show values harbor/harbor > values.yaml
```

Edit the key parameters (see [Configuration](#-configuration-valuesyaml) section below).

### Step 4 — Deploy Harbor

```bash
helm install harbor harbor/harbor \
  --namespace harbor \
  --values values.yaml \
  --wait
```

### Step 5 — Verify deployment

```bash
helm list -n harbor
kubectl get pods -n harbor -o wide
```

---

## ⚙️ Configuration (values.yaml)

Below are the key parameters customized for this deployment:

```yaml
expose:
  type: ingress
  tls:
    enabled: true
    certSource: secret
    secret:
      secretName: harbor-tls
  ingress:
    hosts:
      core: harbor.cgpr.local
    className: nginx

externalURL: https://harbor.cgpr.local:31077

persistence:
  enabled: true
  persistentVolumeClaim:
    registry:
      storageClass: "nfs-storage"
      size: 50Gi
    database:
      storageClass: "nfs-storage"
      size: 5Gi
    redis:
      storageClass: "nfs-storage"
      size: 2Gi

harborAdminPassword: "YourStrongPassword"

trivy:
  enabled: true

notary:
  enabled: false
```

---

## 🔍 Verification

```bash
# Check all pods are Running
kubectl get pods -n harbor -o wide

# Check services
kubectl get svc -n harbor

# Check Persistent Volume Claims
kubectl get pvc -n harbor

# Check Ingress
kubectl get ingress -n harbor

# Check Helm deployed values
helm get values harbor -n harbor
```

---

## 🖥️ Harbor Web UI

Access Harbor at: **`https://harbor.cgpr.local:31077`**

| Credential | Value |
|---|---|
| **Username** | `admin` |
| **Password** | defined in `values.yaml` |

### What you can do in the UI:
- Create projects (public / private)
- Manage users and RBAC
- View pushed images and tags
- Trigger vulnerability scans
- Configure replication rules

---

## 🐳 Docker Workflow

### Login to Harbor

```bash
docker login harbor.cgpr.local:31077
# Enter admin credentials
```

### Tag and Push an image

```bash
# Tag local image
docker tag nginx:latest harbor.cgpr.local:31077/library/nginx:latest

# Push to Harbor
docker push harbor.cgpr.local:31077/library/nginx:latest
```

### Pull an image

```bash
docker pull harbor.cgpr.local:31077/library/nginx:latest
```

---

## ☸️ Kubernetes Integration

### Create imagePullSecret

```bash
kubectl create secret docker-registry harbor-secret \
  --docker-server=harbor.cgpr.local:31077 \
  --docker-username=admin \
  --docker-password=YourStrongPassword \
  --namespace=default
```

### Use in a Pod/Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      imagePullSecrets:
        - name: harbor-secret
      containers:
        - name: my-app
          image: harbor.cgpr.local:31077/myproject/my-app:latest
```

---

## 📸 Screenshots

### 01 — Cluster Nodes
![Cluster Nodes](screenshots/01-nodes.png)

### 02 — Helm Version
![Helm Version](screenshots/02-helm-version.png)

### 03 — Helm Repo
![Helm Repo](screenshots/03-helm-repo.png)

### 04 — Harbor Namespace
![Namespace](screenshots/04-namespace.png)

### 05 — Helm Release
![Helm Release](screenshots/05-helm-release.png)

### 06 — Pods Running
![Pods](screenshots/06-pods.png)

### 07 — Services
![Services](screenshots/07-services.png)

### 08 — Persistent Volume Claims
![PVC](screenshots/08-pvc.png)

### 09 — Ingress
![Ingress](screenshots/09-ingress.png)

### 10 — Helm Values
![Values](screenshots/10-helm-values.png)

### 11 — Harbor Login Page
![Login](screenshots/11-harbor-login.png)

### 12 — Harbor Dashboard
![Dashboard](screenshots/12-harbor-dashboard.png)
---

## 🛠️ Troubleshooting

### Pods stuck in Pending state
```bash
kubectl describe pod <pod-name> -n harbor
# Check for PVC binding issues or resource constraints
kubectl get pvc -n harbor
```

### Cannot access Harbor UI
```bash
# Verify ingress
kubectl get ingress -n harbor
kubectl describe ingress harbor-ingress -n harbor

# Check NGINX Ingress logs
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=50
```

### Docker login fails (TLS error)
```bash
# Add Harbor as insecure registry (if self-signed cert)
# Edit /etc/docker/daemon.json
{
  "insecure-registries": ["harbor.cgpr.local:31077"]
}
sudo systemctl restart docker
```

### Database not ready
```bash
kubectl logs -n harbor -l component=database --tail=100
```

---

## 👤 Author

**Mohamed Ferchichi**
- 🏅 Certified Kubernetes Administrator (CKA)
- 💼 DevOps Engineer | 8+ years experience
- 🌍 Based in Tunis, Tunisia
- 🔗 [LinkedIn](https://www.linkedin.com/in/ferchichi-mohamed-aa755722a/)
- 🐙 [GitHub](https://github.com/ton-username)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

⭐ **If this project helped you, please give it a star!**
