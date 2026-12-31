---
title: "Event 2"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: Cloud Mastery x FCAJ — CloudOps Workshop (December 12, 2026)

### Attendance Transparency Note

{{% notice note %}}
This event used a two-stage sign-up process. I completed Stage 1 registration and did not attend on-site at Bitexco; per a verbal announcement shared with the cohort by an AWS/FCAJ organizer, students who completed Stage 1 registration were still marked as attended. To make sure I still gained the technical value, I reviewed the official FCAJ event recap and mapped the four CloudOps sessions to Project V's AWS architecture.
{{% /notice %}}

### Event Details

- **Organizer:** FPT University x First Cloud AI Journey (FCAJ)
- **Date:** December 12, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City (on-site venue; reviewed via official recap)
- **MC:** Xuan An

### Speakers & Four Core CloudOps Sessions

1. **From Secure Code to Safe Release — Duy Khanh (NAB):** Covered enterprise CloudOps practices, Shift-Left Security (integrating Snyk vulnerability scanning early in the coding workflow), and zero-downtime release strategies (Rolling, Blue/Green, and Canary deployments paired with Feature Flags).
2. **Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS — Phuc Khang (FCAJ Member):** Addressed manual CloudOps bottlenecks through full-lifecycle automation: Build (Backstage self-service portals and ephemeral environments per Pull Request), Break (controlled Chaos Engineering with AWS FIS), and Heal (closed-loop self-healing moving toward Agentic Ops).
3. **VPC Peering & Transit Gateway: Connecting the Sky — Le Luc (LPC Co., Ltd) & Duy Khiem (Styl Solutions):** Examined strict multi-account banking network separation, comparing direct VPC Peering vs. AWS Transit Gateway alongside Inspection VPCs and Hybrid Cloud links (VPN and Direct Connect) to balance security against cost.
4. **Collapse or Survive: When an Availability Zone (AZ) Goes Down — Do Hoang Hieu (LPC Co., Ltd):** Explained why theoretically Multi-AZ designs still break in practice, covering Gray Failures, RTO/RPO/SLO metrics, Static Stability, and rapid traffic mitigation with AWS ARC Zonal Shift.

The workshop closed with an interactive team trivia game (**Dong Long Diet Boss**) built internally by the FCAJ team for nearly 200 participating students.

### Applying Takeaways to Project V

Reviewing the four CloudOps sessions reinforced several engineering decisions we made while hardening **Project V** in Weeks 8 and 9:

- **Shift-Left Security and Safe Releases:** Aligned closely with our pre-cutover gitleaks secret scans, 53-test GitHub Actions CI gate, immutable GHCR image tags, and zero-SSH SSM Run Command rollouts.
- **Autonomous CloudOps:** Directly validated our move away from manual AWS Console setup toward reproducible Terraform IaC and zero-touch SSM Parameter Store bootstrapping so any environment spins up identically.
- **Networking Separation and AZ Failure Trade-Offs:** Clarified the boundary in Project V's architecture — keeping Single-AZ RDS behind strict security-group chaining to preserve our $0.00 demo-teardown mode, while adding opt-in **production_mode** safeguards (7-day RDS backups, final snapshots, and deletion protection) and marking Multi-AZ failover as a future production upgrade path.
