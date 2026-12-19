<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Veeresh%20Pasare&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=Software%20Engineer%20%E2%80%A2%20Backend%20Developer%20%E2%80%A2%20Python%20%E2%80%A2%20FastAPI&descSize=20&descAlignY=60&animation=fadeIn" width="100%" alt="Veeresh Pasare banner" />

<a href="https://github.com/Veereshp984">
  <img src="https://readme-typing-svg.herokuapp.com?font=Poppins&weight=600&size=22&duration=3200&pause=900&color=60A5FA&center=true&vCenter=true&width=700&height=45&lines=I+build+backend+systems+with+Python+and+FastAPI;Transactions+%2B+JWT+auth+%2B+payments+%2B+caching;Also+building+RAG+apps+with+pgvector;Open+to+Software+Engineer+%2F+Backend+roles+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

<a href="mailto:pasareveeresh0908@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/veeresh-pasare"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Veereshp984?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<img src="https://img.shields.io/badge/Status-Open%20to%20work-22C55E?style=for-the-badge" alt="Open to work" />

</div>

<br/>

<!-- ═══════════════════════════ ABOUT ═══════════════════════════ -->
## 👋 About Me

I'm a **2026 B.Tech graduate in Artificial Intelligence & Data Science** who builds backend systems in **Python and FastAPI**. I care about the parts that make an application reliable: database transactions, row locking to prevent overselling and duplicate payments, authentication, caching, and tests. I also build LLM apps, where the focus is **retrieval quality**: getting the right context to the model, grounding answers in evidence, and failing gracefully when the evidence isn't there.

```python
class VeereshPasare:
    role      = "Software Engineer / Backend Developer"
    location  = "Bengaluru, India 📍"
    focus     = ["Backend APIs", "PostgreSQL", "Reliable transactions", "RAG / LLM apps"]
    stack     = ["Python", "FastAPI", "PostgreSQL", "Redis", "Docker"]
    open_to   = "Software Engineer / Backend roles (Bengaluru, Pune, Hyderabad, Remote)"
    available = "Immediately"
```

<br/>

<!-- ═══════════════════════════ FOCUS ═══════════════════════════ -->
## 🎯 What I Do

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚙️ Backend & APIs</h3>
      REST APIs with FastAPI, JWT authentication, role-based access control, and background workers and queues.
    </td>
    <td width="33%" valign="top">
      <h3>🗄️ Databases</h3>
      PostgreSQL schemas and Alembic migrations, transactions with row locking, SQL joins and aggregations, Redis caching.
    </td>
    <td width="33%" valign="top">
      <h3>🔍 RAG & LLM Apps</h3>
      Embeddings, hybrid search (vector + keyword), Reciprocal Rank Fusion, cross-encoder reranking, and grounded answers with citations.
    </td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════ FEATURED ═══════════════════════════ -->
## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/ChargeFlow-EV-Charging-Management-Platform">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=ChargeFlow-EV-Charging-Management-Platform&theme=tokyonight&hide_border=true" alt="ChargeFlow" />
      </a>
      <b>⚡ ChargeFlow</b><br/>
      EV charging platform to discover nearby stations, book slots with overlap checks, manage queues, pay with Razorpay (signature verification and row locking to avoid duplicate processing), and plan routes. JWT auth, Redis caching, Docker Compose, and pytest unit and functional tests. Includes an AI chatbot assistant.<br/><br/>
      <sub><code>Python</code> · <code>FastAPI</code> · <code>PostgreSQL</code> · <code>SQLAlchemy</code> · <code>Redis</code> · <code>Docker</code> · <code>pytest</code> · <code>React</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/inventory-core">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=inventory-core&theme=tokyonight&hide_border=true" alt="InventoryCore" />
      </a>
      <b>📦 InventoryCore</b><br/>
      Inventory and order management backend. Order placement is a single database transaction that locks stock rows (<code>SELECT ... FOR UPDATE</code>), rejects insufficient stock and rolls back on failure. JWT login with role-based access, sales reports with SQL aggregations, low-stock alerts, audit logging, Alembic migrations, and pytest tests for concurrent orders.<br/><br/>
      <sub><code>Python</code> · <code>FastAPI</code> · <code>PostgreSQL</code> · <code>SQLAlchemy</code> · <code>Alembic</code> · <code>pytest</code></sub>
    </td>
  </tr>
</table>

<br/>

### 🚨 IncidentIQ: AI-Powered Cloud Incident Intelligence

> An AI troubleshooting assistant that helps developers investigate infrastructure incidents by retrieving evidence from technical documentation and answering **only** when the evidence supports it.

