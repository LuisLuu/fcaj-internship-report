---
title: "Week 2 Worklog"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Finalize the Git repository structure, branch protection rules, and CI/CD direction for the team.
* Scope initial AWS storage, encryption, and IAM requirements for Project V.
* Prepare technical specifications for the core AI routing and LangGraph orchestration sprint.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2–3 (Mon–Tue) | - **WCM-13:** Evaluated monorepo vs. multi-repo layouts and finalized the repository strategy <br> - Defined main branch protection rules with mandatory peer-reviewed pull requests <br> - Outlined the GitHub-to-AWS deployment workflow | 2026-11-09 | 2026-11-10 | GitHub Docs / Linear (**WCM-13**) |
| 3–4 (Tue–Wed) | - **WCM-16 (Scoping / Backlog):** Researched IaC options (CloudFormation vs. Terraform) <br> - Scoped early AWS security controls: <br>&emsp; + S3 bucket isolation and KMS encryption <br>&emsp; + Least-privilege EC2 IAM policies <br> - Held implementation in Backlog until the full Terraform stack in **WCM-108** | 2026-11-10 | 2026-11-11 | AWS IAM, S3, and Terraform documentation |
| 5–6 (Thu–Fri) | - Reviewed core AWS services (EC2, RDS PostgreSQL, S3, IAM) <br> - Aligned Linear backlog tasks with teammates ahead of Phase 2 AI backend work: <br>&emsp; + ModelAdapter abstraction <br>&emsp; + Intent routing and LangGraph checkpoints | 2026-11-12 | 2026-11-13 | AWS Core Services Docs / LangGraph Docs |

### Week 2 Achievements:

* Established a conflict-free Git workflow and branch protection standard so teammates could ship frontend, backend, and infrastructure code safely (**WCM-13**).
* Documented early AWS storage and IAM permission boundaries (**WCM-16**), deciding to consolidate infrastructure provisioning under Terraform instead of ad-hoc console clicks.
* Prepared the team backlog and technical direction for Week 3's core AI orchestration engine.
