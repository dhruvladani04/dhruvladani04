<h1 align="center">Dhruv Ladani</h1>

<p align="center">
  <b>AI Engineer &nbsp;·&nbsp; Product Builder</b><br/>
  I build agentic AI systems — and then define the metrics that prove they work.
</p>

<p align="center">
  <a href="https://dhruvladaniportfolio.netlify.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/dhruv-ladani-a65578252"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:dhruvladani04@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### Currently

- 🤖 **AI Engineer @ Impresa.ai Consulting** — GenAI platform work: prompt/metadata pipelines, ML preprocessing, POC delivery
- 🎓 **B.Tech Computer Engineering, PDEU** (9.4 CGPA) · **Product Management & Agentic AI, IIT Patna**
- 🧪 Building with **LangGraph, RAG, and multi-agent orchestration** — currently deep on self-correcting retrieval (CRAG / Self-RAG)
- 📍 Gujarat, India · open to remote & hybrid

---

## What I do

I sit in the overlap between shipping AI systems and owning the product around them. Two tracks, same projects:

<table>
<tr>
<th width="50%">🧠 Engineering</th>
<th width="50%">📐 Product</th>
</tr>
<tr valign="top">
<td>

- Multi-agent orchestration (LangChain, LangGraph)
- RAG pipelines — hybrid search, RRF, reranking, vector stores
- LLM evaluation with Ragas & custom golden datasets
- Python / TypeScript backends, REST APIs, Docker
- Prompt engineering & structured output validation

</td>
<td>

- 0→1 product development, MVP scoping
- User research → user stories & acceptance criteria
- KPI definition, north-star metrics, funnel analytics
- Roadmapping & impact–effort prioritization
- Sprint planning, backlog grooming, stakeholder alignment

</td>
</tr>
</table>

---

## Featured Projects

Ranked by depth, not recency.

