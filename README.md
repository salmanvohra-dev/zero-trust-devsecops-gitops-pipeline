# 🛡️ Enterprise DevSecOps & Automated AWS ASG Deployment Platform

## 📌 Project Overview

An end-to-end **Enterprise DevSecOps & Infrastructure-as-Code Delivery Platform** built on **AWS (`us-east-1`)** that unifies automated cloud provisioning (**Terraform**) with a cryptographically signed container delivery pipeline (**GitHub Actions, Amazon ECR, Trivy, Sigstore Cosign, and AWS EC2 Auto Scaling Groups**).

The platform operates through two decoupled automation workflows:
1. **Enterprise Terraform CI/CD:** Validates, plans, and provisions the underlying AWS networking, Application Load Balancer, and `production-asg` Auto Scaling infrastructure.
2. **Enterprise DevSecOps Pipeline:** Runs Node.js dependency/quality checks, builds multi-stage Docker images (`imgstorage`) from the monorepo root context, pushes immutable tags to **Amazon ECR**, scans images for `HIGH`/`CRITICAL` CVEs using **Trivy**, signs image digests via **Sigstore Cosign (Keyless OIDC)**, and triggers an **AWS ASG Instance Refresh** for zero-downtime rolling deployments.

---

## 🏗️ System Architecture

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/59e39c65-6703-4c5c-a2b5-7f5407d53c38" />

---

## 🛠️ Tech Stack & Pipeline Architecture

| Layer | Technologies & AWS Services Used |
| :--- | :--- |
| **Infrastructure as Code** | Terraform `v1.7.5` (`init`, `validate`, `plan`, `apply` via GitHub Actions) |
| **CI/CD Orchestration** | GitHub Actions (`Enterprise Terraform CI/CD` & `Enterprise DevSecOps Pipeline`) |
| **Containerization & Registry** | Docker Buildx (GHA Layer Caching, Monorepo Root Context `.`), Amazon ECR (`imgstorage`) |
| **Supply Chain Security** | Trivy Vulnerability Scanner (`HIGH,CRITICAL`), Sigstore Cosign (Keyless OIDC Digest Signing) |
| **Compute & Rolling Delivery** | AWS EC2 Auto Scaling Group (`production-asg`), AWS ASG Instance Refresh (`MinHealthyPercentage: 50`) |

---

## ⚙️ Dual-Workflow Pipeline Breakdown

### 1. Infrastructure Pipeline (`Enterprise Terraform CI/CD`)
* **Pull Request Validation:** Automatically runs `terraform init`, `terraform validate`, and `terraform plan` on PRs targeting `main`/`master` to catch configuration errors before merge.
* **Automated Provisioning:** Executes `terraform apply -auto-approve` on pushes to `main`/`master` to provision and reconcile AWS infrastructure in `us-east-1`.

### 2. Application & DevSecOps Pipeline (`Enterprise DevSecOps Pipeline`)
* **Stage 1 — Code Quality & Setup:** Sets up Node.js 18 with `npm` dependency caching (`backend/package-lock.json`), runs `npm ci`, and validates code quality checks.
* **Stage 2 — Secure Containerization (AWS ECR):** Uses Docker Buildx with GitHub Actions layer caching (`type=gha`) and root build context (`.`) to build `./backend/Dockerfile`, tagging images with both short commit SHA and `latest` before pushing to Amazon ECR.
* **Stage 3 — Container Vulnerability Scanning (Trivy):** Pulls the newly built ECR image tag and scans OS and application dependencies for `HIGH` and `CRITICAL` CVEs.
* **Stage 3.5 — Supply Chain Integrity (Sigstore Cosign):** Leverages GitHub OIDC (`id-token: write`) to cryptographically sign the immutable image digest (`@sha256:...`) via Sigstore without managing long-lived signing keys.
* **Stage 4 — Zero-Downtime Rolling Deployment (AWS ASG):** Dynamically queries AWS Auto Scaling Groups matching `production-asg*` and triggers `aws autoscaling start-instance-refresh` with `MinHealthyPercentage: 50` and `InstanceWarmup: 60` seconds.

---

## 🔥 CI/CD & DevSecOps Engineering Troubleshooting Highlights

| # | Incident / Pipeline Challenge | Root Cause | Diagnostic Signal | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Docker Monorepo Build Context Failure** | Build `context` pointed to `./backend` instead of repo root (`.`), hiding sibling `frontend/` directories during multi-stage `COPY`. | `ERROR: failed to calculate checksum of ref ... "/frontend": not found` | Configured `context: .` with `file: ./backend/Dockerfile` in `docker/build-push-action` and aligned `COPY` paths relative to root. |
| **2** | **Base Image vs Package Manager Mismatch** | Switched base image distribution without updating the OS package manager (`apk` vs `apt-get`) inside the Dockerfile. | `/bin/sh: 1: apk: not found` (`exit code: 127`) | Standardized Alpine base images with `apk update && apk upgrade --no-cache` (or Debian with `apt-get`). |
| **3** | **Cosign Keyless OIDC Signing Permission Failure** | Missing `id-token: write` permission in the signing job prevented Sigstore Fulcio from issuing an ephemeral OIDC signing certificate. | `Error: generating signer: getting key from Fulcio: ... permission denied` | Explicitly scoped `permissions: id-token: write` on the `sign-container-image` job and signed via immutable `@digest`. |
| **4** | **AWS ASG Instance Refresh Target Not Found** | Hardcoded Auto Scaling Group names broke across Terraform recreations when suffixes changed. | `Error: No matching ASG found!` (`ASG_NAME=None`) | Implemented dynamic JMESPath filtering (`starts_with(AutoScalingGroupName, 'production-asg')`) in AWS CLI before triggering instance refresh. |

---

## 🚀 Deployment & Verification Flow

1. **Provision Infrastructure:** Push Terraform changes to `main` $\rightarrow$ `Enterprise Terraform CI/CD` provisions VPC, ALB, and `production-asg`.
2. **Build, Scan & Sign App:** Push application code to `main` $\rightarrow$ `Enterprise DevSecOps Pipeline` builds `imgstorage`, scans with Trivy, and signs the ECR digest with Cosign.
3. **Rolling EC2 Update:** Stage 4 triggers an ASG Instance Refresh (`MinHealthyPercentage: 50`), replacing EC2 instances with the latest signed ECR container image without downtime.
