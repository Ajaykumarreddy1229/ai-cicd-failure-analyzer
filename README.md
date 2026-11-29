# AI-Powered CI/CD Failure Analysis Pipeline on Kubernetes

## Project Overview

This project implements an AI-powered CI/CD pipeline using Jenkins, Kubernetes, Kaniko, Trivy, Ollama, Slack, Prometheus, and Grafana.

When a developer pushes code to GitHub, Jenkins automatically triggers the pipeline and creates a temporary Kubernetes build agent.

The pipeline automatically installs dependencies, runs unit tests, builds and pushes Docker images using Kaniko, scans images using Trivy, and deploys the application to Kubernetes.

If any pipeline stage fails, Python collects the Jenkins pipeline logs and sends them to a locally deployed Ollama AI model for Root Cause Analysis (RCA).

The AI-generated report includes the failed stage, root cause, evidence from logs, recommended fix, and next action. The report is automatically sent to Slack.

Prometheus collects Jenkins and application metrics, while Grafana provides monitoring dashboards.

## Architecture

<img width="1672" height="941" alt="Architecture" src="https://github.com/user-attachments/assets/d1f0d937-f9d3-408c-8106-0904353436b3" />


## Technologies Used

| Technology | Purpose |
|---|---|
| GitHub | Source Code Management |
| Jenkins | CI/CD Pipeline Automation |
| Kubernetes (kops) | Container Orchestration |
| Jenkins Kubernetes Plugin | Dynamic Build Agents |
| Node.js | Application Development |
| Kaniko | Docker Image Build |
| DockerHub | Container Image Registry |
| Trivy | Container Vulnerability Scanning |
| Ollama (TinyLlama) | Local AI Root Cause Analysis |
| Python | AI Failure Analysis Automation |
| Slack Webhook | Success and Failure Notifications |
| Prometheus | Metrics Collection |
| Grafana | Monitoring and Visualization |
| Helm | Kubernetes Application Installation |

## Project Features

- Automated CI/CD pipeline using Jenkins.
- Dynamic Jenkins build agents running inside Kubernetes.
- Node.js application dependency installation and unit testing.
- Docker image building without Docker socket access using Kaniko.
- Automatic Docker image push to DockerHub.
- Trivy security scanning for HIGH and CRITICAL vulnerabilities.
- Security gate that blocks deployment when serious vulnerabilities are detected.
- Kubernetes rolling deployment.
- Kubernetes LoadBalancer service.
- Horizontal Pod Autoscaler (HPA).
- Local AI-based pipeline failure analysis using Ollama.
- Automatic Slack notifications for successful and failed builds.
- Prometheus metrics collection.
- Grafana monitoring dashboards.

## CI/CD Pipeline Flow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Dynamic Kubernetes Agent
    |
    v
Checkout Source Code
    |
    v
npm ci
    |
    v
npm test
    |
    v
Kaniko Build & Push
    |
    v
Trivy Security Scan
    |
    v
Kubernetes Deployment
    |
    v
Application Running
    |
    v
Prometheus & Grafana
    |
    v
Slack Success Notification
```

## AI Failure Analysis Flow

When any pipeline stage fails:

```text
Jenkins Pipeline Failure
          |
          v
     Collect Logs
          |
          v
  Python AI Analyzer
          |
          v
   Ollama TinyLlama
          |
          v
  Root Cause Analysis
          |
          v
 Recommended Fix
          |
          v
    Slack Alert
```

The AI failure report provides:

1. Failed Stage
2. What Failed
3. Root Cause
4. Evidence from Logs
5. Recommended Fix
6. Exact Next Action
7. Prevention for Future

## Jenkins Dynamic Build Agents

Jenkins creates temporary Kubernetes agent pods for pipeline execution.

The agent contains separate containers:

- **Node.js:** Installs dependencies and executes unit tests.
- **Kaniko:** Builds and pushes Docker images.
- **Trivy:** Scans Docker images for vulnerabilities.
- **kubectl:** Deploys the application to Kubernetes.
- **Python:** Performs AI failure analysis and Slack notifications.
- **jnlp:** Connects the agent to the Jenkins controller.

Kaniko is used instead of mounting the Docker socket, allowing image builds without requiring a Docker daemon inside the Jenkins agent.

## Security Implementation

- Trivy scans container images for HIGH and CRITICAL vulnerabilities.
- Deployment is blocked when the security scan fails.
- DockerHub credentials are stored in Jenkins Credentials.
- Slack webhook URLs are stored as Jenkins Secret Text credentials.
- Kubernetes RBAC permissions are configured for Jenkins deployment access.
- The Node.js application runs using a non-root user.
- Kubernetes readiness and liveness probes are configured.

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Application status |
| `/health` | Application health check |
| `/api/products` | Products API |
| `/metrics` | Prometheus metrics |

## Kubernetes Namespaces

| Namespace | Components |
|---|---|
| jenkins | Jenkins Controller and Build Agents |
| ai-cicd | Node.js Application and Ollama |
| monitoring | Prometheus and Grafana |

## Monitoring

Prometheus collects:

- Jenkins metrics.
- Node.js application metrics.
- HTTP request metrics.
- Application performance information.

Grafana provides dashboards for monitoring Jenkins and application metrics.

## Jenkins Credentials

Configure the following credentials under:

**Manage Jenkins → Credentials**

| Credential ID | Type | Purpose |
|---|---|---|
| `dockerhub-creds` | Username and Password | DockerHub image push and scan access |
| `slack-webhook` | Secret Text | Slack notifications |

Do not store passwords or webhook URLs directly in the Jenkinsfile.

## Deployment Workflow

1. Configure the existing kops Kubernetes cluster.
2. Create the `jenkins`, `ai-cicd`, and `monitoring` namespaces.
3. Install Helm and Metrics Server.
4. Install Prometheus and Grafana using Helm.
5. Deploy Jenkins using the Jenkins Helm chart.
6. Configure Jenkins Kubernetes agent access and RBAC.
7. Deploy Ollama inside the `ai-cicd` namespace.
8. Pull the TinyLlama model.
9. Push the application source code to GitHub.
10. Configure DockerHub and Slack credentials in Jenkins.
11. Create a Jenkins Pipeline job using Pipeline Script from SCM.
12. Configure the GitHub repository and `Jenkinsfile`.
13. Run the pipeline and monitor the deployment.
14. Verify application metrics in Prometheus and Grafana.
15. Test AI failure analysis using a pipeline failure.

## Project Outcome

Successfully implemented an AI-powered DevSecOps CI/CD workflow that integrates automated testing, container image building, vulnerability scanning, Kubernetes deployment, AI-based failure analysis, Slack notifications, and monitoring.

The project demonstrates how local AI can be integrated into CI/CD pipelines to help identify build and deployment failures, provide troubleshooting recommendations, and reduce manual debugging effort.

---

**Project Name:** AI-Powered CI/CD Failure Analysis Pipeline on Kubernetes
