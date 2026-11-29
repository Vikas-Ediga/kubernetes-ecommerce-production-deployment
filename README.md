
# 🛒 CloudCart - Kubernetes Production Deployment

A containerized E-Commerce demo application deployed using Docker and Kubernetes (Minikube).

## 🚀 Project Overview

This project demonstrates production-oriented Kubernetes deployment concepts, including multiple replicas, service discovery, self-healing, automatic scaling, health checks, resource management and rolling updates.

## 🛠️ Technologies Used

- Linux (Ubuntu)
- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx
- YAML
- Git and GitHub

## 🏗️ Architecture

Browser → Kubernetes Service → Deployment → 3 Application Pods

## 📂 Project Structure

```text
kubernetes-ecommerce-deployment/
├── app/
│   └── index.html
├── docker/
│   └── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
├── screenshots/
├── .gitignore
└── README.md
```

## ✨ Features Implemented

1. Three application replicas using Kubernetes Deployment.
2. NodePort Service for application access.
3. Self-healing through Deployment and ReplicaSet.
4. Horizontal Pod Autoscaler (3–10 replicas).
5. CPU-based automatic scaling target of 50%.
6. Liveness and Readiness Probes.
7. CPU and Memory Requests and Limits.
8. Rolling Updates using Kubernetes Deployment.

## ⚙️ Deployment Instructions

### 1. Build Docker Image

```bash
minikube image build -t cloudcart:v1 -f docker/Dockerfile .
```

### 2. Deploy Application

```bash
kubectl apply -f kubernetes/deployment.yaml
```

### 3. Create Kubernetes Service

```bash
kubectl apply -f kubernetes/service.yaml
```

### 4. Enable Metrics Server

```bash
minikube addons enable metrics-server
```

### 5. Configure Autoscaling

```bash
kubectl apply -f kubernetes/hpa.yaml
```

### 6. Verify Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get hpa
```

### 7. Access Application

```bash
kubectl port-forward service/cloudcart-service 8081:80
```

Open: http://localhost:8082

## 🧪 Testing

- Deleted a Pod and verified automatic replacement.
- Verified three healthy application replicas.
- Verified Service endpoints.
- Verified CPU and memory resource configurations.
- Verified Metrics Server and HPA.
- Successfully performed a rolling update.

## 🎯 Learning Outcomes

- Kubernetes Deployments and ReplicaSets
- Container orchestration
- Service discovery and networking
- Kubernetes self-healing
- Horizontal Pod Autoscaling
- Resource management
- Rolling updates

## 📸 Project Screenshots

### CloudCart Website
![CloudCart Website](screenshots/cloudcart-website.png)

### Kubernetes Pods
![Kubernetes Pods](screenshots/kubernetes-pods.png)

### Horizontal Pod Autoscaler
![Kubernetes HPA](screenshots/kubernetes-hpa.png)

## 👨‍💻 Author

**Vikas N D**

GitHub: https://github.com/Vikas-Ediga
