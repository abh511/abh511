<h1 align="center">Abhishek Bhosale</h1>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Software+Engineering;Backend+Systems+%26+API+Infrastructure;Applied+AI+%26+LLM+Engineering" alt="Software Engineering · Backend Systems · Applied AI"/>
</p>
<p align="center">Building reliable software, intelligent applications and measurable AI systems.</p>
<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-bhosale-6b0760292/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:abhishekbhosale0511@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/abh511?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"/></a>
</p>

## About me

Final-year Computer Engineering student (Honours in Data Science) at NMIET, SPPU. I build backend services and AI applications with an emphasis on correctness, reproducible experiments, automated testing and maintainable architecture.

<p align="center">
  <img src="https://img.shields.io/badge/Pune-India-334155?style=flat-square" alt="Pune, India"/>
  <img src="https://img.shields.io/badge/Graduation-2027-2563EB?style=flat-square" alt="Graduation 2027"/>
  <img src="https://img.shields.io/badge/Open_to-Internships-16A34A?style=flat-square" alt="Open to internships"/>
</p>

| Backend & software engineering | AI & machine learning |
| :--- | :--- |
| Python, TypeScript, REST APIs | RAG, LLM applications, text-to-SQL |
| PostgreSQL, Redis, concurrency | Hybrid retrieval and reranking |
| Durable queues, idempotency, caching | KV-cache quantization and evaluation |
| Integration tests, Docker, CI | Forecasting and anomaly detection |

## Engineering in numbers

<table>
<tr>
<td align="center"><h2>100</h2>Concurrent buyers tested<br/><sub>SeatSure · zero duplicate seats</sub></td>
<td align="center"><h2>5.5×</h2>Search query speedup<br/><sub>SeatSure · 50K events</sub></td>
<td align="center"><h2>300</h2>Jobs processed once in test<br/><sub>Kharcha · 3 workers</sub></td>
<td align="center"><h2>1,126</h2>PDF pages indexed<br/><sub>AwarePDF · ~5 min</sub></td>
</tr>
</table>

## Featured projects

### Backend & infrastructure

### [SeatSure](https://github.com/abh511/SeatSure) — Concurrent ticket booking platform

