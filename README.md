<p align="center">
  <img src="https://raw.githubusercontent.com/lakshyaright/Lakshyaright/main/assets/banner.svg" alt="Sonu Yadav - Senior Azure DevOps Engineer" width="100%" />
</p>

<h1 align="center">👋 Hi, I'm Sonu Yadav</h1>
<h3 align="center">Senior Azure DevOps Engineer & Cloud Platform Architect (4+ Years Experience)</h3>

<p align="center">
  <em>Designing resilient multi-region cloud platforms, automated GitOps release engineering, and enterprise Kubernetes on Microsoft Azure.</em>
</p>

<p align="center">
  <a href="mailto:lakshyaright@gmail.com"><img src="https://img.shields.io/badge/Email-lakshyaright%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/lakshyaright"><img src="https://img.shields.io/badge/LinkedIn-Sonu_Yadav-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Location-Gurgaon%2C_India-24292e?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Experience-4%2B_Years_in_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Experience" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Azure_Cloud-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/Kubernetes_AKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Terraform_IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Azure_Pipelines-0078D4?style=flat-square&logo=azuredevops&logoColor=white" alt="Azure DevOps" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="Actions" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/ArgoCD_GitOps-EF6033?style=flat-square&logo=argo&logoColor=white" alt="ArgoCD" />
  <img src="https://img.shields.io/badge/Prometheus_%26_Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
</p>

---

## 👨‍💻 Executive Summary

Results-driven **DevOps & Cloud Infrastructure Engineer with 4+ years of hands-on production experience** architecting end-to-end CI/CD pipelines, Infrastructure as Code (IaC), container orchestration, and zero-trust security on **Microsoft Azure**. 

Recognized for transforming manual infrastructure into reproducible, automated, self-healing platforms that scale securely. Led multi-cluster **Azure Kubernetes Service (AKS)** rollouts, slashed deployment windows from hours to under 12 minutes, and drove significant cost efficiency via Azure FinOps best practices.

- 🔭 **Currently Operating**: Production-scale Azure Kubernetes (AKS) clusters with GitOps delivery & automated disaster recovery.
- ⚡ **Core Strengths**: Azure DevOps YAML Pipelines, Modular Terraform & Terragrunt, Zero-Downtime Blue/Green Deployments, and Azure DevSecOps.
- 🎯 **Recent Focus**: Shift-left container security with Trivy & SonarQube, Azure Key Vault CSI secret integration, and FinOps cost governance.
- 📍 **Location**: Gurgaon, India (Open to high-impact Senior DevOps & Platform Engineering roles).

---

## 📊 Proven Production Impact (4-Year Track Record)

| Production Metric | Achievement | Impact & Engineering Context |
| :--- | :---: | :--- |
| **High Availability SLA** | `99.99%` | Multi-region AKS cluster architecture with auto-healing pods & geo-redundant traffic routing |
| **Release Turnaround** | `< 12 min` | Accelerated build & deploy cycle from 2.5 hours using Azure DevOps agent pools & artifact caching |
| **Cloud FinOps Optimization** | `35%+ Saved` | Monthly Azure bill reduction via Spot instances, right-sizing, and idle resource pruning |
| **Production Releases** | `1,500+` | Zero-downtime microservice deployments with automated canary & blue/green rollouts |
| **Security & Compliance** | `Zero High CVEs` | Automated PR quality gates combining SonarQube static analysis and Trivy container scanning |

---

## 🏗️ Production Azure CI/CD & AKS GitOps Architecture

Here is the blueprint of the enterprise release engineering and GitOps delivery pipelines I build:

```mermaid
flowchart LR
    subgraph DEV [1. Development & Version Control]
        A[Developer Commit & Push] --> B[Azure Repos / GitHub]
        B --> C{PR Quality Gate}
    end

    subgraph CI [2. Automated CI & DevSecOps]
        C --> D[Azure Pipelines / GitHub Actions]
        D --> E[SonarQube Code Analysis]
        D --> F[Trivy Vulnerability Scan]
        E & F --> G[Docker Build & Image Tagging]
        G --> H[(Azure Container Registry ACR)]
    end

    subgraph GITOPS [3. GitOps & Cloud Infrastructure]
        I[Terraform / Bicep Modules] -->|Provisions VNet, Subnets & NSGs| J[(Azure Cloud Platform)]
        H --> K[ArgoCD / Helm Engine]
        K -->|Declarative Sync| L[Azure Kubernetes Service AKS]
    end

    subgraph OBS [4. SRE & Observability]
        L --> M[Azure Monitor & Log Analytics]
        L --> N[Prometheus Exporters]
        M & N --> O[Grafana Live Dashboards & Alerts]
    end
```

