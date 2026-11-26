# 🛡️ Zero-Trust DevSecOps & Software Supply Chain GitOps Pipeline

## 📌 Project Overview

An end-to-end **Zero-Trust DevSecOps & Software Supply Chain Security Pipeline** designed to enforce shift-left security, cryptographic artifact provenance, and policy-as-code admission control on **Amazon EKS**.

Every code commit passes through automated **SonarQube** static code analysis (SAST), **Trivy** container vulnerability gates, dynamic secret injection via **HashiCorp Vault**, and cryptographic image signing with **Sigstore Cosign** before promotion to **AWS ECR**. At the cluster edge, **ArgoCD** synchronizes GitOps manifests while **Kyverno** admission policies block any unsigned or unverified container images from running in production.

---

## 🏗️ System Architecture
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/430fda88-1057-4efb-9cfa-3caa1289c59d" />


---

## 🛠️ Tech Stack & Security Controls

| Security Domain | Tools & Technologies Used |
| :--- | :--- |
| **CI Orchestration** | Jenkins Declarative Pipelines, GitHub Actions (OIDC Passwordless Auth) |
| **SAST & Code Quality** | SonarQube (Quality Gates, Code Smells, Security Hotspots) |
| **Container & IaC Scanning** | Trivy (OS & Dependency CVE Gatekeeper — `CRITICAL`/`HIGH` block) |
| **Secrets Management** | HashiCorp Vault (Dynamic Short-Lived Credentials, Zero Hardcoded Secrets) |
| **Supply Chain Signing** | Sigstore Cosign (Cryptographic Container Image Signing & Attestation) |
| **GitOps & Admission Policy** | ArgoCD (Automated Sync & Self-Heal), Kyverno (ClusterPolicy Signature Verification) |
| **Container Registry & Runtime** | AWS ECR, Amazon EKS (Kubernetes) |

---

## ⚡ Key DevSecOps Engineering Highlights

* **Shift-Left Quality & Vulnerability Gates:** Configured automated **SonarQube** quality gates and **Trivy** image scans to fail builds immediately upon detecting unpatched `HIGH` or `CRITICAL` CVEs, preventing vulnerable artifacts from reaching AWS ECR.
* **Zero Hardcoded Secrets (HashiCorp Vault):** Eliminated static `.env` files and repository secrets by integrating **HashiCorp Vault** to dynamically inject database and registry credentials at pipeline runtime.
* **Cryptographic Supply Chain Integrity (Cosign + Kyverno):** Signed every verified container image in AWS ECR using **Cosign** and enforced **Kyverno `ClusterPolicy`** rules on EKS to reject unsigned or tampered images at admission time.
* **Immutable GitOps Promotion (ArgoCD):** Decoupled CI from CD by updating immutable SHA image tags in Kubernetes manifests, letting **ArgoCD** reconcile cluster state automatically with zero manual `kubectl` access.

---

## 🔥 Security Gate & Pipeline Troubleshooting War Room

| # | Incident / Security Block | Root Cause | Diagnostic Signal | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Trivy CVE Security Gate Failure** | Outdated base image libraries introduced `CRITICAL` vulnerabilities into the build artifact. | `Total: X (HIGH: Y, CRITICAL: Z)` / `exit code 1` | Upgraded to hardened minimal Alpine base images, ran OS package upgrades, and patched vulnerable app dependencies. |
| **2** | **Kyverno Unsigned Image Rejection** | Pod deployment attempted to pull an image tag lacking a valid Cosign cryptographic signature. | `admission webhook "validate.kyverno.svc" denied the request: signature verification failed` | Enforced mandatory `cosign sign` step post-Trivy scan in CI and updated Kyverno `ClusterPolicy` public key verification. |
| **3** | **Vault Token / Secret Fetch Timeout** | CI runner lacked AppRole/OIDC policy binding to read the target Vault KV secret path. | `Error reading secret/data/prod: permission denied (403)` | Scoped least-privilege Vault HCL read policy and bound it to the CI runner's authentication role. |
| **4** | **GitOps Bot Push & Loop Conflict** | CI manifest tag update lacked `contents: write` or re-triggered pipelines infinitely. | `Permission denied to github-actions[bot] (403)` | Added `contents: write` scope, `[skip ci]` commit trailer, and `paths-ignore` filters on Kubernetes manifests. |

---

## 📂 Repository Structure

```text
├── .github/workflows/       # GitHub Actions DevSecOps CI workflows
├── Jenkinsfile              # Multi-stage Jenkins pipeline (SAST -> Build -> Scan -> Sign)
├── policies/
│   └── kyverno-verify.yaml  # Kyverno ClusterPolicy enforcing Cosign image signatures
├── k8s/
│   ├── deployment.yaml      # Hardened Kubernetes Deployment (non-root, readOnlyRootFilesystem)
│   └── argocd-app.yaml      # ArgoCD Application manifest with automated self-heal
└── Dockerfile               # Multi-stage hardened container build
