<p align="center">
  <img src="https://raw.githubusercontent.com/lakshyaright/Lakshyaright/main/assets/banner.svg?v=3" alt="Sonu Yadav - Senior Azure DevOps & Cloud Platform Engineer" width="100%" />
</p>

<p align="center">
  <a href="mailto:lakshyaright@gmail.com"><img src="https://img.shields.io/badge/Email-lakshyaright%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" /></a>
  <a href="https://linkedin.com/in/lakshyaright"><img src="https://img.shields.io/badge/LinkedIn-Connect_With_Me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Azure_DevOps-4%2B_Years_Exp-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="4+ Years Azure DevOps" />
  <img src="https://img.shields.io/badge/Gurgaon%2C_India-Open_to_Impact-0F172A?style=for-the-badge&logo=googlemaps&logoColor=38BDF8" alt="Location" />
  <img src="https://komarev.com/ghpvc/?username=lakshyaright&label=Profile%20Views&color=0078D4&style=for-the-badge" alt="Profile Views" />
</p>

<br />

<p align="center">
  <img src="https://raw.githubusercontent.com/lakshyaright/Lakshyaright/main/assets/terminal.svg?v=3" alt="Senior Azure DevOps Terminal Profile" width="100%" />
</p>

---

## 📊 4-Year Production Impact at a Glance

<p align="center">
  <img src="https://raw.githubusercontent.com/lakshyaright/Lakshyaright/main/assets/metrics.svg?v=3" alt="4-Year Azure DevOps Production Metrics" width="100%" />
</p>

> **Core Engineering Philosophy:** Every piece of cloud infrastructure should be **version-controlled**, **security-scanned before merge**, **observable in real time**, and **reproducible from scratch in minutes**. Over the past **4+ years**, I have built enterprise Azure Landing Zones, modular Terraform libraries, automated CI/CD platforms, and production AKS environments engineered for high availability and cost efficiency.

---

## 🏗️ Enterprise Azure CI/CD & AKS GitOps Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/lakshyaright/Lakshyaright/main/assets/architecture.svg?v=3" alt="Enterprise Azure CI/CD & AKS GitOps Architecture" width="100%" />
</p>

<details>
<summary><b>🔎 Expand Interactive Mermaid Pipeline Diagram &amp; Technical Controls</b></summary>
<br />

```mermaid
flowchart LR
    subgraph DEV [Source &amp; Governance]
        A[Developer PR] --> B[Azure Repos / GitHub]
        B --> C[Branch Policy &amp; Reviews]
    end
    subgraph CI [Automated CI &amp; DevSecOps]
        C --> D[Azure Pipelines / GitHub Actions]
        D --> E[SonarQube SAST]
        D --> F[Trivy CVE Scanner]
        E &amp; F --> G[Docker Build]
        G --> H[(Azure Container Registry)]
    end
    subgraph CD [IaC &amp; GitOps Delivery]
        I[25+ Terraform Modules] -->|Provisions Hub-Spoke &amp; AKS| J[(Microsoft Azure)]
        H --> K[ArgoCD / Helm 3]
        K -->|Canary &amp; Blue-Green| L[AKS Production Clusters]
    end
    subgraph SRE [Observability &amp; DR]
        L --> M[Azure Monitor &amp; KQL]
        L --> N[Prometheus &amp; Grafana]
        L --> O[Recovery Services Vault]
    end
```

- **Zero-Trust Secret Handling:** Azure Key Vault Secrets Store CSI Driver + Managed Identities (zero hardcoded credentials).
- **Immutable Releases:** Semantic image tags pushed to ACR, promoted across Dev → UAT → Prod via GitOps PRs.
- **Automated Resilience:** Horizontal Pod Autoscaling (HPA), Cluster Autoscaler, and automated Backup Policies via Recovery Services Vault.

</details>

---

## 📦 Featured Azure Terraform Module Ecosystem (Live Repositories)

