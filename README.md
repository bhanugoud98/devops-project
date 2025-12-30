# 3-Tier DevOps Project (MERN + Terraform + CI/CD + Monitoring)

A complete, enterprise-grade DevOps project demonstrating a 3-tier architecture (Frontend, Backend, Database) with full automation pipeline.

## 🏗 Architecture
- **Frontend**: React (Vite) -> Served via Nginx in Production.
- **Backend**: Node.js (Express) -> REST API.
- **Database**: MongoDB.
- **Infrastructure**: AWS EC2 (Terraform).
- **Monitoring**: Prometheus & Grafana.
- **CI/CD**: GitHub Actions.

## 🚀 Getting Started Locally (Docker)

1. **Clone & Run**:
   ```bash
   git clone <repo_url>
   cd devops-project
   docker-compose up --build
   ```

2. **Access Services**:
   - **Frontend**: http://localhost:80
   - **Backend API**: http://localhost:5000
   - **Prometheus**: http://localhost:9090
   - **Grafana**: http://localhost:3000 (Login: `admin` / `admin`)

## 🛠 CI/CD Pipeline (GitHub Actions)
- **CI (`ci.yml`)**: Runs on PR/Push. Installs dependencies and runs build checks.
- **CD (`cd.yml`)**: Runs on Push to `master`. Builds Docker images and pushes to Docker Hub.
  - **Requires Secrets**: `DOCKER_USERNAME`, `DOCKER_PASSWORD`.

## ☁️ Infrastructure (AWS Terraform)
Provision AWS Free Tier resources.

1. **Prerequisites**: Install Terraform, AWS CLI.
2. **Deploy**:
   ```bash
   cd terraform
   terraform init
   terraform apply
   ```
3. **Access**: Connect via SSH using the output key.

## 📊 Monitoring
- **Metrics Endpoint**: `http://localhost:5000/metrics`
- **Prometheus**: Scrapes backend metrics every 15s.
- **Grafana**: Add Prometheus as a Data Source (`http://prometheus:9090`) and import Dashboards.

## 📜 License
MIT
