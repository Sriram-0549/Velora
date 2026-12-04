# Velora – E-Commerce DevOps Project

Velora is an e-commerce web application built and deployed using an end-to-end DevOps workflow. This project demonstrates containerization, CI/CD automation, Kubernetes orchestration, Infrastructure as Code, configuration management, and Helm-based deployment.

## Project Architecture

The application consists of three main components:

- **Frontend:** E-commerce user interface served using Nginx.
- **Backend:** REST API built with Node.js.
- **Database:** PostgreSQL for data storage.

## Technologies Used

| Category | Tools |
|---|---|
| Operating System | Linux / Ubuntu |
| Version Control | Git, GitHub |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry (GHCR) |
| Orchestration | Kubernetes, Minikube |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Package Management | Helm |
| Monitoring | Prometheus, Grafana (planned) |

## Project Structure

```text
Velora/
├── backend/
├── frontend/
├── helm/
│   └── velora/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
├── terraform/
├── ansible/
└── README.md
```

## DevOps Workflow

### 1. Docker – Containerization

- Created separate Docker images for frontend and backend.
- Containerized the application.
- Used PostgreSQL as the database.

### 2. GitHub Actions – CI/CD

- Created a GitHub Actions workflow.
- Automated Docker image building.
- Published container images to GitHub Container Registry.

### 3. Kubernetes – Container Orchestration

- Set up a local Kubernetes cluster using Minikube.
- Created Kubernetes Deployments and Services.
- Deployed frontend, backend, and PostgreSQL.
- Configured persistent storage for PostgreSQL.

### 4. Terraform – Infrastructure as Code

- Created Terraform configuration files.
- Practiced infrastructure provisioning and management.

### 5. Ansible – Configuration Management

- Created Ansible playbooks.
- Practiced automated configuration management.

### 6. Helm – Kubernetes Package Management

- Created a custom Helm chart for Velora.
- Configured frontend and backend Deployments.
- Configured Kubernetes Services.
- Deployed PostgreSQL using a StatefulSet and persistent storage.
- Used Helm values to manage application configuration.
- Installed and upgraded the application using Helm.

## Running the Project with Helm

### Prerequisites

Install the following tools:

- Docker
- kubectl
- Minikube
- Helm

### Step 1: Start Minikube

```bash
minikube start
```

### Step 2: Create Namespace

```bash
kubectl create namespace velora-helm
```

### Step 3: Create Database Secret

Create your own database secret. Do not commit real passwords to GitHub.

```bash
kubectl create secret generic velora-db-secret \
  -n velora-helm \
  --from-literal=POSTGRES_PASSWORD='YOUR_PASSWORD' \
  --from-literal=DATABASE_URL='postgresql://velora:YOUR_PASSWORD@velora-postgres:5432/velora'
```

Use the same password in both values.

### Step 4: Install the Helm Chart

```bash
helm install velora ./helm/velora -n velora-helm
```

If the release already exists, upgrade it:

```bash
helm upgrade velora ./helm/velora -n velora-helm
```

### Step 5: Check Deployment

```bash
kubectl get pods -n velora-helm
kubectl get services -n velora-helm
helm list -n velora-helm
```

### Step 6: Access the Application

```bash
kubectl port-forward svc/velora-frontend 8081:80 -n velora-helm
```

Open the application:

http://localhost:8081

Keep the port-forward terminal running while accessing the application.

## Important Notes

- This project uses Minikube for local Kubernetes deployment.
- Database credentials should be stored in Kubernetes Secrets and never committed to GitHub.
- Update the image repository and tag in `helm/velora/values.yaml` when using different container images.
- This is a learning and portfolio project, not a production deployment.

## Project Goal

The goal of Velora is to demonstrate how a real-world application can move from development to containerization, automated image building, infrastructure management, Kubernetes deployment, and application packaging using DevOps tools.

---

**Project:** Velora E-Commerce DevOps Project  
**Author:** Madesh D
