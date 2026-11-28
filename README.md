<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Veeresh%20Pasare&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=AI%20Engineer%20%E2%80%A2%20Generative%20AI%20%E2%80%A2%20RAG%20Systems&descSize=20&descAlignY=60&animation=fadeIn" width="100%" alt="Veeresh Pasare banner" />

<a href="https://github.com/Veereshp984">
  <img src="https://readme-typing-svg.herokuapp.com?font=Poppins&weight=600&size=22&duration=3200&pause=900&color=60A5FA&center=true&vCenter=true&width=700&height=45&lines=I+build+production-minded+RAG+pipelines;Hybrid+search+%2B+reranking+%2B+grounded+answers;Python+%7C+FastAPI+%7C+PostgreSQL+%7C+pgvector;Open+to+AI+%2F+GenAI+Engineer+roles+%F0%9F%9A%80" alt="Typing SVG" />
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

I'm a **2026 B.Tech graduate in Artificial Intelligence & Data Science** who builds practical applications on top of LLMs. My focus is the part of GenAI that decides whether a product is actually useful: **retrieval quality**. I care about getting the right context to the model, grounding answers in evidence, and failing gracefully when the evidence isn't there.

```python
class VeereshPasare:
    role      = "AI Engineer / Generative AI Engineer"
    location  = "India 📍"
    focus     = ["RAG", "Hybrid Retrieval", "LLM Apps", "Backend APIs"]
    stack     = ["Python", "FastAPI", "PostgreSQL", "pgvector", "React"]
    currently = "Improving retrieval accuracy & evaluation in RAG pipelines"
    open_to   = "Full-time AI Engineer / GenAI Engineer roles"
```

<br/>

<!-- ═══════════════════════════ FOCUS ═══════════════════════════ -->
## 🎯 What I Do

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🔍 Retrieval & RAG</h3>
      Embeddings, hybrid search (vector + keyword), Reciprocal Rank Fusion, cross-encoder reranking, and retrieval evaluation.
    </td>
    <td width="33%" valign="top">
      <h3>🤖 LLM Applications</h3>
      Prompt engineering, grounded generation with citations, evidence validation, and safe fallbacks when context is insufficient.
    </td>
    <td width="33%" valign="top">
      <h3>⚙️ Backend & Data</h3>
      REST APIs with FastAPI, PostgreSQL schemas and migrations, vector databases, background workers and queues.
    </td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════ FEATURED ═══════════════════════════ -->
## 🚀 Featured Project

### 🚨 IncidentIQ: AI-Powered Cloud Incident Intelligence

> An AI troubleshooting assistant that helps developers investigate infrastructure incidents by retrieving evidence from technical documentation and answering **only** when the evidence supports it.

```mermaid
flowchart LR
    A[📄 Technical Docs] --> B[Chunk + Embed<br/>Ollama]
    B --> C[(PostgreSQL<br/>pgvector)]
    Q[❓ Incident Query] --> D[Vector Search]
    Q --> E[Keyword Search]
    C --> D
    C --> E
    D --> F[Reciprocal Rank Fusion]
    E --> F
    F --> G[Cross-Encoder<br/>Reranker]
    G --> H{Enough<br/>evidence?}
    H -- Yes --> I[Groq LLM<br/>Answer + Citations]
    H -- No --> J[Safe Fallback<br/>Response]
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
      <a href="https://github.com/Veereshp984/codebase-qa-bot">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=codebase-qa-bot&theme=tokyonight&hide_border=true" alt="Codebase Q&A Bot" />
      </a>
      <b>🤖 Codebase Q&A Bot</b><br/>
      Connect a GitHub repo and ask questions about it in natural language. Language-aware chunking, Hugging Face embeddings, ChromaDB retrieval, and source-grounded answers from Groq.<br/><br/>
      <sub><code>Python</code> · <code>RAG</code> · <code>ChromaDB</code> · <code>Hugging Face</code> · <code>Groq</code> · <code>Streamlit</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Veereshp984/ChargeFlow-EV-Charging-Management-Platform">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=ChargeFlow-EV-Charging-Management-Platform&theme=tokyonight&hide_border=true" alt="ChargeFlow" />
      </a>
      <b>⚡ ChargeFlow</b><br/>
      EV charging platform to discover nearby stations, book chargers, manage queues, and plan routes, with an AI chatbot assistant.<br/><br/>
      <sub><code>React</code> · <code>FastAPI</code> · <code>Python</code> · <code>PostgreSQL</code> · <code>SQLAlchemy</code></sub>
    </td>
  </tr>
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
      <a href="https://github.com/Veereshp984/qa-automation-framework">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=Veereshp984&repo=qa-automation-framework&theme=tokyonight&hide_border=true" alt="QA Automation Framework" />
      </a>
      <b>🧪 QA Automation Framework</b><br/>
      Selenium + Pytest test framework built on the Page Object Model with reusable page classes and organized test suites.<br/><br/>
      <sub><code>Python</code> · <code>Selenium</code> · <code>Pytest</code></sub>
    </td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════ TECH STACK ═══════════════════════════ -->
## 🛠️ Tech Stack

**Languages**

<img src="https://skillicons.dev/icons?i=python,java,js" alt="Languages" />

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

**Backend & Databases**

<img src="https://skillicons.dev/icons?i=fastapi,flask,nodejs,express,postgres,mongodb,mysql,redis" alt="Backend" />

`SQLAlchemy` · `Alembic` · `REST APIs` · `Vector Databases` · `BullMQ`

**Frontend**

<img src="https://skillicons.dev/icons?i=html,css,js,react,vite,tailwind,bootstrap" alt="Frontend" />

**Tools**

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,docker,npm" alt="Tools" />

<br/>

<!-- ═══════════════════════════ GITHUB STATS ═══════════════════════════ -->
## 📊 GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Veereshp984&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&rank_icon=github" alt="GitHub Stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Veereshp984&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" alt="Top Languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Veereshp984&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

</div>

<br/>

<!-- ═══════════════════════════ OPEN SOURCE ═══════════════════════════ -->
## 🤝 Open Source & Collaboration

I'm looking to contribute to open-source projects in the **LLM tooling, RAG, and developer-productivity** space. If you're building something in that area, or want a hand with a retrieval pipeline, I'd love to chat.

<br/>

<!-- ═══════════════════════════ CONTACT ═══════════════════════════ -->
## 📫 Let's Connect

<div align="center">

I'm actively looking for **AI Engineer / Generative AI Engineer** opportunities.

<a href="mailto:pasareveeresh0908@gmail.com"><img src="https://img.shields.io/badge/pasareveeresh0908%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/veeresh-pasare"><img src="https://img.shields.io/badge/veeresh--pasare-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=Veereshp984&label=Profile%20views&color=2563EB&style=flat-square" alt="Profile views" />

<br/>

<i>Building intelligent applications that solve real-world problems. 🚀</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:2563EB,100:0F172A&height=120&section=footer" width="100%" alt="Footer" />

</div>
