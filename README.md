<h1 align="center">Hi, I'm Shubi 👋</h1>
<h3 align="center">DevOps Engineer · AWS · Kubernetes · Terraform · CI/CD</h3>

<p align="center">
  <a href="https://linkedin.com/in/shubi042"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:shubi0411@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

---

## 🛠️ What I Do

I design and build cloud infrastructure and CI/CD pipelines that help teams ship faster and more reliably. My focus is on automation, repeatability, and keeping infrastructure close to code.

- **Infrastructure as Code** — Terraform modules for multi-environment AWS deployments (VPC, EC2, RDS, S3)
- **Container Orchestration** — Kubernetes on EKS with Helm, HPA, rolling deployments, and TLS ingress
- **CI/CD Pipelines** — Jenkins declarative pipelines and GitHub Actions for build → test → Docker → deploy
- **Cloud** — AWS (EC2, EKS, RDS, ECR, IAM, CloudWatch, S3, Route53)

---

## 🚀 Featured Projects

### [terraform-aws-infrastructure](https://github.com/shubi042/terraform-aws-infrastructure)
Multi-environment AWS infrastructure with reusable Terraform modules. Provisions VPC (multi-AZ, public/private subnets, NAT gateways), Auto Scaling EC2 behind an ALB, and RDS MySQL with encrypted storage. Remote state in S3 + DynamoDB locking. GitHub Actions pipeline runs `fmt` → `validate` → `plan` on PRs and `apply` on merge.

`Terraform` `AWS` `VPC` `EC2` `RDS` `GitHub Actions`

---

### [kubernetes-microservices](https://github.com/shubi042/kubernetes-microservices)
Production-grade Kubernetes configuration for EKS. Includes raw manifests (Deployment, Service, Ingress, HPA, ConfigMap, ResourceQuota) and a full Helm chart with per-environment values files. Features rolling updates with zero downtime, HPA scaling on CPU + memory (2–10 replicas), liveness/readiness probes, and NGINX ingress with TLS via cert-manager.

`Kubernetes` `Helm` `EKS` `Docker` `HPA` `GitHub Actions`

---

### [jenkins-cicd-pipeline](https://github.com/shubi042/jenkins-cicd-pipeline)
End-to-end Jenkins declarative pipeline: Checkout → Install → Test → SonarQube → Docker Build → ECR Push → Deploy Dev → Smoke Test → Deploy Prod (manual approval gate). Includes a working Node.js Express app with Jest tests, Dockerfile, K8s manifests, and a retry-based smoke test script.

`Jenkins` `CI/CD` `Docker` `ECR` `Kubernetes` `Node.js`

---

## 🧰 Tech Stack

| Category | Tools |
|----------|-------|
| **Cloud** | AWS (EC2, EKS, RDS, S3, ECR, IAM, CloudWatch, Route53) |
| **IaC** | Terraform, CloudFormation |
| **Containers** | Docker, Kubernetes, Helm |
| **CI/CD** | Jenkins, GitHub Actions |
| **Scripting** | Bash, Python |
| **OS** | Linux (Ubuntu, Amazon Linux) |
| **Monitoring** | CloudWatch, Prometheus, Grafana |

---

## 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=shubi042&show_icons=true&theme=dark&hide_border=true" width="48%"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shubi042&layout=compact&theme=dark&hide_border=true" width="40%"/>
</p>