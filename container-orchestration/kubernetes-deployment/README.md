# Kubernetes Deployment - Manifests, Helm Charts, Scaling & Monitoring

> Production Kubernetes cluster management covering deployment strategies, Helm chart development, horizontal/vertical autoscaling, service mesh, network policies, and cluster monitoring across EKS, AKS, and GKE.

---

## Overview

Kubernetes is the industry standard for container orchestration at scale. I have designed, deployed, and managed Kubernetes clusters for clients running everything from 10-pod development environments to 500+ pod production platforms serving millions of requests. This section covers the manifests, Helm charts, scaling strategies, and operational patterns I apply to every K8s engagement.

**Tanveer Hussain** -- Kubernetes & Container Orchestration Engineer

- [Upwork Profile](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)
- [LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/)
- [GitHub](https://github.com/tannu64)

---

## Kubernetes Cluster Architecture

```
+------------------------------------------------------------------+
|                    KUBERNETES CLUSTER                            |
+------------------------------------------------------------------+
|                                                                  |
|  CONTROL PLANE (Managed: EKS / AKS / GKE)                       |
|  +------------------+  +------------+  +------------------+     |
|  | API Server       |  | etcd       |  | Scheduler        |     |
|  | (kube-apiserver) |  | (state)    |  | Controller Mgr   |     |
|  +------------------+  +------------+  +------------------+     |
|                                                                  |
|  DATA PLANE                                                      |
|  +---------------------------+  +---------------------------+   |
|  | NODE POOL: System         |  | NODE POOL: Application    |   |
|  | 3x m5.large               |  | 5-15x m5.xlarge (ASG)     |   |
|  |                           |  |                           |   |
|  | CoreDNS                   |  | App Deployments           |   |
|  | Metrics Server            |  | CronJobs                  |   |
|  | Ingress Controller        |  | StatefulSets              |   |
|  | Cert-Manager              |  | DaemonSets                |   |
|  | Kube-State-Metrics        |  | Jobs                      |   |
|  +---------------------------+  +---------------------------+   |
|                                                                  |
|  +---------------------------+  +---------------------------+   |
|  | NODE POOL: GPU            |  | NODE POOL: Spot/Preempt   |   |
|  | 2x p3.2xlarge             |  | 3-10x m5.xlarge (Spot)    |   |
|  |                           |  |                           |   |
|  | ML Inference Pods         |  | Batch Processing          |   |
|  | NVIDIA Device Plugin      |  | Non-critical Workers      |   |
|  +---------------------------+  +---------------------------+   |
+------------------------------------------------------------------+
```

---

## Deployment Strategies

### Rolling Update vs Blue-Green vs Canary

```
ROLLING UPDATE                 BLUE-GREEN                   CANARY
+------+------+               +------+------+              +------+------+
| v1   | v1   |               | v1   | v1   |  (blue)      | v1   | v1   |
| v1   | v2   |  (in progress)| v2   | v2   |  (green)     | v1   | v2   |  (5% traffic)
| v2   | v2   |  (complete)   |      |      |              | v2   | v2   |  (100% traffic)
+------+------+               +------+------+              +------+------+

Best: Standard              Best: Instant                Best: Risk
      deployments                 rollback                     mitigation
```

| Strategy | Downtime | Rollback Speed | Resource Cost | Risk Level |
|----------|----------|---------------|---------------|------------|
| Rolling Update | Zero | Medium (rolling back) | 1x + surge | Low |
| Blue-Green | Zero | Instant (switch service) | 2x during deploy | Very Low |
| Canary | Zero | Fast (shift traffic back) | 1x + canary pods | Very Low |
| Recreate | Brief | Slow (redeploy previous) | 1x | High |

---

## Helm Chart Management

### Chart Repository Structure

```
charts/
+-- my-application/
    +-- Chart.yaml              # Chart metadata, version, dependencies
    +-- values.yaml             # Default values
    +-- values-staging.yaml     # Staging overrides
    +-- values-production.yaml  # Production overrides
    +-- templates/
    |   +-- deployment.yaml     # Deployment manifest
    |   +-- service.yaml        # Service manifest
    |   +-- ingress.yaml        # Ingress rules
    |   +-- hpa.yaml            # Horizontal Pod Autoscaler
    |   +-- configmap.yaml      # Configuration
    |   +-- secret.yaml         # Secret references
    |   +-- serviceaccount.yaml # RBAC
    |   +-- pdb.yaml            # Pod Disruption Budget
    |   +-- networkpolicy.yaml  # Network Policy
    |   +-- _helpers.tpl        # Template helpers
    +-- tests/
        +-- test-connection.yaml
```

### Helm Environment Management

| Environment | Values File | Replicas | Resources | Features |
|-------------|------------|----------|-----------|----------|
| Development | values-dev.yaml | 1 | 256Mi / 0.25 CPU | Debug logging, no HPA |
| Staging | values-staging.yaml | 2 | 512Mi / 0.5 CPU | Staging domain, light HPA |
| Production | values-prod.yaml | 3-10 | 1Gi / 1 CPU | Full HPA, PDB, network policies |

---

## Autoscaling Configuration

### Horizontal Pod Autoscaler (HPA)

```
+------------------------------------------------------------------+
|                 HPA SCALING BEHAVIOR                             |
+------------------------------------------------------------------+
|                                                                  |
|  Pods  12 |                              xxxxxx                  |
|        10 |                         xxxxx                        |
|         8 |                    xxxxx                             |
|         6 |               xxxxx                                  |
|         4 |          xxxxx                                       |
|         3 | xxxxxxxxx          (min: 3, max: 12)                 |
|         2 |                                                      |
|           +--------------------------------------------------    |
|             6am    9am    12pm   3pm    6pm    9pm               |
|                                                                  |
|  Scale-Up:  CPU > 70% avg  --> add pods (max 4 at once)          |
|  Scale-Down: CPU < 30% avg --> remove pods (max 1 per 5 min)     |
|  Stabilization: 300s scale-down window                           |
+------------------------------------------------------------------+
```

### Scaling Metrics

| Metric Type | Metric | Target | Scale Behavior |
|-------------|--------|--------|---------------|
| Resource | CPU Utilization | 70% average | Standard HPA |
| Resource | Memory Utilization | 80% average | Standard HPA |
| Custom | HTTP Requests/sec | 1000 per pod | Prometheus adapter |
| Custom | Queue Depth (SQS) | 50 messages per pod | KEDA scaler |
| External | CloudWatch metric | Custom threshold | KEDA AWS scaler |

### Cluster Autoscaler

```
+--------------------------------------------------+
|  CLUSTER AUTOSCALER                              |
+--------------------------------------------------+
|                                                  |
|  Trigger: Pods in Pending state                  |
|  Action: Add nodes to node group                 |
|                                                  |
|  Scale-Up:                                       |
|    Pending pods detected --> evaluate node groups |
|    Select cheapest node group that fits           |
|    Provision new node (2-5 min on cloud)          |
|                                                  |
|  Scale-Down:                                     |
|    Node utilization < 50% for 10 min             |
|    All pods can be rescheduled elsewhere          |
|    Node is drained and terminated                |
|                                                  |
|  Limits: min 3, max 30 nodes per group           |
+--------------------------------------------------+
```

---

## Kubernetes Networking

### Service Types

| Type | Scope | Use Case |
|------|-------|----------|
| ClusterIP | Internal only | Service-to-service communication |
| NodePort | Node IP + port | Dev/test external access |
| LoadBalancer | Cloud LB provisioned | Production external services |
| ExternalName | DNS CNAME | External service reference |
| Headless (ClusterIP: None) | Direct pod IPs | StatefulSet peer discovery |

### Ingress Architecture

```
                    Internet
                       |
              +--------v--------+
              |  Cloud Load     |
              |  Balancer       |
              +---------+-------+
                        |
              +---------v-------+
              |  Ingress        |
              |  Controller     |
              |  (Nginx/Traefik)|
              +---------+-------+
                        |
         +--------------+--------------+
         |              |              |
   +-----v-----+  +----v------+  +----v------+
   | /api/*     |  | /app/*    |  | /admin/*  |
   | API Service|  | Web App   |  | Admin     |
   | (ClusterIP)|  | (ClstrIP) |  | (ClstrIP) |
   +------------+  +-----------+  +-----------+
```

---

## Network Policies

### Zero-Trust Network Segmentation

```
+------------------------------------------------------------------+
|  NAMESPACE: production                                           |
+------------------------------------------------------------------+
|                                                                  |
|  +-------------+    ALLOW    +-------------+                     |
|  | frontend    | ----------> | backend-api |                     |
|  | pods        |             | pods        |                     |
|  +-------------+    DENY     +------+------+                     |
|        |         X---------> | database    |                     |
|        |                     | pods        |                     |
|        |                     +-------------+                     |
|  +-------------+    ALLOW    +-------------+                     |
|  | backend-api | ----------> | database    |                     |
|  | pods        |             | pods        |                     |
|  +------+------+    ALLOW    +------+------+                     |
|         | -----------------> | redis       |                     |
|         |                    | pods        |                     |
|         |                    +-------------+                     |
|                                                                  |
|  Default: DENY ALL ingress and egress                            |
|  Explicitly allow only required paths                            |
+------------------------------------------------------------------+
```

---

## Monitoring & Observability

| Component | Tool | Purpose |
|-----------|------|---------|
| Metrics | Prometheus + kube-state-metrics | Pod/node/container metrics |
| Dashboards | Grafana | Visual dashboards, alerting |
| Logging | Loki + Promtail | Centralized pod logs |
| Tracing | Jaeger / Tempo | Distributed request tracing |
| Service Mesh | Istio / Linkerd | Traffic management, mTLS, observability |
| Cost | Kubecost / OpenCost | Per-namespace, per-workload cost tracking |
| Policy | OPA Gatekeeper / Kyverno | Admission control, policy enforcement |

---

## Managed Kubernetes Comparison

| Feature | EKS (AWS) | AKS (Azure) | GKE (Google) |
|---------|-----------|-------------|--------------|
| Control plane cost | $0.10/hr (~$73/mo) | Free | Free (Standard) / $0.10/hr (Autopilot) |
| Default CNI | VPC CNI (AWS native) | Azure CNI / Kubenet | GKE CNI (Dataplane V2) |
| Node autoscaling | Karpenter / Cluster AS | VMSS-based AS | Node auto-provisioning |
| Ingress | AWS ALB Controller | App Gateway Ingress | GKE Ingress (GCLB) |
| Service mesh | App Mesh / Istio | Istio add-on | Anthos Service Mesh |
| GitOps | ArgoCD / Flux | ArgoCD / Flux / GitOps | Config Sync |
| Best for | AWS-heavy orgs | Enterprise / Azure shops | K8s-native, best managed K8s |

---

## Industry Applications

- **Fintech**: Multi-cluster K8s with network policies isolating PCI-scoped workloads, Vault for dynamic secrets
- **SaaS**: Namespace-per-tenant isolation with ResourceQuotas, shared Ingress with host-based routing
- **E-Commerce**: KEDA-based autoscaling for flash sale traffic, Redis cluster with StatefulSets
- **Healthcare**: Encrypted persistent volumes for patient data, audit logging with Falco runtime security
- **AI/ML**: GPU node pools with NVIDIA device plugin, Kubeflow pipelines for ML model training
- **Media**: High-throughput Ingress with rate limiting, CDN origin pods with horizontal scaling

---

## Hire Me

I design and operate Kubernetes clusters that handle real production traffic. From initial architecture to Helm charts, autoscaling, monitoring, and security hardening, I deliver K8s platforms that run reliably at scale.

| Channel | Link |
|---------|------|
| Upwork | [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| LinkedIn | [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| GitHub | [https://github.com/tannu64](https://github.com/tannu64) |

---

### Keywords

`Kubernetes` `K8s` `Helm Charts` `EKS` `AKS` `GKE` `Horizontal Pod Autoscaler` `Cluster Autoscaler` `Ingress Controller` `Network Policy` `Service Mesh` `Istio` `ArgoCD` `KEDA` `Karpenter` `GitOps` `Container Orchestration`