| # | Project | What it does | Stack |
|:--|:--|:--|:--|
| **01** | **[Agentic Compliance Auditor](https://github.com/dhruvladani04/Agentic-Compliance-Auditor)**<br/><sub>🛡️ Flagship · Live on Streamlit Cloud</sub> | Autonomous compliance Q&A over policy documents using a self-correcting **CRAG + Self-RAG** graph — retrieve → grade context → rewrite/web-search → generate → hallucination grader → answer grader. Hybrid **BM25 + dense** retrieval fused with RRF and reranked locally via FlashRank; parent-child chunking matches on 300-char leaves but synthesizes from 1200-char parents. BYOK security, multi-format ingestion, and a Ragas evaluation harness that accepts custom golden datasets. | `Python` `LangGraph` `ChromaDB` `Gemini` `Ragas` `LangSmith` |
| **02** | **[BugVision AI](https://github.com/dhruvladani04/BugVision-AI)**<br/><sub>🏆 Google DeepMind competition entry</sub> | Multimodal debugging assistant that reads **screen recordings alongside source code** to localize bugs. Gemini 2.5 Flash handles runtime behavior; Gemini 3 Pro handles architectural reasoning. | `TypeScript` `Gemini 2.5/3` `Multimodal` |
| **03** | **[Recruit-AI](https://github.com/dhruvladani04/recruitaiplatform)** | Agentic recruitment platform for SMBs. Multi-agent resume parsing with semantic JD matching, RAG grounded on a Supabase vector store to cut screening hallucinations, real-time agent status over WebSockets. Built the full arc: recruiter interviews → north-star metrics (time-to-hire, screening accuracy) → impact–effort roadmap → MVP. | `TypeScript` `GPT-4o` `Supabase` `RAG` |
| **04** | **[Agile Sprint Guardian](https://github.com/dhruvladani04/Agile-Sprint-Guardian)** | A virtual Agile squad. A *Virtual PO* agent prioritizes and a *Virtual Tech Lead* agent estimates complexity via chain-of-thought; agents exchange structured JSON and validate Acceptance Criteria against a schema before commit. Raw feature requests in, reviewed User Stories out — **~40% less simulated sprint-planning overhead**. | `JavaScript` `Multi-Agent` `CoT` |
| **05** | **[AI PM Co-pilot](https://github.com/dhruvladani04/AI_PM-Co-pilot)** | Product tooling built for *probabilistic* systems rather than deterministic ones. Background agents automate synthesis, prototyping, and testing instead of static specs. | `Python` `LLM Agents` |
| **06** | **[SkillSage AI](https://github.com/dhruvladani04/Skill-Sage-AI-Assistant)** | Learning companion that turns current skills + target goals into a personalized roadmap with curated resources. | `JavaScript` `LLM` |
| **07** | **[Smart Job Prep Assistant](https://github.com/dhruvladani04/smart-job-prep-assistant)** | Parses job descriptions, scores resume fit by cosine similarity, generates STAR-framework bullets. Async OpenAI calls cut report generation **~35%**. | `JavaScript` `NLP` `OpenAI` |

<details>
<summary><b>📊 Agentic Compliance Auditor — measured Ragas results</b></summary>

<br/>

Benchmarked against a curated 11-question compliance suite covering policy conflicts, multi-hop reasoning, numerical thresholds, and edge cases. Gains came from hybrid search, RRF fusion, and local reranking.

| Metric | Baseline | Production | Δ |
|:--|:--:|:--:|:--:|
| Context Precision | 68.9% | **81.8%** | ▲ 12.9 |
| Answer Relevancy | 68.9% | **81.4%** | ▲ 12.5 |
| Faithfulness | 70.3% | **75.9%** | ▲ 5.6 |
| Context Recall | 79.5% | **83.6%** | ▲ 4.1 |

</details>

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

**GenAI & ML**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white)
![Ragas](https://img.shields.io/badge/Ragas-6F42C1?style=for-the-badge&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_%26_Vector_Search-2C3E50?style=for-the-badge&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Build & Ship**

![React](https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4ea94b?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FE4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

**Product & Design**

![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Mixpanel](https://img.shields.io/badge/Mixpanel-7856FF?style=for-the-badge&logo=mixpanel&logoColor=white)

---

## Beyond the code

- 🏅 **GATE Qualified (CS/IT)** — 2025 & 2026
- 🏆 **Odoo Hackathon Finalist**
- 👨‍💻 **Tech Head**, Computer Society of India — PDEU
- 📱 **App Development Lead**, ACM Student Chapter

---

## GitHub Activity

<!--
  Stats + top-langs are served from a self-hosted github-readme-stats instance:
  github-readme-stats-omega-vert-36.vercel.app
  The streak card uses the maintainer's public instance (streak-stats.demolab.com).
  If the streak card ever stops loading, either self-host it or delete that block.
-->

<div align="center">

<a href="https://github.com/dhruvladani04">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-omega-vert-36.vercel.app/api?username=dhruvladani04&show_icons=true&include_all_commits=true&hide=issues,contribs&hide_border=true&border_radius=12&bg_color=0D1117&title_color=58A6FF&icon_color=58A6FF&text_color=E6EDF3&ring_color=58A6FF"/>
  <img height="170" alt="Dhruv's GitHub stats" src="https://github-readme-stats-omega-vert-36.vercel.app/api?username=dhruvladani04&show_icons=true&include_all_commits=true&hide=issues,contribs&hide_border=true&border_radius=12&bg_color=FFFFFF&title_color=0969DA&icon_color=0969DA&text_color=1F2328&ring_color=0969DA"/>
</picture>
</a>
<a href="https://github.com/dhruvladani04">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-omega-vert-36.vercel.app/api/top-langs/?username=dhruvladani04&layout=compact&langs_count=8&hide_border=true&border_radius=12&bg_color=0D1117&title_color=58A6FF&text_color=E6EDF3"/>
  <img height="170" alt="Top languages" src="https://github-readme-stats-omega-vert-36.vercel.app/api/top-langs/?username=dhruvladani04&layout=compact&langs_count=8&hide_border=true&border_radius=12&bg_color=FFFFFF&title_color=0969DA&text_color=1F2328"/>
</picture>
</a>

<br/><br/>

<a href="https://github.com/dhruvladani04">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=dhruvladani04&hide_border=true&border_radius=12&background=0D1117&border=30363D&stroke=30363D&ring=58A6FF&fire=F78166&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=58A6FF&sideLabels=C9D1D9&dates=8B949E"/>
  <img height="170" alt="Contribution streak" src="https://streak-stats.demolab.com?user=dhruvladani04&hide_border=true&border_radius=12&background=FFFFFF&border=D0D7DE&stroke=D0D7DE&ring=0969DA&fire=D1242F&currStreakNum=1F2328&sideNums=1F2328&currStreakLabel=0969DA&sideLabels=1F2328&dates=656D76"/>
</picture>
</a>

</div>

---

<p align="center">
  <b>Open to full-time roles in Product, Agentic AI, and GenAI Engineering.</b><br/>
  <sub>Best way to reach me: <a href="mailto:dhruvladani04@gmail.com">dhruvladani04@gmail.com</a></sub>
</p>
