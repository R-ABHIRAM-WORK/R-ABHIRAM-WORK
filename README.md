# R Abhiram

**AI / ML Engineer** · Bengaluru, India  
B.E. Computer Science & Engineering (VTU, 2026) · Ex-AI/ML Developer Intern @ Festiva Moments

I work across the ML and AI engineering stack — from **LLM pretraining, quantization, and evaluation pipelines** to **grounded tool-calling agents** and **production serverless web platforms**.

[LinkedIn](https://www.linkedin.com/in/abhiram-r-a23b5431a) · [IEEE Xplore Publication](https://ieeexplore.ieee.org/document/11451133/) · [Email](mailto:abhiram.r.anusha@gmail.com)

---

### Featured Repositories

| Project | What It Does | Stack |
| :--- | :--- | :--- |
| **[recipe-box-chatbot](https://github.com/R-ABHIRAM-WORK/recipe-box-chatbot)** | Zero-dependency multi-turn grounded AI agent over **124.6K recipes / 1.29M parsed ingredients** with 5 deterministic SQL/Python tools, hard dietary constraints, multi-provider LLM fallback, and a live evaluation suite. | Python (stdlib), SQLite, FTS5, OpenAI-compatible Tool Calling |
| **[100-app-api-integration-field-study](https://github.com/R-ABHIRAM-WORK/100-app-api-integration-field-study)** ([Live Report](https://r-abhiram-work.github.io/100-app-api-integration-field-study/)) | Evidence-bound AI research agent & deterministic ranking pipeline across 100 apps (418 verified excerpts, 29 automated tests, reproducible static report). | Python, LLM Research Pipelines, Pytest, GitHub Pages |
| **[code-agent](https://github.com/R-ABHIRAM-WORK/code-agent)** | CLI coding agent powered by Gemini with filesystem CRUD, chunked file reading, Git workflows, linting/formatting, and interactive code execution. | Python, Google Gemini API, CLI Tooling, Pytest |
| **[Trading-Bot](https://github.com/R-ABHIRAM-WORK/Trading-Bot)** | Binance USDT-M Futures Testnet bot with CLI + Streamlit dashboard, exchange symbol-filter validation, sanitized logging, and automated tests. | Python, Streamlit, REST APIs, Pytest |

---

### Research, Model Development & Production Highlights

* **Published Research (IEEE ICECIT 2025):** *"Compression and Fine-Tuning of Large Language Models"* ([IEEE Xplore](https://ieeexplore.ieee.org/document/11451133/)) — benchmarked **Qwen2.5-14B-Instruct** across BitsAndBytes NF4, HQQ (3/4-bit), AWQ, pruning, and QLoRA on 4 GPUs (T4 to RTX 4090), achieving **75% size reduction** and **57–76 tok/s** with <=2% accuracy drop across GSM8K, HumanEval, MBPP, and StereoSet.
* **LLM Pretraining & Evaluation:** Designed and ran iso-FLOP pretraining ablations, multi-session BF16 training pipelines with memory-efficient cross-entropy (**2.86x lower VRAM**) and resumable Parquet streaming, exact speculative decoding benchmarks (**2.05x speedup**), and `lm-eval` diagnostics (`<bos>` attention-sink fix). *(Model cards & benchmarks available on request / via resume.)*
* **Production Web Platform — [ICS](https://ics.weekly-satisfaction-api.workers.dev):** Multi-company serverless customer satisfaction platform deployed on **Cloudflare Workers, D1 (SQLite), and Durable Objects** with scrypt auth, Turnstile bot protection, DPDP privacy controls, RBAC, **67 automated tests**, and load testing on 52K reviews / 260K records.
* **Industry Experience — Festiva Moments (AI-ML Developer Intern, Bengaluru):** Built **QuoteMaster AI** (vendor pricing estimator + TF-IDF/FAISS quote retrieval + Streamlit dashboard) and fine-tuned DistilBERT for text classification.

---

### Core Stack

* **LLM Training & Optimization:** PyTorch · Hugging Face Transformers · FlexAttention · `torch.compile` · QLoRA · Quantization (NF4 / HQQ / AWQ) · `lm-eval`
* **Applied AI & ML:** Tool-Calling Agents · RAG · FAISS · Scikit-learn · XGBoost · LightGBM · Pandas · NumPy
* **Backend & Cloud:** Python · JavaScript · SQL (SQLite / FTS5) · C/C++ · Cloudflare Workers · D1 · Durable Objects · Node.js · FastAPI · Streamlit · Pytest · Linux

---

*Open to **AI/ML Engineer, Research Engineer, or Applied AI** roles & internships (Bengaluru or Remote). Reach out at [abhiram.r.anusha@gmail.com](mailto:abhiram.r.anusha@gmail.com).*
