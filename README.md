<div align="center">

# Hi, I'm Lalith Madhav 👋

### Full-Stack Engineer · Backend Systems · AI Infrastructure

I build production-grade backends and AI-powered platforms — with a strong focus on security, observability, and systems that don't break under pressure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/madhavchundi)

[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lalithmadhav1112@gmail.com)

</div>

---

## 🚀 Featured Projects

---

### 💼 [CareerConnect](https://github.com/lalithmadhav11/CareerConnect) — Production MERN Job Platform
> A full-stack hiring platform with AI resume screening, multi-layer auth, and enterprise-grade observability.

**What makes it production-ready:**

- **AI Resume Screening** — Gemini evaluates candidate resumes against job descriptions, computing match scores and flagging key concerns. Includes a deterministic local fallback for test environments. Self-healing re-parse triggers automatically if resume text is missing.
- **JWT Rotation + 2FA** — Access + Refresh token model with hashed refresh tokens stored in a TTL-indexed MongoDB collection, returned via HTTP-only cookies. Email OTP hashed and auto-expiring to prevent DB bloat.
- **51 Passing Tests** — Jest + Supertest suite covering auth, RBAC, AI screening, security, and full user workflows across 6 test suites in isolated environments.
- **Graceful Shutdown** — Intercepts `SIGINT`/`SIGTERM`, drains active requests, then cleanly closes MongoDB — no dropped connections, no data corruption.
- **Deep Health Probes** — `/api/health` actively pings MongoDB, reads V8 heap/CPU load/free RAM — proves the app is *alive*, not just running.
- **Triple-layer RBAC** — `requireRole` + `requireCompanyRole` middleware. Roles: candidate / recruiter / admin at app level; employee / recruiter / admin at company level.
- **Lean Mongoose + TTL collections** — Heavy reads use `.lean()` + field projections. Otp, PendingUser, PasswordResetToken, RefreshToken all auto-purge via MongoDB TTL indexes.

`Node.js` `Express` `React` `MongoDB` `Mongoose` `Zod` `Pino` `Zustand` `Gemini AI` `Jest` `Supertest` `Cloudinary` `JWT` `Tailwind` `Shadcn/UI`

---

### 📣 [Notification Service](https://github.com/lalithmadhav11/Notification_Service) — Event-Driven Email Infrastructure
> A production-grade async notification engine with priority queuing, Dead Letter Queues, and zero message loss.

**Architecture highlights:**

- **Priority Queue** — OTP (priority 1) beats WELCOME (5) beats MARKETING (10). Critical emails like OTPs always process first, regardless of queue depth.
- **Dead Letter Queue** — Failed jobs retry up to 3× with exponential backoff. On max retries, jobs move to a DLQ in Redis for inspection and manual replay — zero permanent message loss.
- **Producer/Consumer Separation** — Worker scales independently from the API server. Heavy SMTP delivery never blocks HTTP response time.
- **Persistent audit trail** — Every job's full lifecycle (QUEUED → PROCESSING → DELIVERED / FAILED) is persisted in MongoDB, surviving Redis restarts.
- **Dashboard endpoint** — `/api/notifications/dashboard` returns real-time BullMQ + MongoDB stats: queue depth, active jobs, DLQ count, delivery rates by type.
- **Zod validation at the edge** — Invalid payloads are rejected before they touch the queue.
- **Docker-ready** — `Dockerfile` + `docker-compose.yml` for Redis and the service. Includes CI/CD GitHub Actions workflows.

`Node.js` `BullMQ` `Redis` `MongoDB` `Nodemailer` `Zod` `Docker` `GitHub Actions`

---

### 🔥 [VeriRAG](https://github.com/lalithmadhav11/VeriRAG) — RAG Hallucination Firewall
> Mathematically intercepts LLM hallucinations before they reach users using cosine similarity scoring and LangGraph agentic routing.

- Multi-node LangGraph state machine: Retrieval → Generation → Validation → Web Search fallback
- Deterministic scoring: `score = (maxSim × 0.7) + (avgSim × 0.3)` — 88% precision on 50-sample benchmark
- Async BullMQ pipeline handles 5–20s LLM chains without HTTP timeout

`LangGraph` `LangChain` `Gemini` `ChromaDB` `BullMQ` `Redis` `Node.js` `React`

---

### 🎓 [ChitraGupta](https://github.com/lalithmadhav11/ChitraGupta) — AI Academic Assistant
> Syncs university Google accounts to automate study planning — forked by 2 developers.

- Prolog-powered email categorization (urgent / important / spam)
- Gemini 2.5 Flash generates 7-day study plans factoring at-risk subjects and assignment deadlines
- Google OAuth + Classroom + Gmail API integration

`Node.js` `React` `SWI-Prolog` `Gemini AI` `Google OAuth` `MongoDB`

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | JavaScript, TypeScript, Prolog |
| **Frontend** | React, Vite, Tailwind CSS, Shadcn/UI, Zustand |
| **Backend** | Node.js, Express, Zod, Pino |
| **Auth & Security** | JWT, HTTP-only cookies, 2FA/OTP, bcrypt, RBAC |
| **AI / ML** | LangGraph, LangChain, Google Gemini, ChromaDB, RAG |
| **Queues & Cache** | BullMQ, Redis, Dead Letter Queues |
| **Databases** | MongoDB, Mongoose (TTL indexes, lean queries) |
| **Testing** | Jest, Supertest |
| **DevOps** | Docker, Docker Compose, GitHub Actions, Nodemailer |

---

## 📊 GitHub Stats

<div align="center">

![Lalith's GitHub Stats](https://github-readme-stats.vercel.app/api?username=lalithmadhav11&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=lalithmadhav11&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

## 💡 What I Care About

- **Reliability over cleverness** — Retry logic, DLQs, graceful shutdowns, and health probes aren't afterthoughts in my projects
- **Security by default** — HTTP-only cookies, hashed tokens, TTL collections, rate limiting built in from day one
- **Testable architecture** — 51 tests across 6 suites, isolated environments, no flaky infra dependencies
- **Full ownership** — design → backend → frontend → deployment, no handoffs needed

---

<div align="center">

*Open to full-time roles in full-stack engineering, backend systems, or AI infrastructure.*

**Let's build something that holds up in production.**

</div>
