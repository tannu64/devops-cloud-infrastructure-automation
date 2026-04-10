# GitHub Actions Workflow Templates

**Workflow Automation | Matrix Builds | Reusable Workflows | Secrets Management | Auto-Deploy**

---

## Overview

Production-tested **GitHub Actions** workflow templates for CI/CD, security scanning, deployment automation, and repository management. Covers matrix builds, caching strategies, artifact management, environment protection rules, reusable workflows, and secrets handling.

---

## Workflow Catalog

| Workflow | Trigger | Steps | Deploy Target |
|---|---|---|---|
| **Node.js CI/CD** | Push/PR to main | Lint, test, build, deploy | Vercel/AWS/Railway |
| **Python CI/CD** | Push/PR to main | Lint, test, build, Docker push | AWS ECS/GCP |
| **Docker Build & Push** | Tag push | Build, scan, push to registry | ECR/GHCR/DockerHub |
| **Terraform Plan/Apply** | PR/merge to main | Init, validate, plan, apply | AWS/GCP/Azure |
| **Security Scan** | Schedule/PR | CodeQL, dependency audit, secrets | Report only |
| **Release & Changelog** | Tag push | Build, changelog, GitHub Release | NPM/PyPI/Docker |
| **Stale Issue Cleanup** | Schedule (weekly) | Label/close stale issues and PRs | GitHub repo |

---

## Matrix Build Example

```
MATRIX STRATEGY:
+----------------------------------------------------------+
|  OS:        [ubuntu-latest, macos-latest, windows-latest] |
|  Node:      [18, 20, 22]                                  |
|  Total:     3 x 3 = 9 parallel jobs                       |
+----------------------------------------------------------+
     |
     v
[ubuntu/18] [ubuntu/20] [ubuntu/22]
[macos/18]  [macos/20]  [macos/22]
[win/18]    [win/20]    [win/22]
```

---

## Secrets Management Best Practices

| Secret Type | Storage | Access Method |
|---|---|---|
| **API Keys** | GitHub Secrets | `${{ secrets.API_KEY }}` |
| **Cloud Credentials** | OIDC federation | Keyless auth (recommended) |
| **Docker Registry** | GitHub Secrets | `docker/login-action` |
| **Terraform State** | GitHub Secrets | Backend config vars |
| **Environment-Specific** | Environment secrets | Protected environments |

---

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

---

### Keywords
`GitHub Actions Workflows` `CI/CD Templates` `Matrix Builds` `Reusable Workflows` `GitHub Actions Secrets` `Automated Deployment` `GitHub Actions Docker` `Terraform GitHub Actions` `Security Scanning CI` `GitHub Workflow Automation`