A curated production catalog of **25+ reusable Terraform modules** built across networking, compute, security, data, and observability pillars of an Enterprise Azure Landing Zone:

<table>
  <thead>
    <tr>
      <th align="left" width="24%">Azure Pillar</th>
      <th align="left" width="76%">Production Terraform Modules (Click to Explore)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>☸️ Compute &amp; Containers</b></td>
      <td>
        <a href="https://github.com/lakshyaright/terraform-azure-kubernetes-service"><code>terraform-azure-kubernetes-service</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-container-registry"><code>terraform-azure-container-registry</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-app-service"><code>terraform-azure-app-service</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-function-app"><code>terraform-azure-function-app</code></a>
      </td>
    </tr>
    <tr>
      <td><b>🌐 Zero-Trust Networking</b></td>
      <td>
        <a href="https://github.com/lakshyaright/terraform-azure-virtual-network"><code>terraform-azure-virtual-network</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-firewall"><code>terraform-azure-firewall</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-vpn-gateway"><code>terraform-azure-vpn-gateway</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-bastion"><code>terraform-azure-bastion</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-private-endpoint"><code>terraform-azure-private-endpoint</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-private-dns-zone"><code>terraform-azure-private-dns-zone</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-network-security-group"><code>terraform-azure-network-security-group</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-route-table"><code>terraform-azure-route-table</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-subnet"><code>terraform-azure-subnet</code></a>
      </td>
    </tr>
    <tr>
      <td><b>🔒 Security &amp; Identity</b></td>
      <td>
        <a href="https://github.com/lakshyaright/terraform-azure-key-vault"><code>terraform-azure-key-vault</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-managed-identity"><code>terraform-azure-managed-identity</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-role-assignment"><code>terraform-azure-role-assignment</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-resource-group"><code>terraform-azure-resource-group</code></a>
      </td>
    </tr>
    <tr>
      <td><b>🗄️ Data &amp; Messaging</b></td>
      <td>
        <a href="https://github.com/lakshyaright/terraform-azure-sql-database"><code>terraform-azure-sql-database</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-cosmos-db"><code>terraform-azure-cosmos-db</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-event-hub"><code>terraform-azure-event-hub</code></a>
      </td>
    </tr>
    <tr>
      <td><b>📈 Monitoring &amp; DR</b></td>
      <td>
        <a href="https://github.com/lakshyaright/terraform-azure-log-analytics-workspace"><code>terraform-azure-log-analytics-workspace</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-application-insights"><code>terraform-azure-application-insights</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-monitor-action-group"><code>terraform-azure-monitor-action-group</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-recovery-services-vault"><code>terraform-azure-recovery-services-vault</code></a> •
        <a href="https://github.com/lakshyaright/terraform-azure-backup-policy"><code>terraform-azure-backup-policy</code></a>
      </td>
    </tr>
    <tr>
      <td><b>🚀 End-to-End DevOps</b></td>
      <td>
        <a href="https://github.com/lakshyaright/DevOps_Projects_2025_2026"><code>DevOps_Projects_2025_2026</code></a> •
        <a href="https://github.com/lakshyaright/deployment_docker_app"><code>deployment_docker_app</code></a> •
        <a href="https://github.com/lakshyaright/Devops-prepration"><code>Devops-prepration</code></a>
      </td>
    </tr>
  </tbody>
</table>

---

## 🛠️ Cloud & DevOps Tech Stack

<table>
  <tr>
    <td width="50%" valign="top">
      <b>☁️ Microsoft Azure Cloud</b><br /><br />
      <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/AKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/ACR-0078D4?style=flat-square&logo=docker&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Azure_Firewall_%26_VNet-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Private_Endpoints-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/App_Service_%26_Functions-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
    </td>
    <td width="50%" valign="top">
      <b>📜 Infrastructure as Code &amp; Config</b><br /><br />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Azure_Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/ARM_Templates-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Modular_Landing_Zones-5C4EE5?style=flat-square&logo=terraform&logoColor=white" height="26" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>⚡ CI/CD, Containers &amp; GitOps</b><br /><br />
      <img src="https://img.shields.io/badge/Azure_DevOps_Pipelines-0078D4?style=flat-square&logo=azuredevops&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/ArgoCD-EF6033?style=flat-square&logo=argo&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Helm_3-0F1689?style=flat-square&logo=helm&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" height="26" />
    </td>
    <td width="50%" valign="top">
      <b>🔒 DevSecOps, Observability &amp; Scripting</b><br /><br />
      <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aquasec&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Azure_Monitor_%26_KQL-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" height="26" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" height="26" />
    </td>
  </tr>
