# Hi, I'm Matt 👋

**AI Engineer who takes ML systems from research to production — LLM apps, agentic systems and a fine-tuned VLM.**

I'm CTO & Co-Owner at [Street Garms](https://streetgarms.com), a UK vintage clothing retailer, and Founder at [Nomadic Digital](https://www.nomadicdigital.co.uk/), an AI Strategy, Engineering and Marketing agency.

I build and ship the AI systems behind both businesses including a fine-tuned vision-language model, agentic workflows and the MLOps stack underneath them. Recently I achieved a Distinction in a Level 7 AI Data Specialist course (master's equivalent).

## 🔨 What I've built

**[street-garms-vlm-classification](https://github.com/matthall8/street-garms-vlm-classification)** — a controlled three-model comparison (zero-shot CLIP vs fine-tuned EfficientNet vs fine-tuned Florence-2; winner at **75.8% macro-F1**, statistically significant), taken from research prototype to a production serverless GPU service with confidence-based abstention derived from beam-search log-probabilities. Projected **£9,500/year saved** for the business.

**[street-garms-listing-tool](https://github.com/matthall8/street-garms-listing-tool)** — reads the product code from photos of Stone Island and C.P. Company garment labels, the first step of a resale listing. Designed so a confident wrong answer can't get through unnoticed: a vision LLM only transcribes (an unreadable character becomes `?`, never a guess), a deterministic parser decodes the code, and a catalogue lookup resolves it. Every OCR correction is recorded and sent for human review. Passed a held-out acceptance gate fixed before the run (**24 of 27 labels correct against an 80% bar**). Of 12,829 synthetic misreads, **none was corrected to the wrong garment**. Built with Claude Code under enforced guardrails: a project rules file, a reviewer subagent, privacy hooks and CI. Now going into a staff trial.

**[aeo-intelligence-agent](https://github.com/NomadicDigital/aeo-intelligence-agent)** — a multi-agent system that audits businesses' AI-search visibility from a URL, running through four agents (research, technical audit, LLM-as-judge visibility testing and report generation). Live and in use for lead generation at Nomadic Digital.

**[street-garms-price-forecasting](https://github.com/matthall8/street-garms-price-forecasting)** — end-to-end price prediction for one-of-a-kind resale items, trained on ~8,000 sales unified from four marketplaces. **10.5% median error** against a 29.7% naive baseline, using time-based evaluation with explicit leakage handling, conformal confidence intervals and an abstention path for items with too few comparable sales.

**[ml_from_scratch](https://github.com/matthall8/ml_from_scratch)** — deep learning from first principles in NumPy: attention, tokenisation and Transformer training, plus CNNs and MLPs. Because using LLMs is easier when you understand how they're built underneath.

## 🧰 Stack

**Languages:** Python · TypeScript · SQL

**AI Engineering:** PyTorch · Hugging Face Transformers & Hub · VLM fine-tuning (Florence-2) · LangGraph · LangChain · Pydantic AI · Claude Code · LLM APIs (Anthropic, OpenAI) · prompt engineering · LLM evals · Pydantic

**Serving & MLOps:** RunPod Serverless · Docker · GitHub Actions CI · Weights & Biases · GCP (Cloud Run, Cloud SQL, Cloud Storage, IAP, Cloud Logging & Monitoring, Secret Manager) · FastAPI · Flask · Streamlit

**Web:** React · Vite · Tailwind CSS · OpenAPI-generated TypeScript types

**Data:** PostgresSQL · Pandas · NumPy · scikit-learn · Jupyter Notebooks

**Testing & tooling:** pytest · Vitest · uv · Ruff · Pyright

## 📫 Elsewhere

[LinkedIn](https://www.linkedin.com/in/matthall-ai) · [nomadicdigital.co.uk](https://www.nomadicdigital.co.uk/) · matt@nomadicdigital.co.uk
