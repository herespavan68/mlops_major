# End-to-End MLOps Pipeline using Olivetti Faces Dataset

## Overview

This project demonstrates a complete MLOps pipeline involving machine learning model development, automated CI/CD workflows, Docker containerization, Docker Hub integration, and Kubernetes deployment.

The pipeline trains a Decision Tree Classifier on the Olivetti Faces dataset, automates model validation using GitHub Actions, serves predictions through a Flask web application, and deploys the application on Kubernetes with high availability using multiple replicas.

---

## Assignment Objectives

* Train a machine learning model using Scikit-Learn.
* Automate training and testing using GitHub Actions.
* Containerize the application using Docker.
* Push the Docker image to Docker Hub.
* Deploy the application on Kubernetes.
* Ensure high availability using multiple replicas.
* Demonstrate Kubernetes self-healing capabilities.

---

## Dataset

### Olivetti Faces Dataset

The dataset is provided by Scikit-Learn and contains grayscale face images.

Dataset Characteristics:

* Total Images: 400
* Total Individuals: 40
* Images per Individual: 10
* Image Size: 64 × 64 pixels
* Classification Labels: 0 to 39

---

## Machine Learning Model

### Decision Tree Classifier

The model is trained using:

* DecisionTreeClassifier
* Train-Test Split: 70% Training, 30% Testing
* Model Serialization: Joblib

Model artifacts are stored as:

savedmodel.pth

---

## Repository Structure

```text
.
├── train.py
├── test.py
├── app.py
├── Dockerfile
├── requirements.txt
├── savedmodel.pth
│
├── templates/
│   └── index.html
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
└── .github/
    └── workflows/
        └── ci.yml
```

---

## Git Branching Strategy

The project follows the required branching structure.

### main

Contains initial repository setup.

### dev

Contains:

* Model training
* Model testing
* GitHub Actions CI workflow

### docker_cicd

Contains:

* Flask application
* Docker containerization
* Docker Hub integration
* Kubernetes deployment

---

## CI/CD Pipeline

GitHub Actions automatically executes:

1. Repository Checkout
2. Python Environment Setup
3. Dependency Installation
4. Model Training
5. Model Testing

Workflow File:

```text
.github/workflows/ci.yml
```

Pipeline Trigger:

```yaml
on:
  push:
```

---

## Running Locally

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Train Model

```bash
python train.py
```

### Test Model

```bash
python test.py
```

---

## Flask Application

Start the application:

```bash
python app.py
```

Open:

```text
http://localhost:5000
```

Features:

* Upload face image
* Automatic preprocessing
* Model prediction
* Predicted class display

---

## Docker

### Build Image

```bash
docker build -t olivetti-app .
```

### Run Container

```bash
docker run -p 5000:5000 olivetti-app
```

Application URL:

```text
http://localhost:5000
```

---

## Docker Hub

Push image:

```bash
docker tag olivetti-app herespavan68/olivetti-app:latest

docker push herespavan68/olivetti-app:latest
```

---

## Kubernetes Deployment

### Deploy Application

```bash
kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml
```

### Verify Pods

```bash
kubectl get pods
```

### Verify Service

```bash
kubectl get svc
```

---

## Kubernetes Features Demonstrated

### Multiple Replicas

Deployment configured with:

```yaml
replicas: 3
```

### Self-Healing

When a pod is deleted:

```bash
kubectl delete pod <pod-name>
```

Kubernetes automatically creates a replacement pod to maintain the desired replica count.

---

## Architecture

Developer
→ GitHub Repository
→ GitHub Actions
→ Model Training
→ Model Testing
→ Saved Model
→ Flask Application
→ Docker Image
→ Docker Hub
→ Kubernetes Deployment
→ NodePort Service
→ User Prediction

---

## Results

* Successfully trained Decision Tree model on Olivetti Faces dataset.
* Automated training and testing using GitHub Actions.
* Containerized application using Docker.
* Published image to Docker Hub.
* Deployed application on Kubernetes.
* Demonstrated self-healing using ReplicaSets.
* Exposed application using NodePort service.

---

## Technologies Used

* Python
* Scikit-Learn
* Flask
* Git
* GitHub
* GitHub Actions
* Docker
* Docker Hub
* Kubernetes

---

## Author

Name: Pavan Kumar

Course: MLOps

Major Assignment – End-to-End MLOps Pipeline
