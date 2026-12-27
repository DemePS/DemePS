# Papa Souleye Deme

**I build backends that put AI agents to work.**

[![A tangle of files goes through an agent that asks a person, and comes out as an API and a database](https://demeps.github.io/img/story.png)](https://demeps.github.io/)

Backend and AI engineer in Strasbourg, currently at Bloomind, and founder of [learn-code-build.com](https://learn-code-build.com/). I turn messy business processes into Python services: FastAPI, SQL, sign-in, tests and cloud, with LLM agents built in and a person in control.

[Portfolio](https://demeps.github.io/) · [LinkedIn](https://www.linkedin.com/in/papa-souleye-deme)

## What I'm building

| Project | What it does |
|---|---|
| [**SeedAgent**](https://github.com/DemePS/CodeAgent) | Open-source coding agent and Python SDK: 48 built-in tools, human approvals, memory, MCP. Runs on Claude, Azure AI Foundry and DeepSeek. |
| [**LearnCode**](https://learn-code-build.com/) | AI learning platform on FastAPI and PostgreSQL: concurrent agent runs, GitHub OAuth, 190+ backend tests gating each deploy to AWS. |
| [**ComptaIA**](https://demeps.github.io/comptaia-website/) | Desktop app that records incoming invoices in the accounting journal and creates outgoing ones, with a person approving changes by default. |
| **MediRapport** | Desktop app that writes consultation reports in the doctor's own format, from their notes only. |

## Try SeedAgent

```bash
pip install seedagent
seedagent -d path/to/project "Add input validation to the CLI"
```

It needs an Anthropic, Azure AI Foundry or DeepSeek key. [Setup instructions](https://github.com/DemePS/CodeAgent#configure)

## Stack

| Layer | Tools |
|---|---|
| **Backend** | Python, FastAPI, Django, Pydantic, SQLAlchemy, Alembic, REST, WebSocket, pytest, C++ |
| **AI integration** | Claude SDK, LangGraph, LangChain, Deep Agents SDK, Microsoft Agent Framework, Microsoft 365 Copilot, MCP, FastMCP, RAG, evaluations, prompt, tool and approval design |
| **Data** | PostgreSQL, Azure SQL Server, MySQL, SQLite, Cosmos DB, Microsoft Fabric, Airflow, Spark, ETL pipelines, data warehousing, Talend, Markov models, probabilistic graphical models, streaming data, statistics |
| **Cloud and MLOps** | Azure (AI Foundry, Container Apps), AWS (Lambda, S3, EC2, RDS), Cloudflare Workers, Docker, Terraform, Linux, Git, GitHub Actions, GitLab CI, Jenkins, Azure DevOps, model versioning |
| **Security and observability** | OAuth 2.0, OIDC, MSAL, Entra ID, RBAC, multi-tenant design, OpenTelemetry, LangSmith, Grafana |
| **Frontend and desktop** | React, TypeScript, JavaScript, Vite, HTML, CSS, pywebview, PyInstaller, Windows and macOS installers |
