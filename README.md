# ☸️ Kubernetes Jenkins Pipeline

A hands-on Kubernetes deployment project focused on integrating container delivery with Kubernetes workloads and CI/CD automation.

## 🎯 What this project demonstrates

- Kubernetes deployment automation
- Container image delivery
- Kubernetes manifests and Services
- CI/CD workflow integration
- Deployment verification and rollout concepts
- Practical troubleshooting of Kubernetes workloads

## 🔄 Delivery flow

```text
GitHub
  ↓
CI/CD Pipeline
  ↓
Build Image
  ↓
Push Image
  ↓
Kubernetes
  ↓
Deployment
  ↓
Service
  ↓
Application
```

## 🧰 Technologies

- Kubernetes
- Docker
- Jenkins
- Linux
- YAML

## ☸️ Useful commands

```bash
kubectl apply -f k8s/
kubectl get pods
kubectl get deployments
kubectl get services
kubectl rollout status deployment/<name>
```

## ⚠️ Current limitations

- The backend manifest does not set the JWT secrets the application needs for login.
- MongoDB has no persistent volume, so data is lost when the pod is replaced.

## 👨‍💻 Author

**Abdullah Ahmed — Junior DevOps Engineer**

- GitHub: https://github.com/n00shy
- LinkedIn: https://linkedin.com/in/n00shy
- Portfolio: https://n00shy.github.io/
