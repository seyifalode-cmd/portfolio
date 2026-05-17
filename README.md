# Cloud & Cybersecurity Engineering Portfolio

**Shaymill** · Cloud & Cybersecurity Engineer

This repo is the full index of my engineering projects, organised by discipline. Each project is hands-on and reflects real-world infrastructure, security, and DevOps challenges — not tutorials.

---

## Security & Threat Detection

### [k8s-container-security-pipeline](https://github.com/seyifalode-cmd/k8s-container-security-pipeline)
> Three-layer Kubernetes container security pipeline — Trivy image scanning + OPA Gatekeeper admission control + Falco runtime threat detection, built from scratch on a local Minikube cluster

- Wrote OPA Gatekeeper ConstraintTemplate in Rego to enforce a no-root policy — blocked a deliberately misconfigured pod at the admission webhook before it was ever scheduled
- Ran Trivy against the nginx image and surfaced 233 vulnerabilities including 3 CRITICAL CVEs embedded in the Debian base OS packages
- Deployed Falco via Helm with the modern eBPF driver — triggered a live shell-spawn alert in under 3 seconds with full pod and namespace forensic metadata
- Tested all three layers end-to-end with real terminal evidence and documented every result
- **Stack:** Trivy · OPA Gatekeeper · Falco · Helm · Minikube · kubectl · Rego · CIS Kubernetes Benchmark · NIST SP 800-190 · MITRE ATT&CK

---

### [crowdstrike-threat-hunt-portfolio](https://github.com/seyifalode-cmd/crowdstrike-threat-hunt-portfolio)
> Hypothesis-driven threat hunt against SCATTERED SPIDER (Octo Tempest) using CrowdStrike Falcon CQL

- Built 4 detection hypotheses targeting MFA fatigue, unauthorized account creation, lateral movement, and data exfiltration
- Wrote CrowdStrike Query Language (CQL) queries to surface each attack pattern
- Mapped all findings to MITRE ATT&CK Enterprise Framework v14
- Reconstructed a full 28-hour attack timeline from initial vishing call to $4.5M ransom demand
- **Stack:** CrowdStrike Falcon · MITRE ATT&CK · CQL

---

### [azure-cloud-security-lab](https://github.com/seyifalode-cmd/azure-cloud-security-lab)
> Hands-on Azure security lab — 7 completed labs covering Entra ID, RBAC, Key Vault, Defender for Cloud, Microsoft Sentinel, VNet/NSG, and Azure Monitor with KQL, all performed live in a real Azure environment

- Provisioned users with least-privilege roles via Microsoft Entra ID; implemented RBAC at scale with security groups
- Deployed Azure Key Vault with RBAC data plane separation and Soft Delete for regulated environments
- Configured Microsoft Sentinel SIEM with 7 data connectors and wrote KQL queries for brute force and unauthorized user creation detection
- Built automated Azure Monitor alert pipeline — live end-to-end test confirmed detection firing within 5 minutes
- Reviewed CSPM posture and regulatory compliance (PCI-DSS, ISO 27001, NIST, SOC 2) in Defender for Cloud
- **Stack:** Microsoft Entra ID · Azure RBAC · Key Vault · Defender for Cloud · Microsoft Sentinel · KQL · VNet · NSG · Azure Monitor

---

### [wiz-paloalto-cloud-ir-playbook](https://github.com/seyifalode-cmd/wiz-paloalto-cloud-ir-playbook)
> End-to-end cloud incident response playbook — Wiz Toxic Combination detection (S3 exposure + Log4Shell + IAM privilege escalation) with Palo Alto Cortex XDR automated containment on AWS

- Detected a 9.8/10 CRITICAL Toxic Combination: public S3 bucket + CVE-2021-44228 (Log4Shell) + AdministratorAccess IAM role
- Mapped full attack path from public internet to AWS account compromise using MITRE ATT&CK Cloud Matrix
- Documented 5-phase IR procedure: Detection → Containment (T+9 min) → Investigation → Eradication → Recovery
- Confirmed near-miss: no data exfiltration completed — 847,000 customer records protected
- **Stack:** Wiz CNAPP · Palo Alto Cortex XDR · XSOAR · AWS · MITRE ATT&CK Cloud · CIS AWS Benchmark

---

