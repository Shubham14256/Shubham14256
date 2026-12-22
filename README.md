<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0f17,100:22d3ee&height=190&section=header&text=Shubham%20Solat&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Developer%20%C2%B7%20Reliable%20WhatsApp%20and%20backend%20automation%20for%20healthcare&descSize=15&descAlignY=60" alt="header" />

<a href="https://github.com/Shubham14256">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=900&color=22D3EE&center=true&vCenter=true&width=720&lines=I+build+reliable+WhatsApp+%2B+backend+systems;Node.js+%C2%B7+Java+%C2%B7+Next.js+%C2%B7+PostgreSQL;Builder+mindset%3A+I+ship%2C+test+and+fix+what+breaks;Open+to+SWE+internships+(India+%2F+remote)" alt="typing intro" />
</a>

<br/>

<a href="https://shubhamsolat.vercel.app"><img src="https://img.shields.io/badge/Portfolio-shubhamsolat.vercel.app-22d3ee?style=for-the-badge&logo=vercel&logoColor=black" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/shubham-solat-010b66248/"><img src="https://img.shields.io/badge/LinkedIn-Shubham%20Solat-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:shubhamsolat36@gmail.com"><img src="https://img.shields.io/badge/Email-shubhamsolat36%40gmail.com-0b0f17?style=for-the-badge&logo=gmail&logoColor=22d3ee" alt="Email" /></a>
<a href="https://x.com/Shubham70____"><img src="https://img.shields.io/badge/X-@Shubham70____-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>

</div>

---

## 👋 About me

Third-year B.E. IT student in Pune. I work with a builder's mindset, close to a founder's sense of ownership: I start from a real problem, design it, ship it, test it, and fix it when it breaks. I care about what happens at 2 a.m., not just what works in the demo.

My main project is **Shubhstra**, a WhatsApp platform for clinics that I built and run myself. I am looking for a **backend or full-stack internship (India or remote)** where I can learn how production systems are operated.

---

## 🚀 Featured: Shubhstra, a WhatsApp CRM for clinics

<img src="assets/demo.gif" width="230" align="right" alt="Shubhstra demo" />

Patients book appointments and get reminders on WhatsApp. Doctors run patients, queue and live chat from a dashboard, and can pause the bot to take over a conversation.

**[▶ Watch the 57-second demo](PASTE_VIDEO_LINK)**· ** [Code] (https://github.com/Shubham14256/HealthCare_AI_Whatsapp_CRM_Platform)**


<img width="300" height="533" alt="demo" src="https://github.com/user-attachments/assets/5451f417-3f23-4bbf-bdc4-fbfa72c7d37b" />

```mermaid
flowchart LR
  P["Patient on WhatsApp"] --> M["Meta Cloud API"]
  M -->|"signed webhook"| N["Node.js + Express<br/>HMAC check"]
  N --> DB[("Supabase Postgres<br/>RLS + outbox")]
  DB --> W["Spring Boot worker<br/>lease, retry, dead-letter"]
  W --> M
  D["Next.js dashboard"] --> DB
```

**What makes it more than a chatbot**

- 🔐 **Signed webhooks:** HMAC-SHA256 over the raw request body, constant-time compare
- 📬 **Reminders that cannot be lost or sent twice (by design):** transactional outbox, idempotency key per appointment revision, `FOR UPDATE SKIP LOCKED` with leases, exponential backoff with jitter, dead-letter table
- 🏥 **Multi-tenant by design:** Supabase Auth JWTs (Node and Spring Security via JWKS), doctor-scoped APIs, Row Level Security, composite foreign keys
- 🙋 **Human in control:** doctor live chat pauses the AI for that patient
- ✅ **Tested and shippable:** JUnit and `node:test` tests, Docker Compose, GitHub Actions, Jenkinsfile
- 🧭 **Honest limits:** delivery is at-least-once; tested with real WhatsApp numbers, not at production scale; incoming message-ID dedupe is next

---

## 🧱 More things I have built

| Project | What it is | Links |
|---|---|---|
| **Booking and Payment API** | Node, Express, TypeScript, Prisma, JWT, Zod. Booking state machine, row-locked booking transaction, payment webhook | [Code](https://github.com/Shubham14256/eve-healthcare-backend) |
| **NewsX Room** | Next.js news platform with a CMS, live blogs (Pusher) and a Gemini pipeline for rewriting and translation | [Live](https://news-x-room-seven.vercel.app/) · [Code](https://github.com/Shubham14256/NewsX_Room) |
| **Route-Rakshak** | Team project: four CrewAI agents rank return-load options for trucks, with FastAPI and React | [Code](https://github.com/Shubham14256/route-rakshak-ai-logistics) |
| **Pipeline editor** | Visual node editor in React with cycle detection (DFS) on the FastAPI side | [Code](https://github.com/Shubham14256/agentic-workflow-engine) |

---

## 🧰 Tech

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,java,spring,nodejs,express,nextjs,react,postgres,supabase,docker,githubactions,git,py,fastapi,tailwind&perline=8" alt="Tech stack" />
</p>

---

## 📈 GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Shubham14256&show_icons=true&hide_border=true&bg_color=0b0f17&title_color=22d3ee&icon_color=22d3ee&text_color=cbd5e1" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shubham14256&layout=compact&hide_border=true&bg_color=0b0f17&title_color=22d3ee&text_color=cbd5e1" alt="Top languages" />
</p>

---

## 🎯 Right now

- **Looking for:** backend / full-stack SWE internship (India or remote)
- **Next on Shubhstra:** incoming message-ID dedupe, fast `200` with a queue, encrypting stored tokens, metrics and alerts
- **Learning:** event-driven patterns (queues, DLQs), observability, AWS basics
- **Ask me about:** the outbox pattern, WhatsApp webhooks, retries and idempotency, multi-tenant security

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,100:0b0f17&height=110&section=footer" alt="footer" />

</div>
