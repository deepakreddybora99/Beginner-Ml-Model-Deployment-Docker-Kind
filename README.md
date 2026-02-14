# Beginner-Ml-Model-Deployment-Docker-Kind

---

# 🚀 ML Model Deployment Locally using Docker & Kubernetes

This project demonstrates how to deploy a trained Machine Learning model locally using Docker and Kubernetes (via Kind).

The goal is to containerize a simple ML model API and deploy it into a local Kubernetes cluster for scalable inference.

---

## 📌 Project Overview

This project covers:

* Loading a trained ML model
* Creating a REST API using FastAPI
* Containerizing the application using Docker
* Deploying to a local Kubernetes cluster (Kind)

---

## 🏗️ Architecture

```
Client (Browser / Curl)
        ↓
Kubernetes Service (NodePort)
        ↓
Kubernetes Deployment
        ↓
Docker Container
        ↓
FastAPI App
        ↓
ML Model (model.pkl)
```

---

## 🛠️ Tech Stack

| Component        | Tool       |
| ---------------- | ---------- |
| Programming      | Python     |
| Web Framework    | FastAPI    |
| Containerization | Docker     |
| Orchestration    | Kubernetes |
| Local Cluster    | Kind   |

---

## 📂 Project Structure

```
Beginner-Ml-Model-Deployment-Docker-Kind/
│
├── data/
│   ├── diabetes.csv
├── Train_model.py
├── diabetes_app.py
├── diabetes_model.pkl
├── requirements.txt
├── Dockerfile
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
└── README.md
```

Train the model 

```bash
train_model.py
```

Run locally (optional test):

```bash
uvicorn diabetes_app:app --reload
```

Visit:

```
http://127.0.0.1:8000/docs
```

---

### Dockerfile
---

### Build Docker Image

> Note: Docker Desktop(Engine) should be active (Before create)

```bash
docker build -t diabetes-model .
```

---

### Test Docker Container

```bash
docker run -p 8000:8000 diabetesmodel:latest
```

Open:

```
http://localhost:8000/docs
```

If rebuild issue raises (run commands one by one)

```bash
docker builder prune -a -f
docker system prune -f
docker build --no-cache -t diabetes-model:latest .
```

---
## Kind Cluster

### ☸️ Start Local Kubernetes Cluster

```bash
kind create cluster --name=beginner-mlops
```

### tag docker image to app
```bash
docker tag <image_id> <docker-username>/diabetes-model:local
```

### Push image to Docker Hub

Login:

```bash
docker login
```

Push the image
```bash
docker push <docker-username>/diabetes-model:local
```

### Create `k8s/deployment.yml` file

### 🚀 Deploy to Kubernetes

Apply configurations:

```bash
kubectl apply -f k8s/deployment.yaml
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

---

###  Access the Application

Get service URL:

```bash
kubectl port-forward svc/diabetes-api-service 1111:80 --address=0.0.0.0
```

Access at:
```bash
localhost:1111/docs
```

## 📈 Scaling the Deployment

Scale replicas:

```bash
kubectl scale deployment ml-model-deployment --replicas=4
```

Verify:

```bash
kubectl get pods
```

---

### Delete deployments:

1. If you just want to stop pods:

```bash
kubectl delete pods --all
```
2. Delete Deployments:
```bash
kubectl delete deployment diabetes-api
```

3. Delete Service:
```bash
kubectl delete service diabetes-api-service
```
4. Remove the Cluster and stop Everything
```bash
kind delete cluster --name <cluster name>
```

---

## 👤 Author

Deepak Reddy Bora
GitHub: [https://github.com/deepakreddybora99](https://github.com/deepakreddybora99)

---

# ⭐ If you found this useful, give it a star!

---
