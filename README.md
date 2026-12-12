### Hi, I'm Karthik 👋

**Software Engineer, Backend & Applied AI** · Hyderabad, India

I build production backend systems in Python and Django and LLM agents that hold up in production. Right now I'm a Software Engineer at **Affinsys AI** (BankBuddy.ai · TelcoBuddy.ai · InsureBuddy.ai), working on a multi-tenant customer-support platform that serves **1M+ API requests a day**.

- ⚡ Raised API throughput by ~40% through PostgreSQL indexing, selective denormalization and N+1 fixes
- 🤝 Cut agent-handoff response times by ~70% by optimizing the async bot-to-agent flow
- 🧪 Raised test coverage from ~50% to ~90%, which cut production incidents by ~30%
- 🎓 B.Tech CSE, VIT Vellore (2024), Rank 4, CGPA 9.43

### 🚀 Projects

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

**GenAI:** LLM agents and tool calling · RAG · embeddings and vector search (ChromaDB) · LLM evaluation · LangChain · LangGraph · Claude API
**Distributed systems:** Celery · task queues · concurrency and locking · idempotency · fault tolerance

### 📈 GitHub stats

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=karthiksbh&show_icons=true&hide_border=true)](https://github.com/karthiksbh)
[![GitHub streak](https://streak-stats.demolab.com/?user=karthiksbh&hide_border=true)](https://git.io/streak-stats)

### 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-karthiksbh-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthiksbh/)
[![Email](https://img.shields.io/badge/Email-karthiksbh%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:karthiksbh@gmail.com)

<sub>Away from the keyboard: photography 📷 and piano 🎹</sub>