> *Key Invariants: Automated branch policies, immutable semantic container tagging, Azure Key Vault secret injection via CSI driver, Entra ID RBAC, and zero-downtime canary rollouts.*

---

## 🛠️ Technical Stack & Tooling

### ☁️ Cloud Platforms & Core Azure Services
<p>
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_Kubernetes_(AKS)-0078D4?style=flat-square&logo=kubernetes&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_DevOps-0078D4?style=flat-square&logo=azuredevops&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Container_Registry_(ACR)-0078D4?style=flat-square&logo=docker&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_Virtual_Networks-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/App_Gateway_%26_Front_Door-0078D4?style=flat-square&logo=cloudflare&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_App_Services-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
</p>

### 📜 Infrastructure as Code (IaC) & Configuration Management
<p>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/ARM_Templates-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Remote_State_Management-7B42BC?style=flat-square&logo=terraform&logoColor=white" height="28" />
</p>

### ⚡ CI/CD, GitOps & Container Orchestration
<p>
  <img src="https://img.shields.io/badge/Azure_Pipelines-0078D4?style=flat-square&logo=azuredevops&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/ArgoCD-EF6033?style=flat-square&logo=argo&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Helm_3-0F1689?style=flat-square&logo=helm&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" height="28" />
</p>

### 🔒 DevSecOps, Governance & Identity
<p>
  <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_Policy_%26_RBAC-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Trivy_Vulnerability_Scan-0078D4?style=flat-square&logo=aquasec&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Secrets_Management-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
</p>

### 📈 Monitoring, Logging & SRE Observability
<p>
  <img src="https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Log_Analytics_%26_KQL-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Application_Insights-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
</p>

### 💻 Scripting, Automation & Systems
<p>
  <img src="https://img.shields.io/badge/Bash_Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Azure_CLI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Linux_Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" height="28" />
</p>

---

## 🏆 Key Enterprise Project Highlights

### 1. Enterprise Azure Landing Zone & Governance Platform
- Built scalable Enterprise Landing Zones following the Microsoft Cloud Adoption Framework (CAF).
- Configured multi-subscription topology, Hub-Spoke virtual networks, Azure Firewall, centralized logging, and strict Azure Policy guardrails.
- Fully automated with modular **Terraform** including remote state locking on Azure Blob Storage.

### 2. Multi-Region Azure Kubernetes Service (AKS) & GitOps Delivery
- Architected enterprise AKS cluster fleets with auto-scaling node pools, private API servers, and Azure CNI networking.
- Implemented **ArgoCD & Helm** for true declarative GitOps releases, enabling self-healing cluster states and zero-downtime rollouts.
- Integrated Azure Key Vault Secrets Store CSI driver to eliminate hardcoded credentials in cluster manifests.

### 3. Unified End-to-End DevSecOps Pipeline
- Engineered robust CI/CD pipelines in **Azure DevOps & GitHub Actions** handling automated build, test, containerization, and deployment.
- Enforced shift-left security with automated Trivy container image scanning and SonarQube quality gates on every Pull Request.
- Reduced manual release lead time by **85%** with automated rollback triggers.

### 4. Comprehensive SRE Observability & FinOps Governance
- Centralized log streaming and alerting across microservices with **Azure Monitor, Log Analytics (KQL), Prometheus, and Grafana**.
- Structured actionable SLO/SLI alerts to achieve proactive incident response before customer impact.
- Implemented FinOps automated schedules and Spot VM usage, cutting cloud infrastructure spend by **35%+**.

---

## 📈 GitHub Analytics & Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=lakshyaright&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="Sonu's GitHub Stats" height="175" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=lakshyaright&theme=tokyonight&hide_border=true" alt="Sonu's Streak Stats" height="175" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lakshyaright&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" height="160" />
</p>

---

## 📬 Let's Connect & Collaborate

I am always keen to connect with fellow DevOps engineers, cloud architects, and engineering leaders:

- 💼 **LinkedIn**: [linkedin.com/in/lakshyaright](https://linkedin.com/in/lakshyaright)
- 📧 **Direct Email**: [lakshyaright@gmail.com](mailto:lakshyaright@gmail.com)
- 🐙 **GitHub**: [@lakshyaright](https://github.com/lakshyaright)
- 📍 **Location**: Gurgaon, India

<p align="center">
  <em>⚡ Built with precision for <strong>github.com/lakshyaright</strong> • Senior Azure Cloud & DevOps Engineering</em>
</p>