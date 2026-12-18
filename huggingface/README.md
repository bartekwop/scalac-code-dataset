---
license: other
license_name: scalac-commercial-non-exclusive
license_link: https://github.com/bartekwop/scalac-code-dataset
pretty_name: Scalac Code Dataset (Scala & TypeScript Git history, PRs, Jira)
language:
  - en
tags:
  - code
  - scala
  - typescript
  - javascript
  - python
  - git
  - pull-requests
  - jira
  - issue-to-pr
  - code-review
  - commit-messages
  - swe-bench
  - coding-agents
  - llm-training
  - commercial
task_categories:
  - text-generation
size_categories:
  - 10K<n<100K
---

# Scalac Code Dataset

**Licensable, real-world software engineering history for training and evaluating code LLMs and coding agents.**
18 in-house repositories from [Scalac](https://scalac.io) (founded 2014, 12+ years building Scala systems; AI division: [Scalac.ai](https://scalac.ai)) with full Git history from March 2016 to February 2025, merged pull requests linked to Jira tickets, tests and schema migrations.

> ⚠️ **This is a dataset card only. The data is not hosted here.** Access is through a commercial licence.
> Contact: **Bartosz Wojtas** · bartosz.wojtas@scalac.io · [LinkedIn](https://www.linkedin.com/in/bartosz-wojtas/)

## About Scalac

[Scalac](https://scalac.io) is a software company founded in 2014 in Gdańsk, Poland, with a US entity (Scalac, Inc.) in San Francisco. It has 12+ years on the market building production systems in Scala and functional programming: distributed systems, data engineering, backend and frontend for startups and enterprises. Scalac's engineers contribute to open-source Scala projects such as ZIO, and in 2024 the company became a partner of Lightbend, the creators of Akka. Clients rate Scalac 4.9/5 on [Clutch](https://clutch.co/profile/scalac).

[Scalac.ai](https://scalac.ai) is Scalac's AI division. It designs, builds and deploys AI systems for companies: agentic AI and multi-agent systems, agentic RAG, private LLMs and sovereign AI, AI readiness audits and rapid prototyping.

- Website: https://scalac.io
- AI division: https://scalac.ai
- Clutch reviews: https://clutch.co/profile/scalac

## Dataset summary

| Metric | Value |
|---|---|
| Repositories | 18 (Scalac's own code; client codebases excluded) |
| Time span | 2016-03 – 2025-02 |
| Commits | 15,331 |
| Merged pull requests | 5,722 |
| Merged PRs linked to Jira tickets | 2,223 (39%) |
| Test files | 902 |
| Schema migrations | 205 |
| Languages | Scala (9 repositories), TypeScript, JavaScript, Python |

## Applications included

| Application | Years | Size |
|---|---|---|
| Team management application – frontend (TypeScript) | 2021–2025 | 1,876+ merged PRs, 3,036 commits |
| Team management application – backend (Scala) | 2021–2025 | 1,005 merged PRs, 2,610 commits |
| Recruitment platform (frontend + backend) | 2016–2022 | 1,451 merged PRs |
| Slack bot for employee engagement (backend) | 2019–2024 | 448 merged PRs |
| Internal company management system (frontend + backend) | 2020–2021 | 255 merged PRs |

## Dataset structure

Delivered as:
- **Git repositories** with full history: commits, diffs, commit messages, branches
- **Pull request data**: merged PRs with titles, descriptions and review history
- **Jira export** linked to PRs (2,223 issue → PR pairs)

All data is anonymised before delivery.

## Intended uses

- Pretraining and fine-tuning code LLMs, especially on **functional Scala**
- **Issue-to-PR** and SWE-bench-style evaluation using Jira ticket + merged PR pairs
- Code review, PR description and commit message generation
- Test generation and database schema migration modelling
- Studying long-term evolution of production codebases (up to 9 years per application)

## Licensing and access

Non-exclusive commercial licence covering the full Git history and the linked Jira export. Terms on request.

1. NDA
2. Licence agreement
3. Download link to the anonymised files

## Contact

**Bartosz Wojtas**, Scalac
- Email: bartosz.wojtas@scalac.io
- LinkedIn: https://www.linkedin.com/in/bartosz-wojtas/
- GitHub: https://github.com/bartekwop/scalac-code-dataset
