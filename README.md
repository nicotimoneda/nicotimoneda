<div align="center">

# Hi, I'm Nico 👋

**AI Engineer** · I build agentic LLM systems that run in production, and I measure them before I trust them.

[![Capitole](https://img.shields.io/badge/Mid%20AI%20Engineer-Capitole-2E2E2E?style=flat-square)](https://www.capitole-consulting.com)
[![Google Cloud](https://img.shields.io/badge/-Google%20ADK%20%C2%B7%20Vertex%20AI%20%C2%B7%20Gemini-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://google.github.io/adk-docs/)
[![Available](https://img.shields.io/badge/Open%20to%20work-AI%20%2F%20ML%20Engineer-1A7F37?style=flat-square)](mailto:nicotimoneda@gmail.com)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nicolas-timoneda-martinez)
[![Substack](https://img.shields.io/badge/-Substack-FF6719?style=flat-square&logo=substack&logoColor=white)](https://nicotimoneda.substack.com)

</div>

---

### What I'm doing right now

- 🛠️ **Mid AI Engineer** at **Capitole**, building agentic AI on Google Cloud with **Google ADK**, **Gemini** and **Vertex AI** for a client in the banking sector
- ⚽ Just shipped [**PitchIQ**](https://github.com/nicotimoneda/pitchiq), an AI scouting analyst that can't invent a number
- ✍️ Writing about ML engineering on [**Substack**](https://nicotimoneda.substack.com): honest validation, negative results included
- 🔎 Looking for **full-time ML Engineer / AI Developer roles**, remote or hybrid out of Madrid

---

### Experience

**Mid AI Engineer · Capitole** · *Dec 2026 – present*  
Generative AI engineering for a banking client: agentic solutions on Google Cloud with Google ADK and Gemini models served through Vertex AI.

**Junior AI Engineer · NTT DATA** · *Jun – Dec 2026*  
Optimised a multi-agent RAG support assistant in production:
- Cut fixed per-call LLM overhead by **98.6%** (~11,000 → 158 tokens), per-call latency by up to 27% and input tokens per query by ~80%
- Improved retrieval accuracy **4.8×** (recall@6 from 15% to 72.5%) with hybrid full-text + semantic search at ~50 ms per query
- Added per-call cost and latency tracking, per-user rate limiting, prompt-injection safeguards and retries; grew the test suite to 153 tests

**AI Developer Intern · NTT DATA** · *Mar – Jun 2026*  
Multi-agent orchestration service (Python, FastAPI) that classifies, routes and resolves incidents; domain-segmented RAG over ~1,000 internal documents (time to find the right procedure: ~15 min → under 2 min); JIRA integration and an Elastic observability agent, deployed with Docker Compose and Nginx.

**Education** · BSc in Data Science & AI, Universidad Alfonso X el Sabio (UAX), 2022–2026 · thesis graded 9/10

---

### Tech I work with

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" />
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img alt="Google Cloud" src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

**LLMs & agents:** Google ADK · Vertex AI · Gemini · LangGraph · LangChain · Multi-agent orchestration · RAG (hybrid search) · MCP · Evaluation (pass@k, recall@k) · Claude API · OpenAI API
**Backend & MLOps:** Python · FastAPI · Docker / Compose · Nginx · GitHub Actions · pytest · Playwright · uv · Elastic · JIRA · GCP · Azure · AWS
**ML & deep learning:** PyTorch · TensorFlow · Transformers · WGAN-GP · LSTMs · scikit-learn · XGBoost · K-Means / KNN

---

### Things I've built

#### ⚽ [PitchIQ](https://github.com/nicotimoneda/pitchiq) · *LLM agent with verified figures*
An AI scouting analyst that writes the pre-match report a coach reads, and **can't invent a number**. Python turns StatsBomb events into ~85 facts per team; the LLM (Claude) cites them by key, the code inserts the values, and a **LangGraph** verifier sends back any draft with an unknown key or a hand-typed figure. **977/977 figures backed by the data** in the published reports, and goals match Understat on 1,621/1,621 matches. The honest part: a 7B local model had every number rejected but still claimed Leverkusen got relegated. Checks catch numbers, not claims, so the app always shows the draft next to the report.
`LangGraph` · `Claude` · `FastAPI` · `Playwright` · `StatsBomb`

<a href="https://github.com/nicotimoneda/pitchiq"><img src="https://raw.githubusercontent.com/nicotimoneda/pitchiq/main/assets/app/en_report.png" width="720" alt="PitchIQ: AI scouting report for Bayer Leverkusen 2023/24 with every figure verified"/></a>

#### 🎓 [TFG_MultiAgente](https://github.com/nicotimoneda/TFG_MultiAgente) · *Final-year thesis (9/10)*
Controlled experiment on whether **multi-agent LLM pipelines** actually beat a single model at code generation. 1,476 runs on HumanEval, paired McNemar tests, full cost accounting. Finding: the single-model baseline wins, **80% vs 58% pass@1 at 1/40th of the token cost**. The hard part isn't the agents; it's having the rigour to report that they didn't help.
`LangGraph` · `Ollama` · `Statistical testing` · `Python`

#### ⚖️ boe-mcp · *MCP server for Spanish legislation*
MCP server with 6 tools over the official BOE/BORME open-data APIs (~13,000 consolidated laws), so any MCP-compatible agent can query Spanish legislation in real time.
`MCP` · `Python` · `REST APIs`

#### 🧪 [SyntheticMarket-GAN](https://github.com/nicotimoneda/SyntheticMarket-GAN) · *Generative time series · CI'd package*
**WGAN-GP** for synthetic AAPL price windows, refactored from notebook into an installable, tested package (pytest + ruff + GitHub Actions). PCA/t-SNE show strong real/synthetic overlap, but the honest headline, written up [on Substack](https://nicotimoneda.substack.com/p/wgan-gp-on-aapl-when-pca-looks-fine), is that **step-to-step volatility comes out 4× too high**, a failure mode PCA and t-SNE silently miss.
`PyTorch` · `WGAN-GP` · `pytest` · `GitHub Actions`

#### 🤖 [Travel Planner AI](https://github.com/nicotimoneda/travel-planner-ai) · *Multi-agent system*
Two specialised agents on a **LangGraph** state machine: a low-temperature *Explorer* doing live web research, a *Planner* turning it into day-by-day itineraries with budgets, and conditional error routing between them so a failed search never becomes a hallucinated plan. **Gemini 2.0 Flash** + Streamlit.
`LangGraph` · `Gemini` · `Streamlit` · `Python`

#### ⚽ [Player Similarity Finder](https://github.com/nicotimoneda/PlayerSimilarityFinder) · *Sports analytics app*
Unsupervised scouting tool over **2,700+ players** from Europe's Big 5 leagues. K-Means tactical profiles + a KNN similarity engine with explainable scores: query Lamine Yamal, get Wirtz, Olise and Barcola with radar-chart evidence.
`scikit-learn` · `K-Means` · `KNN` · `Streamlit`

#### 📊 [Customer Churn Prediction](https://github.com/nicotimoneda/Customer-Churn-Prediction) · *Honest benchmark*
Four classifiers on imbalanced Telco churn data, and the simple model won: **Logistic Regression beats tuned XGBoost on recall (0.572 vs 0.505)** with 25 fewer missed churners. Model choice driven by the business cost of false negatives, not leaderboard accuracy.
`scikit-learn` · `XGBoost` · `GridSearchCV`

---

### 📊 GitHub stats

<div align="center">

<a href="https://github.com/nicotimoneda">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=nicotimoneda&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nicotimoneda&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" />
</a>

</div>

---

### Certifications

- ✅ **Introduction to Generative AI** · Google Cloud Skills Boost
- ✅ **Introduction to Large Language Models** · DeepLearning.AI
- ✅ **Elements of AI** · University of Helsinki
- 🔄 **IBM AI Engineering** & **Microsoft Azure AI** · *in progress*

---

### 📫 Reach me

- 📧 [nicotimoneda@gmail.com](mailto:nicotimoneda@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/nicolas-timoneda-martinez)
- 📍 Madrid / Talavera de la Reina, Spain
- 🌐 🇪🇸 Spanish (native) · 🇬🇧 English (C1) · 🇫🇷 French (B2)

---

<div align="center">
  <sub>"Build the boring infrastructure that lets the interesting things ship."</sub>
</div>
