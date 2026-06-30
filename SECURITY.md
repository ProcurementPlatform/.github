# Security Policy

## Supported Versions

| Repository | Branch | Supported |
|---|---|---|
| procurement-platform-app | `main` | ✅ Actively maintained |
| procurement-platform-infra | `main` | ✅ Actively maintained |
| procurement-platform-gitops | `main` | ✅ Actively maintained |

Older branches (`develop`, feature branches) are not supported for security fixes.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report security vulnerabilities by emailing **kondojuvinaykumar2004@gmail.com** with the subject line `[SECURITY] <brief description>`.

Please include:
- A clear description of the vulnerability
- Steps to reproduce the issue
- Potential impact (data exposure, privilege escalation, etc.)
- Any suggested mitigations or patches

You will receive an acknowledgement within **48 hours**. Confirmed vulnerabilities will be patched and responsibly disclosed.

---

## Security Practices in This Project

### Container Security
- All Docker images are scanned with [Trivy](https://trivy.dev) in every CI run
- Builds **fail automatically** on any `HIGH` or `CRITICAL` CVE
- Known accepted exceptions are listed in `.trivyignore`

### Dependency Security
- [Snyk](https://snyk.io) scans all npm dependencies on every pull request
- Severity threshold: `HIGH` — PRs with high-severity dependency vulnerabilities are blocked

### Static Code Analysis
- [SonarCloud](https://sonarcloud.io) runs on every pull request for code quality and security hotspot detection

### AWS Credential Management (IRSA)
- **No static AWS credentials are stored anywhere** — not in pods, ConfigMaps, Helm values, `.env` files, or GitHub secrets
- All AWS access uses **IRSA** (IAM Roles for Service Accounts): Kubernetes OIDC tokens are exchanged for temporary STS credentials via `AssumeRoleWithWebIdentity`
- GitHub Actions authenticates to AWS via **GitHub OIDC** (keyless) — no `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` secrets in CI

### Runtime Secrets
- All runtime secrets (database connection strings, API keys, JWT secrets) are stored in **AWS Secrets Manager**
- Secrets are pulled at pod startup via IRSA — they never appear in container images, Helm values, or environment variable manifests

### Encryption at Rest
- All DynamoDB tables encrypted with a customer-managed **AWS KMS** key
- S3 document bucket encrypted with the same KMS CMK (SSE-KMS)
- CloudWatch Logs and SNS topic encrypted with KMS

### Network Security
- Services run in **private EKS subnets** — no direct internet ingress to pods
- Outbound internet access from pods routes through NAT Gateways
- **AWS WAF v2** protects the CloudFront distribution with:
  - OWASP Core Rule Set (managed rules)
  - Rate limiting (per-IP request throttling)
  - IP reputation lists
- Inter-namespace network policies restrict pod-to-pod communication

### Infrastructure Security
- Terraform remote state stored in an **S3 bucket with versioning and KMS encryption**
- State lock table in **DynamoDB** prevents concurrent applies
- IAM roles follow least-privilege — each service has a dedicated role scoped to only the resources it needs
