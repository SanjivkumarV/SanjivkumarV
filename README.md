from pathlib import Path

path = Path("/mnt/data/README.md")
readme = path.read_text(encoding="utf-8")

old_header = """<div align="center">

# Hi, I'm Sanjiv Kumar 👋

### Senior Azure DevOps Engineer | Azure Cloud | Terraform | CI/CD | DevSecOps

Vadodara, Gujarat, India

[LinkedIn](https://linkedin.com/in/sanjiv-kumar-837701444) · [Email](mailto:sanjivkumar10081988@gmail.com)

</div>"""

new_header = """<div align="center">

# Hi, I'm Sanjiv Kumar 👋

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=2F81F7&center=true&vCenter=true&width=760&lines=Senior+Azure+DevOps+Engineer;Azure+%7C+Terraform+%7C+CI%2FCD;Infrastructure+as+Code+%7C+DevSecOps;Automating+Secure+and+Scalable+Cloud+Platforms" alt="Animated typing introduction" />
</a>

Vadodara, Gujarat, India

[LinkedIn](https://linkedin.com/in/sanjiv-kumar-837701444) · [Email](mailto:sanjivkumar10081988@gmail.com)

</div>

---"""

if old_header in readme:
    readme = readme.replace(old_header, new_header, 1)
else:
    # Safe fallback: add animation immediately after the first H1.
    marker = "# Hi, I'm Sanjiv Kumar 👋"
    animation = """
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=2F81F7&center=true&vCenter=true&width=760&lines=Senior+Azure+DevOps+Engineer;Azure+%7C+Terraform+%7C+CI%2FCD;Infrastructure+as+Code+%7C+DevSecOps;Automating+Secure+and+Scalable+Cloud+Platforms" alt="Animated typing introduction" />
</a>
"""
    readme = readme.replace(marker, marker + "\n" + animation, 1)

# Add a compact animated divider/banner under the intro, using a remotely hosted SVG.
readme = readme.replace(
    "## 👨‍💻 About Me",
    """## ⚡ DevOps Focus

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=gradient" alt="Animated gradient divider" width="100%" />
</div>

## 👨‍💻 About Me""",
    1
)

path.write_text(readme, encoding="utf-8")
print(f"Updated: {path} ({path.stat().st_size} bytes)")
Cloud and DevOps**.

I work on designing, automating, and maintaining secure and scalable cloud infrastructure using Microsoft Azure, Terraform, and CI/CD practices. My focus areas include reusable Infrastructure as Code (IaC), Azure DevOps YAML pipelines, infrastructure security scanning, cloud networking, monitoring, and operational reliability.

- ☁️ Cloud platform: Microsoft Azure
- 🏗️ Infrastructure as Code: Terraform and reusable modules
- 🔄 CI/CD: Azure DevOps YAML Pipelines and GitHub Actions
- 🔐 DevSecOps: SonarQube, Checkov, tfsec, TFLint, and OWASP ZAP
- 📊 Monitoring: Azure Monitor, Log Analytics, Application Insights, Prometheus, and Grafana
- 🐳 Containers: Docker, Docker Compose, and Kubernetes/AKS fundamentals
- 💻 Scripting: PowerShell and Bash

## 🛠️ Technical Skills

| Area | Technologies and Skills |
|---|---|
| **Azure Infrastructure** | Azure Landing Zones, Management Groups, Subscriptions, Resource Groups, Azure Policy, RBAC, Hub-Spoke Architecture |
| **Azure Networking** | VNets, Subnets, NSGs, Azure Firewall, Load Balancers, Private Endpoints, Private DNS, VPN Gateway, VNet Peering |
| **Terraform / IaC** | Terraform, AzureRM Provider, reusable modules, remote backend, state management and locking, variables, outputs, data sources, dynamic blocks, workspaces, drift detection |
| **CI/CD & Version Control** | Azure DevOps YAML Pipelines, GitHub Actions, multi-stage pipelines, Git, GitHub, branching, pull requests, code reviews, artifact management |
| **DevSecOps** | SonarQube, Checkov, tfsec, TFLint, OWASP ZAP, static code analysis, infrastructure security scanning, security gates |
| **Monitoring & Observability** | Azure Monitor, Log Analytics Workspace, Azure Alerts, Application Insights, Prometheus, Grafana, metrics and log analysis |
| **Cost Optimization** | Azure Cost Management, budgets, utilization analysis, right-sizing, underutilized resource identification |
| **Containers** | Docker, Docker Compose, Dockerfile, container images, Kubernetes and AKS fundamentals |
| **Operating Systems & Scripting** | Windows, Linux (Ubuntu), PowerShell, Bash, system administration |

## 🚀 Featured Project

### Industrial IoT Real-Time Monitoring & Alerting Platform

**Technology:** Microsoft Azure · Terraform · Azure DevOps · Azure Event Hubs

Cloud-based, three-tier industrial IoT application concept for monitoring critical rotating equipment such as motors and pumps. The platform uses real-time telemetry to support live dashboards and automated alerts.

**Key areas of contribution:**
- Azure landing zone and cloud infrastructure setup
- Infrastructure provisioning and management using Terraform
- Azure DevOps pipeline implementation and automation
- DevSecOps tool integration into CI/CD workflows
- Git branching and source-control practices
- Application deployment support

## 💼 Professional Experience

- **Senior Azure DevOps Engineer** — ISHAN NETSOL PVT. LIMITED | Jan 2025 – Present
- **Azure DevOps Engineer** — RP&PMSL | Jun 2023 – Nov 2024
- **Cloud Engineer** — PRATAP TECHNOCRATES PVT. LTD | Mar 2022 – Jan 2023
- **IT Support Engineer** — GSP POWER SYSTEM PVT. LTD | May 2019 – Mar 2022
- **IT Support Engineer** — PLANET PCI INFOTECH LTD | May 2018 – Apr 2019
- **IT Desktop Engineer** — SGA COMMUNICATION LTD | Jul 2015 – Apr 2018

## 🎓 Education

- **Master of Engineering (M.E.)**, Industrial Engineering and Management — Ujjain Engineering College, 2015
- **Bachelor of Engineering (B.E.)**, Mechanical Engineering — Ujjain Engineering College, 2010

## 📫 Connect With Me

- **LinkedIn:** [Sanjiv Kumar](https://linkedin.com/in/sanjiv-kumar-837701444)
- **Email:** [sanjivkumar10081988@gmail.com](mailto:sanjivkumar10081988@gmail.com)

---

<div align="center">

*Building reliable cloud infrastructure through automation, security, and continuous improvement.*

</div>
"""

output_path = "/mnt/data/README.md"
pypandoc.convert_text(readme, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