![Tests](https://img.shields.io/badge/tests-108-16A34A?style=flat-square) ![API](https://img.shields.io/badge/REST_endpoints-40-2563EB?style=flat-square)

Full-stack event booking with live seat selection, ten-minute holds and Razorpay test-mode payments.

- Atomic Redis Lua holds, PostgreSQL row locks and unique constraints prevent double booking.
- 100 concurrent buyers competing for one seat produced exactly one confirmed booking, even in a test bypassing Redis.
- Composite and trigram indexes reduced the main search query from 5.627 ms to 1.019 ms on 50,000 seeded events.
- Idempotent payment webhooks, BullMQ background jobs, rotating refresh tokens and OpenAPI contracts.

`TypeScript` `Express` `PostgreSQL` `Redis` `Prisma` `BullMQ` `React` `Docker`

[Measured results](https://github.com/abh511/SeatSure/blob/main/docs/RESULTS.md)

### [Conduit](https://github.com/abh511/conduit) — Self-hosted LLM gateway

![Status](https://img.shields.io/badge/status-in_development-EA580C?style=flat-square) ![Tests](https://img.shields.io/badge/phase_2_tests-63-2563EB?style=flat-square) ![Coverage](https://img.shields.io/badge/phase_2_coverage-99%25-16A34A?style=flat-square)

OpenAI-compatible API gateway designed to unify multiple model providers behind one endpoint.

- Async provider adapters, model routing, standardized errors and structured request logging.
- Separate liveness/readiness checks, async database pools and isolated migrations.
- Phase 2 verified SDK compatibility against a mock provider; real Groq/OpenRouter calls were not yet verified in the progress record.
- Authentication, rate limiting, caching, failover and cost tracking are part of the broader gateway design.

`Python` `FastAPI` `httpx` `PostgreSQL` `Redis` `SQLAlchemy` `Alembic` `pytest`

[Development progress](https://github.com/abh511/conduit/blob/main/PROGRESS.md)

### [Kharcha](https://github.com/abh511/Kharcha) — Automated UPI expense tracking

![Tests](https://img.shields.io/badge/tests-38-16A34A?style=flat-square) ![Queue](https://img.shields.io/badge/concurrency_test-300_jobs-2563EB?style=flat-square)

Turns bank SMS messages into categorized transactions, budgets and spending insights.

- Transactional outbox and durable PostgreSQL queue using SKIP LOCKED, leases and heartbeats.
- Crash recovery, exponential-backoff retries, dead-letter replay and LISTEN/NOTIFY.
- Idempotent ingestion and UPI-reference deduplication; a test processed 300 jobs once across three workers.
- Android SMS forwarding, React PWA and bank-statement import.

`TypeScript` `Node.js` `Fastify` `PostgreSQL` `React` `Kotlin` `Docker`

<details>
<summary>View dashboard</summary>

<img src="https://raw.githubusercontent.com/abh511/Kharcha/main/docs/desktop-overview.png" alt="Kharcha dashboard" width="90%"/>

</details>

### AI engineering & research

### [AdaptiveKV](https://github.com/abh511/AdaptiveKV-Prototype) — LLM inference research prototype

![Tests](https://img.shields.io/badge/verified_tests-71-16A34A?style=flat-square) ![Precision](https://img.shields.io/badge/KV_cache-INT8%20%7C%20INT4%20%7C%20INT2-9333EA?style=flat-square)

Explores attention-guided mixed-precision KV-cache storage to reduce stored cache bytes.

- EMA-based token importance, fixed precision quotas and packed integer storage.
- Per-channel key quantization and per-token value quantization.
- Evaluates perplexity, KL divergence, token agreement and retrieval against FP16 baselines.
- Reports limitations explicitly: current PyTorch prototype is slower than FP16 and does not reduce peak VRAM.

`Python` `PyTorch` `Transformers` `CUDA` `pytest`

[Research report](https://github.com/abh511/AdaptiveKV-Prototype/blob/main/results/PAPER_REPORT.md) · [Verification record](https://github.com/abh511/AdaptiveKV-Prototype/blob/main/results/VERIFICATION.md)

### [AwarePDF](https://github.com/abh511/AwarePDF) — Multimodal document intelligence

![Pages](https://img.shields.io/badge/pages_indexed-1126-2563EB?style=flat-square) ![Latency](https://img.shields.io/badge/answer_time-5--8s-9333EA?style=flat-square)

RAG study assistant for large engineering textbooks, with clickable page citations, searchable diagrams and study tools.

- Docling layout-aware ingestion, section-aware chunking and resumable indexing.
- Dense retrieval + BM25, reciprocal rank fusion and cross-encoder reranking.
- Background vision-model descriptions make diagrams searchable.
- Documented benchmark: 1,126 pages indexed in approximately five minutes.

`Python` `FastAPI` `Docling` `ChromaDB` `BM25` `Groq` `Docker`

### [AskDB](https://github.com/abh511/askDB) — Safe natural-language database querying

![Evaluation](https://img.shields.io/badge/eval_questions-100-2563EB?style=flat-square) ![Status](https://img.shields.io/badge/accuracy_results-pending-EA580C?style=flat-square)

Converts business questions into PostgreSQL queries, tables, charts and short answers over nine Olist tables and approximately 100K orders.

- Schema retrieval, few-shot selection and error-feedback retries.
- SQLGlot validation, read-only role, five-second timeout and 500-row limit.
- Hand-checked evaluation dataset with three difficulty tiers and leakage checks.
- MLflow experiment tracking; execution-accuracy results are not yet published in the repository.

`Python` `FastAPI` `PostgreSQL` `LangChain` `ChromaDB` `SQLGlot` `MLflow`

## More projects

| Project | What it demonstrates |
| :--- | :--- |
| [Housekeeping Butler](https://github.com/abh511/Housekeeping-butler) | Hotel workflow automation, validated LLM JSON outputs, human review, idempotent booking events; FastAPI + Vue |
| [EnviroWatch AI](https://github.com/abh511/EAI) | Environmental risk forecasting, anomaly detection and interactive dashboards using simulated sensor data |
| [IEEE-CIS Fraud Detection](https://github.com/abh511/IEEE-Fraud-detection) | Temporal validation, feature engineering, XGBoost/LightGBM and cost-sensitive thresholds |
| [Customer Segmentation](https://github.com/abh511/Customer_Segmentation) | KMeans segmentation, churn prediction, SHAP and Streamlit |
| [Sales Forecasting](https://github.com/abh511/Sales-Forecasting) | Retail sales forecasting on the Superstore dataset |

## Technical stack

| Area | Technologies |
| :--- | :--- |
| Languages | Python · TypeScript · JavaScript · SQL · Kotlin · C++ · Java |
| Backend | FastAPI · Node.js · Express · Fastify · SQLAlchemy · Prisma · Alembic · SQLModel |
| Data & infrastructure | PostgreSQL · Redis · SQLite · Supabase · ChromaDB · BullMQ |
| AI & ML | PyTorch · Transformers · LangChain · sentence-transformers · Docling · scikit-learn · XGBoost · MLflow |
| Frontend | React · Vue · Vite · Tailwind CSS · Streamlit |
| Engineering tools | Docker · Git · GitHub Actions · Linux · pytest · Jest · Vitest · Testcontainers |

## Education & activities

**B.E. Computer Engineering (Honours in Data Science)** · NMIET, SPPU · 2023–2027

AI & Data Science — Drishti CPS, IIT Indore · Python — Kaggle · SQL — Intellipaat

Technical Club assistant and bootcamp mentor for junior students.

## GitHub activity

<p align="center">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=abh511&theme=github-dark&hide_border=true&area=true" alt="Contribution activity"/>
</p>

---

<p align="center"><b>Open to Software Engineering, Backend Engineering and Applied AI internships.</b></p>
<p align="center">Build. Test. Measure. Improve.</p>
