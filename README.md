# Adrián Tamargo

**Cloud & DevOps Engineer in Barcelona.**

I build and operate cloud infrastructure, define it as code and automate the operational work around it. Most of what I ship is OpenTofu, Terraform, Ansible, Python and PowerShell, on Azure, AWS and my own Proxmox cluster.

Bilingual in English and Spanish.

## Featured projects

### [SRE FUBANX](https://sre.fubanx.com)

An event-driven SRE agent on Azure Functions. Every morning it reads Hacker News and ops subreddits, scores real operational pain with an LLM, and puts a human in front of every risky decision through Discord triage. Approved cases go to an engineering model that iterates against a deterministic QA wall (Python AST rules, PowerShell parser, `tofu validate`, a README reviewer and a security gate) until the fix ships as a pull request. Each pull request costs about $0.08.

Azure Functions · Storage Queues and Tables · OpenTofu · Python 3.12 · Next.js · Discord interactions

[sre.fubanx.com](https://sre.fubanx.com) · [AdrianStudio/fubanx](https://github.com/AdrianStudio/fubanx)

### [fubanx-solutions](https://github.com/AdrianStudio/fubanx-solutions)

The output of FUBANX: remediation scripts and infrastructure modules for problems people reported in the wild, each one reviewed and merged by hand. Organized as `<stack>/<category>/<project>/`, every solution ships with its own README, runs as a dry run by default and needs an explicit flag to change anything.

Python · PowerShell · OpenTofu

### [aegis-homelab](https://github.com/AdrianStudio/aegis-homelab)

My homelab as an engineering project, in active development. OpenTofu provisions one VM per physical Proxmox node from cloud-init templates, and Ansible prepares the OS and bootstraps a three-server K3s cluster with embedded etcd, so losing a node keeps quorum. Design decisions are recorded as ADRs. Backups, observability and GitOps come next.

Proxmox · OpenTofu · Ansible · K3s · Ubuntu Server 24.04

### [azure-lab-projects](https://github.com/AdrianStudio/azure-lab-projects)

Azure architecture labs that start from a business scenario, compare design options and end in a working deployment: RBAC and Key Vault with data plane separation, network isolation with Private Endpoints and Bastion, and storage lifecycle policies with cost comparison.

Azure · Entra ID · Key Vault · Virtual Network · Storage

### [aws-core-terraform](https://github.com/AdrianStudio/aws-core-terraform)

Modular AWS environment in Terraform: VPC across two availability zones with Flow Logs, EC2 with IMDSv2 and encrypted volumes, a versioned KMS-encrypted S3 bucket, least-privilege IAM and remote state. GitHub Actions runs `terraform validate` and tfsec on every push. A boto3 script covers day-to-day inspection.

Terraform · AWS · GitHub Actions · tfsec · Python

## Stack

| Area | Tools |
| --- | --- |
| Cloud | Azure, AWS, Microsoft 365, Entra ID |
| Infrastructure as Code | OpenTofu, Terraform, Ansible |
| Containers | Kubernetes, K3s |
| Virtualization | VMware vSphere, Proxmox, Citrix Cloud |
| CI/CD and secrets | GitHub Actions, GitLab CI, HashiCorp Vault |
| Languages | Python, PowerShell, Bash |

## Certifications

- Microsoft Certified: Azure Fundamentals (AZ-900)
- Cambridge C1 Advanced (English)

## Contact

[![fubanx.com](https://img.shields.io/badge/fubanx.com-111111?style=flat)](https://fubanx.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/adrian-tamargo/)
[![Email](https://img.shields.io/badge/adrian%40fubanx.com-555555?style=flat)](mailto:adrian@fubanx.com)
