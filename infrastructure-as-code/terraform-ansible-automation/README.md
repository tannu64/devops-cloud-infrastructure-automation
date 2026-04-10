# Terraform & Ansible Automation

**Terraform Modules | Ansible Playbooks | Remote State | Secret Injection | Multi-Environment Deployment**

---

## Overview

Modular **Terraform** configurations and **Ansible** playbooks for provisioning and configuring production infrastructure across AWS, GCP, and Azure. This covers reusable Terraform modules, remote state management (S3/GCS), variable injection, Ansible inventory management, role-based playbooks, and Vault secret integration.

---

## Architecture

```
+------------------------------------------------------------------+
|  TERRAFORM (Provisioning)          ANSIBLE (Configuration)        |
|                                                                    |
|  +------------------------+       +------------------------+      |
|  | modules/               |       | roles/                 |      |
|  |   vpc/                 |       |   nginx/               |      |
|  |   ec2/                 |       |   docker/              |      |
|  |   rds/                 |       |   monitoring/          |      |
|  |   s3/                  |       |   security-hardening/  |      |
|  |   iam/                 |       |   app-deploy/          |      |
|  +----------+-------------+       +----------+-------------+      |
|             |                                |                     |
|             v                                v                     |
|  +----------+-------------+       +----------+-------------+      |
|  | terraform apply        |       | ansible-playbook       |      |
|  | --> Creates infra      |  -->  | --> Configures servers  |     |
|  | --> Outputs IPs/DNS    |       | --> Deploys apps        |     |
|  +------------------------+       +------------------------+      |
|                                                                    |
|  STATE: S3 + DynamoDB lock    INVENTORY: Dynamic from Terraform   |
+------------------------------------------------------------------+
```

---

## Terraform Module Library

| Module | Resources Created | Variables |
|---|---|---|
| **vpc** | VPC, subnets, IGW, NAT, route tables | CIDR, AZs, public/private |
| **ec2** | EC2 instances, security groups, EBS | AMI, instance type, key pair |
| **rds** | RDS instance, subnet group, parameter group | Engine, size, multi-AZ |
| **ecs** | ECS cluster, task defs, services, ALB | Container image, CPU/mem |
| **s3** | S3 bucket, policies, lifecycle rules | Bucket name, versioning |
| **iam** | IAM roles, policies, instance profiles | Policy ARNs, principals |
| **cloudfront** | CDN distribution, origin, cache behavior | Domain, cert ARN |

---

## Ansible Role Library

| Role | Purpose | Platforms |
|---|---|---|
| **common** | Base packages, timezone, NTP, users | Ubuntu, Debian, RHEL |
| **docker** | Docker Engine + Compose installation | Ubuntu, Debian |
| **nginx** | Nginx + SSL + reverse proxy config | Ubuntu, Debian |
| **monitoring** | Prometheus node exporter + Grafana agent | All Linux |
| **security-hardening** | SSH hardening, firewall, fail2ban | All Linux |
| **app-deploy** | Application deployment + health checks | All Linux |
| **backup** | Restic automated backup setup | All Linux |

---

## Multi-Environment Strategy

```
environments/
├── dev/
│   ├── main.tf          (smaller instances, single AZ)
│   ├── variables.tf
│   └── terraform.tfvars
├── staging/
│   ├── main.tf          (production-like, limited scale)
│   ├── variables.tf
│   └── terraform.tfvars
└── production/
    ├── main.tf          (full HA, multi-AZ, auto-scaling)
    ├── variables.tf
    └── terraform.tfvars
```

---

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`Terraform Modules` `Ansible Playbooks` `Remote State Management` `Multi-Cloud IaC` `Terraform AWS` `Ansible Roles` `Infrastructure Provisioning` `Configuration Automation` `Terraform Best Practices` `DevOps Automation Engineer`
