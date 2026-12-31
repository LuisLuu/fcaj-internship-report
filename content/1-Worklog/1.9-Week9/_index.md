---
title: "Week 9 Worklog"
date: 2026-12-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Harden backend reliability (resilient embeddings, strict RDS TLS verification, pino JSON logging, decoupled migrations) and automate GHCR image releases.
* Codify the entire AWS stack in Terraform with zero-SSH SSM secrets and boot, GitHub Actions OIDC CD, CloudWatch Logs, and optional public-launch toggles.
* Complete a live end-to-end AWS rehearsal and finalize the bilingual FCAJ Proposal, Workshop, and personal Worklog.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 (Mon) | - Planned the final production-hardening sprint to replace manual console provisioning with Terraform IaC, pre-built GHCR releases, and zero-SSH SSM operations | 2026-12-28 | 2026-12-28 | Linear Sprint Backlog |
| 3–4 (Tue–Wed) | - **WCM-103, WCM-104 & WCM-105:** Added chunk batching and HTTP 429 exponential backoff to embeddings, bundled the AWS RDS global CA cert for strict TLS verification, switched server logs to structured pino JSON, and decoupled DB migrations <br> - **WCM-106, WCM-107 & WCM-108:** Built the GitHub Actions release pipeline to GHCR (running the 53-test suite), created the standalone download-and-run bundle (docker-compose.release.yml), and codified the 5-service ap-southeast-1 stack in Terraform (infra/) | 2026-12-29 | 2026-12-30 | Linear (**WCM-103** – **WCM-108**) / AWS RDS TLS Docs |
| 4 (Wed) | - **WCM-109, WCM-110 & WCM-111:** Added BYOK cold-start onboarding guard, fixed local http://localhost cookie, CORS, and Caddy compatibility, and published public GHCR images with an empty-folder smoke test <br> - **WCM-112, WCM-113 & WCM-114:** Wired zero-touch EC2 secrets and boot via SSM Parameter Store (/project-v/prod/*), CloudWatch Logs (/project-v/prod, 7-day retention), and GitHub Actions OIDC plus SSM Run Command CD <br> - **WCM-115 & WCM-120:** Executed the live end-to-end AWS full-package rehearsal (sslip.io HTTPS without SSH, CloudWatch verification, clean terraform destroy) and added opt-in public-launch toggles (Elastic IP, custom domain, RDS backups and deletion protection) | 2026-12-30 | 2026-12-30 | Terraform AWS Provider, SSM & CloudWatch Docs |
| 4–5 (Wed–Thu) | - Finalized and verified the shared bilingual FCAJ Internship Report deliverables: <br>&emsp; + 8-section Proposal and AWS Pricing Calculator budget <br>&emsp; + Draw.io AWS Solution Architecture diagram <br>&emsp; + 13-page EN/VI Hands-on Workshop <br> - Packaged the shared deliverable bundle for teammates | 2026-12-30 | 2026-12-31 | Hugo Learn Theme / AWS Pricing Calculator |

### Week 9 Achievements:

* Hardened backend embeddings, RDS TLS verification, structured pino JSON logging, and decoupled migrations alongside a 53-test GHCR release pipeline (**WCM-103** through **WCM-111**).
* Delivered a reproducible, zero-SSH Terraform deployment on AWS backed by SSM Parameter Store, CloudWatch Logs, GitHub Actions OIDC CD, and opt-in public-launch toggles, verified live end-to-end and torn down cleanly to $0.00/month (**WCM-112** through **WCM-115**, **WCM-120**).
* Completed and packaged the bilingual Project V Proposal and 13-page Hands-on Workshop for the FCAJ team report.
