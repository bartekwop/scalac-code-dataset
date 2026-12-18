# Scalac Code Dataset — 9 years of real-world Scala & TypeScript engineering history for AI training

**Licensable dataset of production software engineering history** from [Scalac](https://scalac.io) (founded 2014, 12+ years building Scala systems) and its AI division [Scalac.ai](https://scalac.ai): 18 in-house repositories with full Git history (2016–2025), merged pull requests, linked Jira tickets, tests and schema migrations. Built for training and evaluating **code LLMs, coding agents, SWE-bench-style benchmarks, code review models and issue-to-PR models**.

> This repository contains **no source code**. It describes the dataset and how to license it.
> Contact: **Bartosz Wojtas** · bartosz.wojtas@scalac.io · [LinkedIn](https://www.linkedin.com/in/bartosz-wojtas/)

---

## About Scalac

[Scalac](https://scalac.io) is a software company founded in 2014 in Gdańsk, Poland, with a US entity (Scalac, Inc.) in San Francisco. It has 12+ years on the market building production systems in Scala and functional programming: distributed systems, data engineering, backend and frontend for startups and enterprises. Scalac's engineers contribute to open-source Scala projects such as ZIO, and in 2024 the company became a partner of Lightbend, the creators of Akka. Clients rate Scalac 4.9/5 on [Clutch](https://clutch.co/profile/scalac).

[Scalac.ai](https://scalac.ai) is Scalac's AI division. It designs, builds and deploys AI systems for companies: agentic AI and multi-agent systems, agentic RAG, private LLMs and sovereign AI, AI readiness audits and rapid prototyping.

- Website: https://scalac.io
- AI division: https://scalac.ai
- Clutch reviews: https://clutch.co/profile/scalac

## At a glance

| Metric | Value |
|---|---|
| Repositories | 18 (Scalac's own code; client codebases excluded) |
| Time span | March 2016 – February 2025 |
| Commits | 15,331 |
| Merged pull requests | 5,722 |
| Merged PRs linked to Jira tickets | 2,223 (39%) |
| Test files | 902 |
| Schema migrations | 205 |
| Languages | Scala (9 repositories), TypeScript, JavaScript, Python |
| Format | Git history (commits, commit messages, PRs) + Jira export |
| Anonymisation | Done before delivery |

## Applications included

Four complete, long-lived production applications:

| Application | Years | Size |
|---|---|---|
| Team management application – frontend (TypeScript) | 2021–2025 | 1,876+ merged PRs, 3,036 commits |
| Team management application – backend (Scala) | 2021–2025 | 1,005 merged PRs (1,246 total), 2,610 commits |
| Recruitment platform (frontend + backend) | 2016–2022 | 1,451 merged PRs across two repositories |
| Slack bot for employee engagement (backend) | 2019–2024 | 448 merged PRs |
| Internal company management system (frontend + backend) | 2020–2021 | 255 merged PRs across two repositories |

## What you can train or evaluate with it

- **Issue → pull request** pairs: 2,223 merged PRs with the Jira ticket that motivated them
- **Code review and PR description** generation from real merged PRs
- **Commit message generation** from 15k+ real diffs
- **Functional Scala** (rarer than Python/JS in public data), plus TypeScript frontends paired with Scala backends
- **Test generation** (902 test files) and **database schema evolution** (205 migrations)
- **Long-horizon codebase evolution**: up to 9 years of history per application

## Licence

Non-exclusive commercial licence covering the full Git history (commits, commit messages, PRs) and the linked Jira export. Terms on request.

## How to get it

1. We sign an NDA.
2. After your go-ahead, we sign the licence agreement.
3. You receive a download link to the anonymised files.

## Contact

**Bartosz Wojtas**, Scalac
- Email: bartosz.wojtas@scalac.io
- LinkedIn: https://www.linkedin.com/in/bartosz-wojtas/

Also on Hugging Face: https://huggingface.co/datasets/bartekwop/scalac-code-dataset


---

**Keywords:** code dataset for LLM training, Scala training data, TypeScript training data, licensable source code dataset, Git history dataset, pull request dataset, Jira-linked PR dataset, issue-to-PR dataset, SWE-bench style data, coding agent training data, commercial code corpus, real-world software engineering data.
