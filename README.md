# Nicolás Timoneda

**AI Agent Engineer.** I build LLM agents that leave the demo and run inside real companies.

At NTT DATA I took a multi-agent support assistant in production and cut its fixed per-call LLM overhead by **98.6%** while making retrieval **4.8× more accurate**. Today I'm a Mid AI Engineer at **Capitole**, building agentic systems on Google Cloud with **Google ADK, Gemini and Vertex AI** for a client in the banking sector.

[LinkedIn](https://www.linkedin.com/in/nicolas-timoneda-martinez) · [Substack](https://nicotimoneda.substack.com) · [nicotimoneda@gmail.com](mailto:nicotimoneda@gmail.com) · Madrid, Spain

---

### About me

I like the unglamorous part of AI engineering: the orchestrator that routes a request to the right agent, the retrieval that finds the one document that matters, the guardrails that stop a prompt injection, the prompt that shrinks from 11,000 tokens to 158. That's where agents stop being impressive and start being useful.

I finished my BSc in Data Science & AI at UAX in 2026 and have been shipping LLM systems for enterprise clients since. Outside the terminal I play football in the Spanish regional leagues, which is why some of my side projects end up on a pitch.

🔎 Open to **AI / ML Engineer** roles: remote from Spain, or relocating within Europe.

---

### Now

- 🏦 **Capitole**: agentic AI for banking on Google Cloud (ADK · Gemini · Vertex AI)
- 📚 Working through Stanford's LLM lectures (CME295, CS336, CS25) in my spare time

---

### Shipped in production

**Multi-agent RAG support assistant · NTT DATA** (2026)
- **98.6%** less fixed overhead per LLM call (~11,000 → 158 tokens), up to **27%** lower latency, **~80%** fewer input tokens per query
- Retrieval accuracy **4.8×** better (recall@6 15% → 72.5%) with hybrid full-text + semantic search at ~50 ms
- Per-call cost and latency tracking, per-user rate limiting, prompt-injection safeguards, retries, 153 automated tests

**Incident orchestration service · NTT DATA** (2026)
- Python + FastAPI service that classifies, routes and resolves incidents across business domains
- Domain-segmented RAG over ~1,000 internal docs: finding the right procedure went from **~15 min to under 2 min**
- Live JIRA integration (~20 real incidents/week) and an observability agent on Elastic, deployed with Docker Compose + Nginx

---

### Things I've built

| | |
|---|---|
| ⚖️ **boe-mcp** | MCP server that lets any AI agent query Spanish legislation in real time: 6 tools over the official BOE/BORME APIs (~13,000 consolidated laws). Published as a product. |
| 🧾 **[PitchIQ](https://github.com/nicotimoneda/pitchiq)** | An LLM agent that can't make up a number. The model cites facts by key, code inserts the values and a LangGraph verifier rejects any figure it can't trace: **977/977** published figures backed by data. Built on football data, but it's the same pattern you need for any report a client will act on. |
| 🎓 **[TFG_MultiAgente](https://github.com/nicotimoneda/TFG_MultiAgente)** | My thesis (9/10): 1,476 runs pitting a 5-role LangGraph agent team against a single model on HumanEval. The single model won, 80% vs 58% pass@1 at 1/40th of the cost. Knowing when *not* to add agents is part of the job. |
| 🧪 **[SyntheticMarket-GAN](https://github.com/nicotimoneda/SyntheticMarket-GAN)** | WGAN-GP for synthetic stock price series, packaged and CI-tested. [Write-up on Substack](https://nicotimoneda.substack.com/p/wgan-gp-on-aapl-when-pca-looks-fine). |
| 🤖 **[Travel Planner AI](https://github.com/nicotimoneda/travel-planner-ai)** | Two Gemini agents on a LangGraph state machine (research + planning) with error routing, so a failed search never turns into a hallucinated itinerary. |

<a href="https://github.com/nicotimoneda/pitchiq"><img src="https://raw.githubusercontent.com/nicotimoneda/pitchiq/main/assets/app/en_report.png" width="640" alt="PitchIQ report where every figure is traced back to the data"/></a>

---

### How I build

1. **Start with one model and one prompt.** Add agents only when the simple version fails and you can say why.
2. **Tokens are money and latency is UX.** Every call gets measured; the cheapest call is the one you remove.
3. **The model writes, the code decides.** Facts, numbers and permissions live in code, not in the prompt.

---

### Stack

**Agents & LLMs** · Google ADK · Vertex AI · Gemini · LangGraph · LangChain · MCP · RAG / hybrid search · Claude & OpenAI APIs  
**Backend** · Python · FastAPI · Docker · Nginx · GitHub Actions · pytest · Elastic · GCP · Azure · AWS  
**ML** · PyTorch · TensorFlow · Transformers · scikit-learn · XGBoost

<sub>🇪🇸 Spanish (native) · 🇬🇧 English (C1) · 🇫🇷 French (B2)</sub>
