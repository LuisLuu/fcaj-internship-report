---
title: "Week 8 Worklog"
date: 2026-12-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Replace demo-only login with real Google and GitHub OAuth 2.0 and polish first-time onboarding, plain-English HITL approvals, and routing preferences.
* Run two rounds of team end-to-end User Acceptance Testing (UAT), fix discovered bugs, and complete a pre-cutover security audit.
* Execute the initial AWS production cutover (EC2 t3.micro, private Single-AZ RDS pgvector, private S3, Caddy HTTPS, and OAuth callbacks).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 (Mon) | - **WCM-82:** Implemented Google and GitHub OAuth 2.0 Authorization Code flows with CSRF state/PKCE and a clean login gate <br> - **WCM-83 & WCM-84:** Built first-60-seconds onboarding, plain-English library and composer copy, and rewritten HITL approval prompts <br> - **WCM-85 & WCM-86:** Added the Premium tokens saved today headline, Developer Mode toggle, and real Balanced, Cost-Saver, and Quality-First routing preferences | 2026-12-21 | 2026-12-21 | OAuth 2.0 RFC / Linear (**WCM-82** – **WCM-86**) |
| 3 (Tue) | - **WCM-87:** Conducted Round 1 team end-to-end UAT walkthrough and friction audit <br> - **WCM-88, WCM-89 & WCM-90:** Fixed the HITL Downgrade/409 state bug, 503 failover, document-aware routing, Office/Progression reload sync, mobile layout, and Docker web container startup (@tailwindcss/vite) <br> - **WCM-91 & WCM-92:** Completed pre-cutover security audit (gitleaks, 26/26 server suites green, tag v0.9-pre-aws-handoff) and built the static production container stack with Caddy | 2026-12-22 | 2026-12-22 | Linear (**WCM-87** – **WCM-92**) / gitleaks |
| 4–5 (Wed–Thu) | - **WCM-99, WCM-100, WCM-101 & WCM-102:** Ran Round 2 team test drive, fixed file upload 500 and transient DB outage resilience, enforced user KeyRing BYOK precedence across chat, routing, and RAG embeddings, and polished real RAG citations <br> - **WCM-94, WCM-95 & WCM-96:** Set up a $5 AWS Budget alert, private S3 bucket, EC2 IAM instance profile, security groups, private Single-AZ RDS PostgreSQL (pgvector), EC2 t3.micro with 2 GB swap, and Caddy HTTPS deploy <br> - **WCM-97 & WCM-98:** Wired production Google/GitHub OAuth HTTPS callbacks, completed live desktop and mobile HTTPS smoke tests, recorded a 5-minute backup demo video, and verified the teardown runbook | 2026-12-23 | 2026-12-24 | AWS EC2, RDS, S3 & Caddy Docs |
| 6–7 (Fri–Sat) | - Reviewed first-cutover operational lessons: <br>&emsp; + Manual EC2 setup drift and open SSH exposure <br>&emsp; + Slow on-host Docker builds on t3.micro <br> - Scoped the Week 9 shift to pre-built GHCR images, Terraform IaC, SSM Parameter Store, and CloudWatch Logs | 2026-12-25 | 2026-12-26 | AWS Systems Manager & Terraform Docs |

### Week 8 Achievements:

* Shipped real Google and GitHub OAuth 2.0, plain-English HITL UX, and hybrid BYOK precedence validated across two full rounds of team UAT (**WCM-82** through **WCM-90**, **WCM-99** through **WCM-102**).
* Passed the pre-cutover security audit (gitleaks clean, 26/26 server suites green, tag v0.9-pre-aws-handoff) and hardened the static Caddy container stack (**WCM-91**, **WCM-92**).
* Completed Project V's first live HTTPS deployment on AWS in ap-southeast-1 with billing guardrails, OAuth callbacks, live desktop and mobile smoke testing, and clean teardown (**WCM-94** through **WCM-98**).
