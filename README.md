### Hi, I'm Karthik 👋

**Software Engineer, Backend & Applied AI** · India

I build production backend systems in Python and Django and LLM agents that hold up in production. Right now I'm a Software Engineer at **Affinsys AI** (BankBuddy.ai · TelcoBuddy.ai · InsureBuddy.ai), working on a multi-tenant customer-support platform that serves **1M+ API requests a day**.

- ⚡ Raised API throughput by ~40% through PostgreSQL indexing, selective denormalization and N+1 fixes
- 🔌 Built a tool-calling AI agent and a remote MCP server with OAuth 2.1 claude.ai connectors, so users can work from Claude, Claude Code and Cursor
- 🤝 Cut agent-handoff response times by ~70% by optimizing the async bot-to-agent flow
- 🧪 Raised test coverage from ~50% to ~90%, which cut production incidents by ~30%
- 🎓 B.Tech CSE, VIT Vellore (2024), Rank 4, CGPA 9.43

### 🚀 Projects

**[PGQueue](https://github.com/karthiksbh/pgqueue)**: a durable background-job queue and Django Tasks backend that needs only Postgres, not Redis
- `SKIP LOCKED` claiming, leases kept alive by heartbeats, fencing tokens, `LISTEN/NOTIFY` wake-ups, enqueueing in the same transaction as your data, retries with backoff, and cron schedules.
- **Chaos-tested:** 100k jobs with 237 random `kill -9`s and SIGSTOP freezes gave **0 lost and 0 double-claimed jobs**. Fencing rejected all 45 stale writes from frozen workers.
- **Runs on Kubernetes:** liveness probes, graceful shutdown that fits inside the pod's grace period, and zero-downtime rolling deploys. 50k jobs under 83 pod crashes, force-deletes, scale-downs and rollouts gave **0 lost, 0 run twice**.
- The chaos test found a claim query that defeated the index: **641 ms → 0.9 ms** at 100k queued jobs, now covered by a regression test.
- **Benchmarked against Celery + Redis:** Celery has ~1.5× the raw throughput, but PGQueue re-runs a crashed worker's jobs in **6–31 s vs 2+ min**.
- `Python` `Django` `PostgreSQL` `Docker` `Kubernetes` `pytest` `GitHub Actions`

**[DayPilot](https://github.com/karthiksbh/daypilot)**: an open-source AI assistant on Telegram that works with Google Calendar and Gmail
- An agent framework with 11 typed tools in risk tiers. Calendar edits and emails run only after you approve them.
- Crash-safe: every step is checkpointed in Postgres and tool calls are idempotent. A chaos test with random worker kills over 80 runs gave 0 duplicate or lost actions.
- A 50-case LLM evaluation suite, including prompt-injection attacks, with a 100% pass rate.
- `Django` `Celery` `PostgreSQL` `Redis` `Docker` `Claude API`

**[DocMind (rag-analyzer)](https://github.com/karthiksbh/rag-analyzer)**: a self-hosted RAG assistant for asking questions across your own documents
- Upload PDF, TXT or Markdown files and chat across all of them. Answers come only from your documents and cite their sources. If the answer isn't there, it says so instead of making one up.
- Uploads are processed in the background by Celery (extract, chunk, embed), and repeated questions are answered from a Redis cache.
- Google OAuth and JWT login, with each user's embeddings kept separate in ChromaDB. Covered by 40+ pytest tests.
- `FastAPI` `React` `Celery` `PostgreSQL` `Redis` `ChromaDB` `Gemini` `Docker`

### 🛠️ Tech stack

[![Tech stack](https://skillicons.dev/icons?i=python,java,django,fastapi,postgres,redis,docker,kubernetes,githubactions,aws,linux,git)](https://skillicons.dev)

**GenAI:** LLM agents and tool calling · RAG · embeddings and vector search (ChromaDB) · LLM evaluation · LangChain · LangGraph · Claude API <br>
**Distributed systems:** Celery · task queues · concurrency and locking · idempotency · fault tolerance · chaos testing · benchmarking

### 📜 Certifications

- [Google AI Professional Certificate](https://coursera.org/share/af5dd0aa983b8c0af555933d73d40689), Google (Oct 2026)
- [Google AI Essentials](https://coursera.org/share/8787ba726a2a7d1e29c4dc52e10fb601), Google (Sep 2026)

### 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-karthiksbh-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthiksbh/)
[![Email](https://img.shields.io/badge/Email-karthiksbh%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:karthiksbh@gmail.com)