```mermaid
flowchart LR
    A["Technical Docs"] --> B["Chunk and Embed (Ollama)"]
    B --> C[("PostgreSQL + pgvector")]
    Q["Incident Query"] --> D["Vector Search"]
    Q --> E["Keyword Search"]
    C --> D
    C --> E
    D --> F["Reciprocal Rank Fusion"]
    E --> F
    F --> G["Cross-Encoder Reranker"]
    G --> H{"Enough evidence?"}
    H -->|Yes| I["Groq LLM: Answer + Citations"]
    H -->|No| J["Safe Fallback Response"]
```

| | |
|---|---|
| **Retrieval** | Hybrid search (pgvector + keyword) fused with RRF, then re-scored by a cross-encoder |
| **Generation** | Groq-hosted LLM with source citations |
| **Reliability** | Evidence validation and fallback responses when context is insufficient |
| **Embeddings** | Generated locally with Ollama |
| **Stack** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **Repo** | 🔒 Coming soon |

<br/>

<!-- ═══════════════════════════ MORE PROJECTS ═══════════════════════════ -->
## 🧩 More Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/Email-scheduler">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=Email-scheduler&theme=tokyonight&hide_border=true" alt="Email Scheduler" />
      </a>
      <b>📧 Email Scheduler</b><br/>
      Backend service that schedules emails and delivers them asynchronously through a Redis-backed job queue with dedicated workers.<br/><br/>
      <sub><code>Node.js</code> · <code>Express</code> · <code>PostgreSQL</code> · <code>Redis</code> · <code>BullMQ</code> · <code>Nodemailer</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/codebase-qa-bot">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=codebase-qa-bot&theme=tokyonight&hide_border=true" alt="Codebase Q&A Bot" />
      </a>
      <b>🤖 Codebase Q&A Bot</b><br/>
      Connect a GitHub repo and ask questions about it in natural language. Language-aware chunking, Hugging Face embeddings, ChromaDB retrieval, and source-grounded answers from Groq.<br/><br/>
      <sub><code>Python</code> · <code>RAG</code> · <code>ChromaDB</code> · <code>Hugging Face</code> · <code>Groq</code> · <code>Streamlit</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/qa-automation-framework">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=qa-automation-framework&theme=tokyonight&hide_border=true" alt="QA Automation Framework" />
      </a>
      <b>🧪 QA Automation Framework</b><br/>
      Selenium + Pytest test framework built on the Page Object Model with reusable page classes and organized test suites.<br/><br/>
      <sub><code>Python</code> · <code>Selenium</code> · <code>Pytest</code></sub>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════ TECH STACK ═══════════════════════════ -->
## 🛠️ Tech Stack

**Languages**

<img src="https://skillicons.dev/icons?i=python,java,js" alt="Languages" />

**Backend & Databases**

<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,postgres,mongodb,mysql,redis" alt="Backend" />

`SQLAlchemy` · `Alembic` · `REST APIs` · `JWT Authentication` · `Role-Based Access Control` · `BullMQ`

**Tools & Testing**

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,docker,pytest,npm" alt="Tools" />

**Frontend**

<img src="https://skillicons.dev/icons?i=html,css,js,react,vite,tailwind,bootstrap" alt="Frontend" />

**AI / GenAI**

![RAG](https://img.shields.io/badge/RAG-2563EB?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMs-7C3AED?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-0EA5E9?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/Embeddings-10B981?style=for-the-badge)
![Hybrid Search](https://img.shields.io/badge/Hybrid%20Search-F59E0B?style=for-the-badge)
![RRF](https://img.shields.io/badge/RRF-EF4444?style=for-the-badge)
![Cross--Encoder Reranking](https://img.shields.io/badge/Cross--Encoder%20Reranking-EC4899?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

<br/>

<!-- ═══════════════════════════ OPEN SOURCE ═══════════════════════════ -->
## 🤝 Open Source & Collaboration

I'm looking to contribute to open-source projects in the **backend, LLM tooling and RAG** space. If you're building something in that area, I'd love to chat.

<br/>

<!-- ═══════════════════════════ CONTACT ═══════════════════════════ -->
## 📫 Let's Connect

<div align="center">

I'm actively looking for **Software Engineer / Backend Developer** opportunities in Bengaluru, Pune, Hyderabad or Remote, and I can join immediately.

<a href="mailto:pasareveeresh0908@gmail.com"><img src="https://img.shields.io/badge/pasareveeresh0908%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/veeresh-pasare"><img src="https://img.shields.io/badge/veeresh--pasare-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br/><br/>

<i>Building reliable applications that solve real-world problems. 🚀</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:2563EB,100:0F172A&height=120&section=footer" width="100%" alt="Footer" />

</div>