</table>

---

## 🏆 Enterprise Engineering Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. Enterprise Azure Landing Zone &amp; Zero-Trust Network</h4>
      <ul>
        <li>Architected multi-subscription Hub-Spoke topologies with <b>Azure Firewall, VPN Gateway, Bastion, Private Endpoints &amp; Private DNS Zones</b>.</li>
        <li>Standardized 25+ reusable <b>Terraform modules</b> with remote state locking, Azure Policy guardrails, and RBAC least-privilege enforcement.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>2. Multi-Region AKS &amp; Declarative GitOps</h4>
      <ul>
        <li>Operated production <b>Azure Kubernetes Service (AKS)</b> clusters with autoscaling node pools, Azure CNI, and Key Vault CSI secret injection.</li>
        <li>Automated canary and blue/green rollouts via <b>ArgoCD &amp; Helm</b>, cutting release cycles from hours to under 12 minutes.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. Shift-Left DevSecOps CI/CD Automation</h4>
      <ul>
        <li>Engineered reusable YAML templates in <b>Azure DevOps &amp; GitHub Actions</b> with automated build, test, and immutable ACR image publishing.</li>
        <li>Integrated <b>SonarQube quality gates &amp; Trivy CVE scanning</b> into pull requests to block vulnerable deployments automatically.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>4. Full-Stack SRE Observability &amp; FinOps</h4>
      <ul>
        <li>Built unified telemetry and alerting with <b>Azure Monitor, Log Analytics (KQL), Application Insights, Prometheus &amp; Grafana</b>.</li>
        <li>Automated Backup Policies, Recovery Services Vault DR, and Spot/right-sizing optimization achieving <b>35%+ cloud cost savings</b>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📈 GitHub Activity & Contribution Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=lakshyaright&show_icons=true&theme=tokyonight&bg_color=080F1E&title_color=38BDF8&icon_color=38BDF8&text_color=CBD5E1&border_color=1E3A5F&count_private=true&include_all_commits=true" alt="Sonu Yadav GitHub Stats" height="178" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=lakshyaright&theme=tokyonight&background=080F1E&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=CBD5E1&dates=94A3B8&border=1E3A5F" alt="Sonu Yadav GitHub Streak" height="178" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=lakshyaright&bg_color=080F1E&color=CBD5E1&line=38BDF8&point=7DD3FC&area=true&area_color=0284C7&border_color=1E3A5F&custom_title=Contribution%20Velocity%20%E2%80%94%20lakshyaright" alt="Contribution Activity Graph" width="96%" />
</p>

---

## 📬 Let's Connect

<p align="center">
  Open to <b>Senior Azure DevOps Engineer</b>, <b>Cloud Platform Engineer</b>, and <b>SRE</b> collaborations.<br /><br />
  <a href="mailto:lakshyaright@gmail.com"><img src="https://img.shields.io/badge/Email_Me-lakshyaright%40gmail.com-0078D4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/lakshyaright"><img src="https://img.shields.io/badge/LinkedIn-Sonu_Yadav-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/lakshyaright?tab=repositories"><img src="https://img.shields.io/badge/Explore-50%2B_Repositories-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Repositories" /></a>
</p>

<p align="center">
  <sub>⚡ Engineered for <b>github.com/lakshyaright</b> • Senior Azure Cloud, Terraform IaC &amp; Kubernetes Platform Engineering</sub>
</p>