### [splunk-soc-monitoring-lab](https://github.com/seyifalode-cmd/splunk-soc-monitoring-lab)
> End-to-end SOC monitoring environment built in Splunk with detection rules and dashboards

- **Stack:** Splunk · SOC · SIEM · Detection Engineering

---

### [azure-key-vault-lab](https://github.com/seyifalode-cmd/azure-key-vault-lab)
> Secrets management and access policy automation using Azure Key Vault

- **Stack:** Azure · Key Vault · IAM · Secrets Management

---

## Cloud Infrastructure — AWS & Azure

### [disaster-recovery-strategy-aws](https://github.com/seyifalode-cmd/disaster-recovery-strategy-aws)
> Multi-region AWS DR architecture with RTO/RPO targets and automated failover

- **Stack:** AWS · Route 53 · RDS · S3 · Auto Scaling

---

### [aws-serverless-web-lambda](https://github.com/seyifalode-cmd/aws-serverless-web-lambda)
> Serverless web application deployed on AWS Lambda with API Gateway

- **Stack:** AWS Lambda · API Gateway · S3 · CloudFormation

---

### [aws-terraform-ec2-iac](https://github.com/seyifalode-cmd/aws-terraform-ec2-iac)
> EC2 infrastructure provisioned end-to-end with Terraform IaC

- **Stack:** AWS EC2 · Terraform · IaC

---

### [load-balanced-autoscaling-webservers](https://github.com/seyifalode-cmd/load-balanced-autoscaling-webservers)
> AWS ALB + Auto Scaling Group of web servers provisioned with Terraform

- **Stack:** AWS ALB · Auto Scaling · Terraform · EC2

---

### [terraform-remote-state-s3](https://github.com/seyifalode-cmd/terraform-remote-state-s3)
> Remote Terraform state management stored in AWS S3 with locking

- **Stack:** Terraform · AWS S3 · DynamoDB

---

### [modular-webserver-infrastructure](https://github.com/seyifalode-cmd/modular-webserver-infrastructure)
> Modular Terraform configuration for network and compute web infrastructure

- **Stack:** Terraform · AWS VPC · EC2 · Modules

---

### [python-appserver-provisioner](https://github.com/seyifalode-cmd/python-appserver-provisioner)
> Terraform + Ansible to provision EC2 and configure it as a Python application server

- **Stack:** Terraform · Ansible · AWS EC2 · Python

---

## Kubernetes & Containers

### [kubernetes-rolling-deployment-demo](https://github.com/seyifalode-cmd/kubernetes-rolling-deployment-demo)
> Zero-downtime rolling deployments on Kubernetes with health checks and rollback

- **Stack:** Kubernetes · Deployments · Rolling Updates · kubectl

---

### [kubernetes-core-namespaces-demo](https://github.com/seyifalode-cmd/kubernetes-core-namespaces-demo)
> Kubernetes namespace architecture and resource isolation patterns

- **Stack:** Kubernetes · Namespaces · RBAC

---

### [kubernetes-mysql-persistent-volume-demo](https://github.com/seyifalode-cmd/kubernetes-mysql-persistent-volume-demo)
> MySQL database running on Kubernetes with persistent volume claims

- **Stack:** Kubernetes · PVC · MySQL · StatefulSets

---

### [kubernetes-cluster-ec2-infrastructure](https://github.com/seyifalode-cmd/kubernetes-cluster-ec2-infrastructure)
> Kubernetes cluster provisioned on EC2 with Terraform — master and worker node setup

- **Stack:** Kubernetes · Terraform · AWS EC2

---

### [spring-boot-k8s-vulnerability-remediation](https://github.com/seyifalode-cmd/spring-boot-k8s-vulnerability-remediation)
> Spring Boot app containerised with Docker and hardened for Kubernetes deployment

- **Stack:** Spring Boot · Docker · Kubernetes · Security Hardening

---

### [docker-swarm-ec2-provisioner](https://github.com/seyifalode-cmd/docker-swarm-ec2-provisioner)
> Docker Swarm cluster provisioned on EC2 with Terraform and Ansible

- **Stack:** Docker Swarm · Terraform · Ansible · AWS EC2

---

