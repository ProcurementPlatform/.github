<div align="center">

# Procurement Platform

[![AWS](https://img.shields.io/badge/AWS-Cloud--Native-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS%201.30-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D?logo=argo&logoColor=white)](https://argoproj.github.io/cd)
[![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)](https://terraform.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-Microservices-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev)

### A production-grade, cloud-native procurement management platform

End-to-end enterprise procurement system — microservices architecture, GitOps deployment model, AI-powered features, and complete AWS infrastructure-as-code. Built as a final capstone project.

</div>

---

## Application Architecture

![Application Flow Architecture](docs/app-architecture.png)

---

## Cloud Infrastructure Architecture

![Cloud Infrastructure Architecture](docs/cloud-architecture.png)

---

## What This Platform Does

**Procurement Platform** (ProcureFlow) is a full-featured enterprise procurement system covering:

| Module | Features |
|---|---|
| **Identity & HR** | JWT authentication, role-based access (Admin / Procurement Manager / Finance), employee management, payroll, attendance, HR letters |
| **Procurement** | Vendor management, purchase requests, purchase orders, contract lifecycle management |
| **Finance** | Invoice management, payment tracking, customer management, financial reporting |
| **Documents** | Document uploads, categories, full audit trail, notifications |
| **AI Copilot** | Contract intelligence, invoice anomaly detection, semantic document search, conversational AI assistant powered by AWS Bedrock (RAG + LLM) |

---

## Repositories

| Repository | What's Inside | Key Technologies |
|---|---|---|
| [**procurement-platform-app**](https://github.com/ProcurementPlatform/procurement-platform-app) | 5 Node.js/TypeScript microservices + React 18 SPA. NPM workspace monorepo with shared packages. GitHub Actions CI: lint → SonarCloud → Snyk → Docker build → Trivy → ECR push → GitOps deploy. | Node.js · TypeScript · React · Express · DynamoDB · Bedrock · Docker |
| [**procurement-platform-infra**](https://github.com/ProcurementPlatform/procurement-platform-infra) | Complete AWS infrastructure in Terraform. VPC, EKS, DynamoDB (15 tables), S3, CloudFront, WAF, Route53, ACM, IAM/IRSA, KMS, CloudWatch, SNS, Lambda, SES, ECR. Dev + Prod via Terraform workspaces. | Terraform · AWS · EKS · DynamoDB · CloudFront · WAF · KMS |
| [**procurement-platform-gitops**](https://github.com/ProcurementPlatform/procurement-platform-gitops) | Helm umbrella chart (6 subcharts) + ArgoCD App-of-Apps manifests. No pipeline touches the cluster directly — ArgoCD syncs this repo. Kgateway for single shared Gateway routing. | Helm · ArgoCD · Kgateway · Kubernetes · Gateway API |

---

## Technology Stack

### Application

![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix%20UI-Components-161618)

### Infrastructure & Platform

![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20DynamoDB%20%7C%20S3%20%7C%20Bedrock%20%7C%20CloudFront-FF9900?logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.30-326CE5?logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white)

### Security & Observability

![SonarCloud](https://img.shields.io/badge/SonarCloud-Code%20Analysis-F3702A?logo=sonarcloud&logoColor=white)
![Snyk](https://img.shields.io/badge/Snyk-Dependency%20Scan-4C4A73?logo=snyk&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-Container%20Scan-1904DA)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)

---

## System Design Highlights

**Microservices Architecture**
Five independent backend services (identity, procurement, finance, document, ai) plus a React SPA frontend — each in its own Docker image, Kubernetes Deployment, and DynamoDB table namespace.

**Pure GitOps**
The CI pipeline (GitHub Actions) never runs `kubectl` or `helm upgrade` against the cluster. It only bumps image tags in the gitops repo. ArgoCD detects the change and syncs automatically.

**IRSA — Zero Static Credentials**
Every service pod uses IAM Roles for Service Accounts. Kubernetes OIDC tokens are exchanged for temporary AWS credentials via `STS:AssumeRoleWithWebIdentity`. No secrets stored in pods, ConfigMaps, or Helm values.

**AI-Powered Features**
The AI service integrates AWS Bedrock (Amazon Nova Pro for LLM inference, Amazon Nova Embedding for vector embeddings) to deliver RAG-based contract analysis, invoice intelligence, and semantic document search.

**Defence-in-Depth Security**
AWS WAF v2 (OWASP Core Rules + rate limiting) → CloudFront → NLB → Kgateway → private EKS subnets → Secrets Manager + KMS at rest. Trivy + Snyk + SonarCloud in every CI run.

**Full Observability Stack**
kube-prometheus-stack (Prometheus + Grafana + Alertmanager) inside EKS. CloudWatch log groups. SNS → Lambda → SES alerting pipeline for production alarms.

---

## Capstone Presentation

📄 [View Project Presentation (PDF)](docs/ProcureFlow-Capstone-Project-Review.pdf)

---

## Author

| Name | Role | Contact |
|---|---|---|
| **Vinay Kumar Kondoju** | Owner & Lead Developer | [@KONDOJUVINAYKUMAR08](https://github.com/KONDOJUVINAYKUMAR08) |

---

<div align="center">

**Final Capstone Project** — Cloud-Native Enterprise Procurement Platform

Node.js · React · TypeScript · AWS EKS · Terraform · ArgoCD · Helm · Kgateway

</div>
