# Cybersecurity & Cloud Security Portfolio

**Oluwaseyi Michael Falode** · Cybersecurity Engineer · SOC · Detection Engineering · Incident Response · Cloud Security · Toronto, ON · [LinkedIn](https://www.linkedin.com/in/oluwaseyi-falode-bb3b1651)

This repo is the full index of my projects, covering SOC investigation, incident response, detection engineering and cloud security on AWS and Azure, plus the cloud infrastructure and DevOps projects behind them. Every project is hands-on, not a tutorial.

---

## SOC Investigation & Incident Triage

### [aws-cloudtrail-breach-investigation](https://github.com/seyifalode-cmd/aws-cloudtrail-breach-investigation)
> Investigating a real AWS breach for $0 — CloudTrail log analysis with the AWS CLI and jq, from raw JSON to proof of stolen credentials

- Downloaded 8 real CloudTrail files (37 events) from the flaws2.cloud Defender track and built a sorted attack timeline with jq
- Isolated the attacker's address (27 of 37 events), then pivoted from IP to identity to show a website visitor using the company's Lambda role
- Proved credential theft: the same temporary key (`ASIA…`) used by `awslambda-worker` inside AWS and by `aws-cli` on an external Mac 102 seconds later
- Reconstructed S3 and ECR enumeration and a second compromised role, flagged a Lambda logging gap, and wrote a response playbook mapped to MITRE ATT&CK
- Wrote a service-role-plus-CLI detection in XQL (Cortex XSIAM) with a jq mirror — 21/21 offline validation checks passed
- **Stack:** AWS CloudTrail · AWS CLI · jq · Bash · Cortex XSIAM XQL · MITRE ATT&CK · Incident Response

---

### [soc-identity-investigation-lab](https://github.com/seyifalode-cmd/soc-identity-investigation-lab)
> Suspicious login to verified recovery — KQL investigation, Jira case ownership, Python detection and verified containment

- Reconstructed a failed-then-successful login sequence and the follow-on application activity with KQL in Azure Data Explorer
- Documented the case in Jira with a linked follow-up and explicit unknowns (actor identity, password source, exposure scope)
- Built a sequence-based detector (three distinct failures before success within five minutes) — 10/10 test scenarios passed
- Replayed events through an alert worker: one alert despite duplicate delivery; containment verified (401/403) and recovery verified (200)
- **Stack:** KQL · Azure Data Explorer · Jira · Python (standard library) · Incident Response

---

### [soc-endpoint-investigation-lab](https://github.com/seyifalode-cmd/soc-endpoint-investigation-lab)
> Windows 11 endpoint investigation with Sysmon, PowerShell and Sigma

- Instrumented a Windows 11 ARM VM with Sysmon and investigated Event IDs 1, 3, 11 and 22 (process, network, file, DNS)
- Reconstructed process lineage, found and repaired a file-telemetry collection gap, and built scoped timelines in PowerShell
- Designed three experimental Sigma rules mapped to T1033, T1016 and T1059.001, checked against 24 synthetic test cases
- **Stack:** Sysmon · PowerShell · Get-WinEvent · Sigma · MITRE ATT&CK · UTM

---

### [azure-activity-sentinel-detection-lab](https://github.com/seyifalode-cmd/azure-activity-sentinel-detection-lab)
> Microsoft Sentinel detection and incident triage on Azure Activity Logs

- Verified data coverage, then hunted successful resource-tag writes and reconstructed the operation timeline with KQL
- Deployed an hourly scheduled analytics rule; two alerts became two incidents, each reviewed and closed as benign positive with written rationale
- Published an 8-query KQL library, clearly separating tested queries from proposed detections
- **Stack:** Microsoft Sentinel · Azure Activity Logs · Log Analytics · KQL

---

## Incident Response

### [wiz-paloalto-cloud-ir-playbook](https://github.com/seyifalode-cmd/wiz-paloalto-cloud-ir-playbook)
> End-to-end cloud incident response playbook — Wiz Toxic Combination detection (S3 exposure + Log4Shell + IAM privilege escalation) with Palo Alto Cortex XDR automated containment on AWS

- Detected a 9.8/10 CRITICAL Toxic Combination: public S3 bucket + CVE-2021-44228 (Log4Shell) + AdministratorAccess IAM role
- Mapped full attack path from public internet to AWS account compromise using MITRE ATT&CK Cloud Matrix
- Documented 5-phase IR procedure: Detection → Containment (T+9 min) → Investigation → Eradication → Recovery
- Confirmed near-miss: no data exfiltration completed — 847,000 customer records protected
- **Stack:** Wiz CNAPP · Palo Alto Cortex XDR · XSOAR · AWS · MITRE ATT&CK Cloud · CIS AWS Benchmark

---

### [soar-playbooks](https://github.com/seyifalode-cmd/soar-playbooks)
> Vendor-neutral SOAR playbooks with Python enrichment and human approval gates

- Phishing, suspicious login, malware/endpoint isolation and cloud misconfiguration playbooks with flow diagrams
- VirusTotal, MISP and IP geolocation enrichment scripts
- **Stack:** SOAR · Python · MITRE ATT&CK

---

## Detection Engineering & Cloud Security

### [siem-detection-noise-ranker](https://github.com/seyifalode-cmd/siem-detection-noise-ranker)
> A standard-library Python tool that ranks noisy SIEM detection rules by false-positive rate and names safe tuning candidates — a detection review meeting in a script

- Turns "that rule is noisy" into evidence: ranks every rule by false-positive rate, true positives, average time-to-close and busiest host, from a CSV of past alerts
- On 400 synthetic, seeded, reproducible alerts, the three rules deliberately made noisy (89%, 86%, 84% false) surface at the top on their own — the tool discovers the noise
- Names tuning candidates with a concrete action (exclude the verified source on the busiest host, or raise the threshold) and a three-month review date
- Guards against the obvious flaw — a 2-alert, 100%-false rule floating to the top — with an adjustable volume floor, proven by 14 offline validation checks
- **Stack:** Python (standard library) · Detection Engineering · SOC alert triage · MITRE ATT&CK

---

### [waf-web-attack-detection-lab](https://github.com/seyifalode-cmd/waf-web-attack-detection-lab)
> One web target behind two doors — ModSecurity (OWASP CRS) vs an unguarded app — showing what a WAF catches, what it misses, and how to find the rest in the logs

- Sent identical attacks to both doors: the WAF blocked SQL injection and a login bypass (`403`) that the unguarded door let through (`200` + an admin token)
- Showed the WAF miss a 50-password brute force (all `401`, none blocked) because each request looked normal — the attack is the rate, not the content
- Detected the brute force from the access log as a per-minute failed-login spike (MITRE T1110), then cut it with an nginx rate limit: 44 of 50 blocked with `429`
- Caught and documented a WAF false positive (CRS rule 949110 blocking the site's own `/socket.io/` traffic) and the narrow fix
- **Stack:** ModSecurity · OWASP Core Rule Set · OWASP Juice Shop · nginx · Docker · Bash · MITRE ATT&CK

---

### [operation-forager-detection-lab](https://github.com/seyifalode-cmd/operation-forager-detection-lab)
> Detection engineering lab around a malware-free, identity-focused intrusion

- Generated 51,225 labelled synthetic log events across web, cloud identity and cloud control-plane sources
- Built 4 behavioural detections in 3 structural shapes (correlation, single-event, threshold) — 4/4 detected, 0 false positives
- Added a threat actor profile, two IR playbooks and a human-in-the-loop AI triage validation exercise
- **Stack:** Python (standard library) · MITRE ATT&CK · Detection Engineering

---

### [aws-guardduty-threat-detection-pipeline](https://github.com/seyifalode-cmd/aws-guardduty-threat-detection-pipeline)
> AWS-native threat detection and automated response pipeline

- GuardDuty → EventBridge → SNS + Lambda → CloudTrail + S3 → CloudWatch, built from scratch
- Automated EC2 isolation on HIGH-severity findings with least-privilege IAM
- **Stack:** GuardDuty · EventBridge · SNS · Lambda · CloudTrail · S3 · CloudWatch · IAM

---

### [sigma-detection-rules](https://github.com/seyifalode-cmd/sigma-detection-rules)
> 15 MITRE ATT&CK-mapped Sigma rules with Splunk, Sentinel and Elastic translations

- Rules span credential access, initial access, lateral movement, exfiltration, persistence, defense evasion and impact
- Every push is validated in GitHub Actions (required fields, unique UUIDs, ATT&CK tags, all three translations present)
- **Stack:** Sigma · Splunk SPL · Sentinel KQL · Elastic · GitHub Actions

---

### [entra-conditional-access-lab](https://github.com/seyifalode-cmd/entra-conditional-access-lab)
> Zero Trust identity framework on Microsoft Entra ID Premium P2

- 5 Conditional Access policies (MFA, geo-blocking, compliant device, privileged access, vendor restriction)
- Graph API JSON, PowerShell deployment scripts and What If validation
- **Stack:** Microsoft Entra ID · Conditional Access · Intune · Microsoft Graph · PowerShell

---

### [process-injection-detection-lab](https://github.com/seyifalode-cmd/process-injection-detection-lab)
> Defender's view of Windows process injection (T1055)

- Narrow Sysmon config (Event IDs 1, 7, 8, 10) and SPL/KQL detections with an explicit allowlist and limitations
- **Status:** write-up and detections complete; VM validation pending
- **Stack:** Sysinternals · Sysmon · Splunk SPL · KQL · MITRE ATT&CK

---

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

### [splunk-soc-monitoring-lab](https://github.com/seyifalode-cmd/splunk-soc-monitoring-lab)
> SOC monitoring environment in Splunk Enterprise — SPL queries, saved reports, a scheduled alert and a six-panel dashboard

- Wrote ten SPL queries across internal and audit indexes, including burst-traffic detection
- Built four saved reports, a weekly threshold alert and a six-panel SOC dashboard
- **Stack:** Splunk · SPL · Dashboard Studio · SOC

---

### [azure-key-vault-lab](https://github.com/seyifalode-cmd/azure-key-vault-lab)
> Two Azure Key Vaults with contrasting access models — Vault Access Policy vs Azure RBAC

- Demonstrated purge protection, soft-delete name reservation and data-plane least privilege (Owner ≠ secret access)
- Reproduced and fixed an RBAC access error with a scoped Key Vault Administrator assignment
- **Stack:** Azure Key Vault · Azure RBAC · IAM · Secrets Management

---

## Cloud Infrastructure & DevOps

AWS and Azure infrastructure, containers and automation: the cloud engineering foundation behind my security work.

### Cloud Infrastructure — AWS & Azure

#### [disaster-recovery-strategy-aws](https://github.com/seyifalode-cmd/disaster-recovery-strategy-aws)
> Multi-region AWS DR architecture with RTO/RPO targets and automated failover

- **Stack:** AWS · Route 53 · RDS · S3 · Auto Scaling

---

#### [aws-serverless-web-lambda](https://github.com/seyifalode-cmd/aws-serverless-web-lambda)
> Serverless web application deployed on AWS Lambda with API Gateway

- **Stack:** AWS Lambda · API Gateway · S3 · CloudFormation

---

#### [aws-terraform-ec2-iac](https://github.com/seyifalode-cmd/aws-terraform-ec2-iac)
> EC2 infrastructure provisioned end-to-end with Terraform IaC

- **Stack:** AWS EC2 · Terraform · IaC

---

#### [load-balanced-autoscaling-webservers](https://github.com/seyifalode-cmd/load-balanced-autoscaling-webservers)
> AWS ALB + Auto Scaling Group of web servers provisioned with Terraform

- **Stack:** AWS ALB · Auto Scaling · Terraform · EC2

---

#### [terraform-remote-state-s3](https://github.com/seyifalode-cmd/terraform-remote-state-s3)
> Remote Terraform state management stored in AWS S3 with locking

- **Stack:** Terraform · AWS S3 · DynamoDB

---

#### [modular-webserver-infrastructure](https://github.com/seyifalode-cmd/modular-webserver-infrastructure)
> Modular Terraform configuration for network and compute web infrastructure

- **Stack:** Terraform · AWS VPC · EC2 · Modules

---

#### [python-appserver-provisioner](https://github.com/seyifalode-cmd/python-appserver-provisioner)
> Terraform + Ansible to provision EC2 and configure it as a Python application server

- **Stack:** Terraform · Ansible · AWS EC2 · Python

---

### Kubernetes & Containers

#### [spring-boot-k8s-vulnerability-remediation](https://github.com/seyifalode-cmd/spring-boot-k8s-vulnerability-remediation)
> Spring Boot API with a hardened container image (JRE-only base, non-root user) deployed to Kubernetes behind a LoadBalancer

- **Stack:** Kubernetes · Docker · Spring Boot · Maven · Container Security

---

#### [kubernetes-rolling-deployment-demo](https://github.com/seyifalode-cmd/kubernetes-rolling-deployment-demo)
> Zero-downtime rolling deployments on Kubernetes with health checks and rollback

- **Stack:** Kubernetes · Deployments · Rolling Updates · kubectl

---

#### [kubernetes-core-namespaces-demo](https://github.com/seyifalode-cmd/kubernetes-core-namespaces-demo)
> Kubernetes namespace architecture and resource isolation patterns

- **Stack:** Kubernetes · Namespaces · RBAC

---

#### [kubernetes-mysql-persistent-volume-demo](https://github.com/seyifalode-cmd/kubernetes-mysql-persistent-volume-demo)
> MySQL database running on Kubernetes with persistent volume claims

- **Stack:** Kubernetes · PVC · MySQL · StatefulSets

---

#### [kubernetes-cluster-ec2-infrastructure](https://github.com/seyifalode-cmd/kubernetes-cluster-ec2-infrastructure)
> Kubernetes cluster provisioned on EC2 with Terraform — master and worker node setup

- **Stack:** Kubernetes · Terraform · AWS EC2

---

#### [docker-swarm-ec2-provisioner](https://github.com/seyifalode-cmd/docker-swarm-ec2-provisioner)
> Docker Swarm cluster provisioned on EC2 with Terraform and Ansible

- **Stack:** Docker Swarm · Terraform · Ansible · AWS EC2

---

#### [ghost-blog-docker-compose](https://github.com/seyifalode-cmd/ghost-blog-docker-compose)
> Ghost blogging platform + MySQL deployed with Docker Compose and persistent volumes

- **Stack:** Docker Compose · Ghost · MySQL

---

#### [docker-springboot-container-build](https://github.com/seyifalode-cmd/docker-springboot-container-build)
> Spring Boot application containerised and built with Docker

- **Stack:** Docker · Spring Boot · Maven

---

### CI/CD & Jenkins

#### [jenkins-groovy-reporting-library](https://github.com/seyifalode-cmd/jenkins-groovy-reporting-library)
> Jenkins Shared Library in Groovy that prints a standardised build report in any pipeline

- **Stack:** Jenkins · Groovy · Jenkins Shared Libraries

---

#### [jenkins-ci-cd-springboot-docker](https://github.com/seyifalode-cmd/jenkins-ci-cd-springboot-docker)
> Full Jenkins CI/CD pipeline for building and deploying a Spring Boot Docker application

- **Stack:** Jenkins · Spring Boot · Docker · CI/CD

---

#### [jenkins-docker-springboot-ci](https://github.com/seyifalode-cmd/jenkins-docker-springboot-ci)
> Jenkins + Docker + Maven CI environment for Spring Boot builds on EC2

- **Stack:** Jenkins · Docker · Maven · Terraform · Ansible · EC2

---

#### [jenkins-multi-node-infrastructure](https://github.com/seyifalode-cmd/jenkins-multi-node-infrastructure)
> Multi-node Jenkins master setup on EC2 supporting Java and Python builds

- **Stack:** Jenkins · Terraform · Ansible · EC2 · Multi-node

---

#### [python-ci-cd-pipeline](https://github.com/seyifalode-cmd/python-ci-cd-pipeline)
> Jenkins + Ansible continuous delivery pipeline for Python applications

- **Stack:** Jenkins · Ansible · Python · CI/CD

---

### Ansible & Configuration Management

#### [ansible-control-node-provisioner](https://github.com/seyifalode-cmd/ansible-control-node-provisioner)
> Terraform provisions an EC2 instance and configures it as an Ansible control node with SSH key generation

- **Stack:** Ansible · Terraform · EC2 · SSH

---

#### [ansible-managed-nodes-provisioner](https://github.com/seyifalode-cmd/ansible-managed-nodes-provisioner)
> Terraform + Ansible to provision and configure EC2 managed nodes

- **Stack:** Ansible · Terraform · EC2

---

#### [ansible-control-node-setup](https://github.com/seyifalode-cmd/ansible-control-node-setup)
> Ansible control node configuration with SSH key generation for multi-node management

- **Stack:** Ansible · SSH · EC2

---

#### [ansible-sandbox-ec2](https://github.com/seyifalode-cmd/ansible-sandbox-ec2)
> EC2 sandbox environment with Ansible pre-installed for automation testing

- **Stack:** Ansible · Terraform · EC2

---

#### [mariadb-ansible-setup](https://github.com/seyifalode-cmd/mariadb-ansible-setup)
> Ansible playbook to install MariaDB, create databases and users, and import SQL data

- **Stack:** Ansible · MariaDB · SQL

---

#### [httpd-static-web-deployment](https://github.com/seyifalode-cmd/httpd-static-web-deployment)
> Apache HTTP Server installed and static web content deployed via Ansible on EC2

- **Stack:** Ansible · Apache HTTPD · EC2

---

### Lab Environment

#### [ubuntu-24.04-on-apple-silicon-using-utm](https://github.com/seyifalode-cmd/ubuntu-24.04-on-apple-silicon-using-utm)
> Ubuntu 24.04 LTS (ARM) virtualized on Apple Silicon with UTM

- **Stack:** UTM · Ubuntu · Linux

---

### Terraform & IaC Testing

#### [terratest-infrastructure](https://github.com/seyifalode-cmd/terratest-infrastructure)
> Modular Terraform infrastructure with automated testing using Terratest

- **Stack:** Terraform · Terratest · Go · IaC Testing

---

## Tech Stack Overview

| Domain | Technologies |
|--------|-------------|
| SOC & Incident Response | Alert triage · timeline reconstruction · threat hunting · containment & recovery verification · Jira case management · IR playbooks |
| Detection & SIEM | Microsoft Sentinel · Splunk · Elastic · Palo Alto Cortex XSIAM / XDR · CrowdStrike Falcon · Sigma · MITRE ATT&CK · SOAR |
| Cloud Security | AWS CloudTrail · GuardDuty · IAM · Microsoft Entra ID · Conditional Access · Defender for Cloud · Azure Key Vault · Wiz · Trivy · OPA Gatekeeper · Falco |
| Endpoint | Sysmon · Sysinternals · Windows Event Logs · PowerShell |
| Query & Scripting | KQL · SPL · XQL · jq · Python · PowerShell · Bash |
| Infrastructure | AWS · Azure · Terraform · Ansible · Docker · Kubernetes · Jenkins |

---

> View my GitHub profile: [github.com/seyifalode-cmd](https://github.com/seyifalode-cmd)