### [ghost-blog-docker-compose](https://github.com/seyifalode-cmd/ghost-blog-docker-compose)
> Ghost blogging platform + MySQL deployed with Docker Compose and persistent volumes

- **Stack:** Docker Compose · Ghost · MySQL

---

### [docker-springboot-container-build](https://github.com/seyifalode-cmd/docker-springboot-container-build)
> Spring Boot application containerised and built with Docker

- **Stack:** Docker · Spring Boot · Maven

---

## CI/CD & Jenkins

### [jenkins-ci-cd-springboot-docker](https://github.com/seyifalode-cmd/jenkins-ci-cd-springboot-docker)
> Full Jenkins CI/CD pipeline for building and deploying a Spring Boot Docker application

- **Stack:** Jenkins · Spring Boot · Docker · CI/CD

---

### [jenkins-docker-springboot-ci](https://github.com/seyifalode-cmd/jenkins-docker-springboot-ci)
> Jenkins + Docker + Maven CI environment for Spring Boot builds on EC2

- **Stack:** Jenkins · Docker · Maven · Terraform · Ansible · EC2

---

### [jenkins-multi-node-infrastructure](https://github.com/seyifalode-cmd/jenkins-multi-node-infrastructure)
> Multi-node Jenkins master setup on EC2 supporting Java and Python builds

- **Stack:** Jenkins · Terraform · Ansible · EC2 · Multi-node

---

### [jenkins-groovy-reporting-library](https://github.com/seyifalode-cmd/jenkins-groovy-reporting-library)
> Reusable Jenkins Groovy shared library for generating formatted build reports

- **Stack:** Jenkins · Groovy · Shared Libraries

---

### [python-ci-cd-pipeline](https://github.com/seyifalode-cmd/python-ci-cd-pipeline)
> Jenkins + Ansible continuous delivery pipeline for Python applications

- **Stack:** Jenkins · Ansible · Python · CI/CD

---

## Ansible & Configuration Management

### [ansible-control-node-provisioner](https://github.com/seyifalode-cmd/ansible-control-node-provisioner)
> Terraform provisions an EC2 instance and configures it as an Ansible control node with SSH key generation

- **Stack:** Ansible · Terraform · EC2 · SSH

---

### [ansible-managed-nodes-provisioner](https://github.com/seyifalode-cmd/ansible-managed-nodes-provisioner)
> Terraform + Ansible to provision and configure EC2 managed nodes

- **Stack:** Ansible · Terraform · EC2

---

### [ansible-control-node-setup](https://github.com/seyifalode-cmd/ansible-control-node-setup)
> Ansible control node configuration with SSH key generation for multi-node management

- **Stack:** Ansible · SSH · EC2

---

### [ansible-sandbox-ec2](https://github.com/seyifalode-cmd/ansible-sandbox-ec2)
> EC2 sandbox environment with Ansible pre-installed for automation testing

- **Stack:** Ansible · Terraform · EC2

---

### [mariadb-ansible-setup](https://github.com/seyifalode-cmd/mariadb-ansible-setup)
> Ansible playbook to install MariaDB, create databases and users, and import SQL data

- **Stack:** Ansible · MariaDB · SQL

---

### [httpd-static-web-deployment](https://github.com/seyifalode-cmd/httpd-static-web-deployment)
> Apache HTTP Server installed and static web content deployed via Ansible on EC2

- **Stack:** Ansible · Apache HTTPD · EC2

---

## Terraform & IaC Testing

### [terratest-infrastructure](https://github.com/seyifalode-cmd/terratest-infrastructure)
> Modular Terraform infrastructure with automated testing using Terratest

- **Stack:** Terraform · Terratest · Go · IaC Testing

---

## Tech Stack Overview

| Domain | Technologies |
|--------|-------------|
| Cloud | AWS · Azure |
| Security | CrowdStrike Falcon · Splunk · OPA Gatekeeper · Trivy · Falco · MITRE ATT&CK · Azure Key Vault |
| IaC | Terraform · Ansible |
| Containers | Docker · Docker Compose · Docker Swarm |
| Orchestration | Kubernetes |
| CI/CD | Jenkins · Groovy · Python Pipelines |
| Languages | Python · Groovy · HCL · YAML · Bash |

---

> View my GitHub profile: [github.com/seyifalode-cmd](https://github.com/seyifalode-cmd)
