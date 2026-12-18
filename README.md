<h1 align="left">Hi, I'm Bessy P Babu 👋</h1>

**Python Full Stack Developer · Django · DRF · React · PostgreSQL · LLM Integration**
📍 Kochi, India · **Open to work:** full stack and backend Python roles in Kochi, Bengaluru, Trivandrum or remote

I build full-stack products end to end: database design, REST APIs, React interfaces, background jobs and real-time features. I also integrate LLMs into real workflows, where reliability, cost and human review matter as much as the model.

[![Portfolio](https://img.shields.io/badge/Portfolio-6B1D2A?style=flat-square&logoColor=white)](https://portfolio.bessypbabu.online/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/bessypbabu)
[![Email](https://img.shields.io/badge/Email-bessypbabu%40gmail.com-1C1917?style=flat-square&logo=gmail&logoColor=white)](mailto:bessypbabu@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-2B4A6F?style=flat-square)](https://portfolio.bessypbabu.online/Bessy_P_Babu_Full_Stack_Developer_Resume.pdf)

### At a glance
- 🏆 **Top 5 of 42 teams** in Brototype Buildathon 2026, as **Team Lead & Backend Developer**
- 🧩 **200+ REST endpoints** and a **63-table PostgreSQL schema** designed and built
- ✅ **8,300+ automated tests** written across my projects
- 🤖 **LLM pipeline in production:** LangChain + Gemini with confidence scoring and human review

---

### Featured Projects

#### 🌱 [CarbonSentry](https://github.com/BessyPBabu/Carbonsentry-Main): AI-powered supplier carbon compliance SaaS · *Solo developer*
Companies onboard suppliers and collect emissions documents. An LLM pipeline validates each document and scores vendor risk, and officers review only the low-confidence cases.
- **AI pipeline:** LangChain + Gemini with Pydantic-validated outputs, parallel relevance and authenticity checks, and a weighted confidence score. Low-confidence documents go to a human review queue with a reasoning trace.
- **Input gate:** rejects corrupt or blank files in under 1 second at zero API cost. Valid documents finish in 5–12 seconds as Celery tasks with retries.
- **Platform:** multi-tenant data isolation, 3 roles on every endpoint, OTP onboarding, live officer–vendor chat over WebSockets, risk dashboards and PDF reports.
- **Quality:** 4,000+ automated tests (pytest + Vitest), Prometheus and Grafana monitoring of API and AI usage.
- 🔗 [demo](https://carbonsentry.bessypbabu.online) · [backend](https://github.com/BessyPBabu/Carbonsentry-backend) · [frontend](https://github.com/BessyPBabu/Carbonsentry-frontend) · [Main](https://github.com/BessyPBabu/Carbonsentry-Main)

#### 🚚 HireD: B2B operations platform · *Team Lead & Backend Developer, Brototype Buildathon 2026 · Top 5 of 42*
Four connected products built in six weeks for a real client: a backend, an admin portal, a B2B partner portal and an Android app.
- **Leadership:** led a 4-person team (2 web, 1 mobile). I handled planning, module ownership, early API contracts, code reviews and the PR workflow.
- **Backend:** modular monolith with 16 Django apps, 200+ REST and 2 WebSocket endpoints, a 63-table PostgreSQL schema and 4,200+ tests.
- **Reliability:** rules enforced in PostgreSQL (constraints, triggers, row locks), an append-only ledger, idempotency keys and a transactional email outbox.
- **Security:** JWT refresh rotation with reuse detection, token versioning for sign-out on all devices, and role- and region-scoped access.
- 🔒 Private repository (client-owned). Architecture details are available on request.

#### 🎧 [AudioBliss](https://github.com/BessyPBabu/audiobliss): headphone e-commerce platform · *Solo developer*
- 7 Django apps with a services layer: variants, offers, coupons, wallet and returns. Stock is locked at checkout.
- Razorpay with signature verification, payment capture and duplicate-safe webhooks across 4 payment modes.
- Audited and fixed security and payment bugs, including a password-reset account takeover. 100+ automated tests.
- 🔗 [GitHub](https://github.com/BessyPBabu/audiobliss) · [Demo video](YOUR-YOUTUBE-LINK)

---

### Tech Stack

**Backend**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![WebSockets](https://img.shields.io/badge/Django_Channels-WebSockets-44B78B?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**AI / LLM**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Database & Testing**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)

**DevOps & Monitoring**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

### Hard bugs I've solved
- **Every vendor looked safe:** risk was scored before validation results were committed, so all vendors showed "low". I moved the scoring after the commit.
- **Paid, but the money never arrived:** Razorpay payments were authorised but never captured. I added capture with signature verification and wallet credit-back on failure.
- **Browser closed after paying:** I added a signature-verified, duplicate-safe webhook so orders still confirm.
- **The same request, twice:** I stopped double taps and retries from creating duplicates with row locks, unique keys and idempotency keys in PostgreSQL.

---

### Currently
- Learning system design and DSA in Python
- B.Tech in Computer Science and Engineering · Full Stack Web Development Program at Brototype, Kochi
