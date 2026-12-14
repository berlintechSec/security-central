🛡️ Security Central — DevSecOps & Network Automation Hub

Centralized DevSecOps governance repository providing reusable GitHub Actions workflows for automated Infrastructure-as-Code (IaC) and Cloud Network Security audits across all organization repositories.

🚀 What It Does

Every Pull Request opened in connected repositories triggers an automated Principal Network & DevSecOps AI Audit that inspects code diffs before deployment for:
• Cloud Network & IPAM Risks: Exposed firewall/security group ports (0.0.0.0/0), overlapping or oversized CIDR blocks, accidental public IP assignments on backend resources, and DNS misconfigurations.
• IAM & Access Control: Overly permissive wildcard policies (Action: "*", Resource: "*") and privilege-escalation paths.
• Secrets & Data Protection: Hardcoded API keys, tokens, credentials, and unencrypted storage volumes or buckets.
• Actionable Remediation: Posts plain-English risk explanations, copy-pasteable code fixes, and CLI verification commands directly onto the Pull Request.

⚙️ How to Connect a Repository

To enforce this security gate on any repository inside the organization, add a .github/workflows/security.yml file to that repository:
yaml
name: DevSecOps Security Gate

on:
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read
  pull-requests: write

jobs:
  enforce-security:
    uses: YOUR-ORG-NAME/security-central/.github/workflows/ai-security-gate.yml@main
    secrets: inherit
Use code with caution.

🔐 Prerequisites

• GEMINI_API_KEY configured as an Organization secret (for public repositories) or a Repository secret (for private repositories).
• Workflow permissions set to Read and write under Settings → Actions → General.

🛠️ Covered Stack

• IaC & Configuration: Terraform, Ansible, Docker, Kubernetes
• Networking & DDI: AWS/Azure/GCP VPCs, CIDR Subnetting, Infoblox / NetBox IPAM, DNS Security
• CI/CD: GitHub Actions Reusable Workflows
