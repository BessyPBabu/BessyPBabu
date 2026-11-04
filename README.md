<h1 align="left">Bessy P Babu</h1>

**Python Full Stack Developer · Django · DRF · React · LLM Integration**
Kochi, India · Open to full stack roles in Kochi, Bengaluru, Trivandrum and remote

I build full-stack products end to end: database design, REST APIs, React interfaces and background processing, with a focus on integrating LLMs into real workflows where reliability, cost and human review matter as much as the model.

[![Portfolio](https://img.shields.io/badge/Portfolio-6B1D2A?style=flat-square&logoColor=white)](https://portfolio.bessypbabu.online/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/bessypbabu)
[![Email](https://img.shields.io/badge/Email-bessypbabu%40gmail.com-1C1917?style=flat-square&logo=gmail&logoColor=white)](mailto:bessypbabu@gmail.com)

---

### Featured Projects

**[CarbonSentry](https://github.com/BessyPBabu/Carbonsentry-backend)** — AI supply-chain carbon compliance SaaS · *Solo developer*
Multi-tenant SaaS where companies collect vendor emission certificates; an LLM pipeline validates each document and scores vendor risk, and a human reviews only low-confidence cases.
- LangChain + Gemini pipeline with Pydantic-validated outputs: parallel relevance and authenticity checks, metadata extraction, weighted confidence scoring
- Pre-AI input gate rejects corrupt or blank files in under 1 second at zero API cost; valid documents complete in 5–12 seconds via Celery
- 11 modules, per-organisation data isolation, 3 roles enforced on every endpoint, WebSocket chat, 271 automated tests
- Repos: [backend](https://github.com/BessyPBabu/Carbonsentry-backend) · [frontend](https://github.com/BessyPBabu/Carbonsentry-frontend) · [deployment](https://github.com/BessyPBabu/Carbonsentry-Main)

**[HireD](https://github.com/Buildathon-HireD-Brototype-2026/Caffeine-Coders)** — B2B driver-hire and dispatch platform · *Team Lead & Backend Developer, Brototype Buildathon*
Partner companies book trips, ops assigns verified drivers, drivers run trips from a mobile app, and month-end statements go through two-admin verification.
- Led a 4-person team (React + Flutter) to deliver every P0 requirement of a 3-app product in 4 weeks
- Backend: 14 Django apps, 148 REST endpoints, 2 WebSocket endpoints, 28-table PostgreSQL schema, 2,313 tests
- Money rules enforced in the database: exactly-once payouts, append-only wallet ledger, audit log

**[AudioBliss]([AUDIOBLISS-REPO-LINK])** — Headphone e-commerce platform · *Solo developer*
- 7 Django apps plus a services layer; Razorpay with signature verification, capture and duplicate-safe webhooks; 4 payment modes
- Audited and fixed security and payment bugs, including a password-reset account takeover; 100+ automated tests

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
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Database & Testing**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)

**DevOps & Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

### Engineering Notes
A few real problems I've solved:
- **Race condition:** vendor risk was scored before validation results were committed, so every vendor showed "low" risk. Moved the calculation after commit.
- **Lost payments:** Razorpay payments were authorised but never captured. Added capture with signature verification and wallet credit-back on failure.
- **Browser closed after paying:** added a signature-verified, duplicate-safe webhook so orders still confirm.
- **Double payouts:** prevented paying a driver twice with database constraints and triggers.

---

### Currently
- Learning system design and DSA in Python
- Adding Prometheus and Grafana monitoring to CarbonSentry
- Background: B.Tech in CSE · published ML research on phishing detection (IJISCS, 2019)
