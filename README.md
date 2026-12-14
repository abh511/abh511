<h1 align="center">Abhishek Bhosale</h1>

<h3 align="center">
Python Backend Engineering • Generative AI • Applied AI
</h3>

<p align="center">
  Building reliable backend systems, intelligent applications,
  and retrieval-augmented AI solutions.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-bhosale-6b0760292/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:abhishekbhosale0511@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/abh511?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

---

## About Me

I'm a final-year Computer Engineering student with Honours in
Data Science at Savitribai Phule Pune University, interested in
building reliable software systems and practical AI applications.

My work focuses on Python backend development, REST APIs,
database architecture, retrieval-augmented generation (RAG),
LLM-powered applications, and machine learning systems.

I approach projects with an engineering mindset, emphasizing
modular architecture, automated testing, reproducibility,
performance evaluation, and maintainability.

```python
abhishek = {
    "location": "Pune, India",
    "education": "B.E. Computer Engineering (Hons. Data Science)",
    "university": "Savitribai Phule Pune University",
    "graduation": "June 2027",
    "cgpa": 8.57,
    "interests": [
        "Backend Engineering",
        "Generative AI",
        "Applied AI",
        "Machine Learning",
        "Database Systems"
    ],
    "currently_building": [
        "RESTful Backend Services",
        "LLM-powered Applications",
        "RAG Pipelines",
        "Text-to-SQL Systems"
    ],
    "development_environment": "Linux (Ubuntu)",
    "open_to_work": True
}
```

---

## Featured Projects

### 01. Conduit — Python Backend Engineering

![Coverage](https://img.shields.io/badge/Test_Coverage-99%25-success?style=flat-square)
![Tests](https://img.shields.io/badge/Automated_Tests-63-blue?style=flat-square)
![Language](https://img.shields.io/badge/Language-Python-3776AB?style=flat-square)

A backend engineering project focused on building maintainable,
testable, and reliable API-driven software.

**Engineering Highlights**

- Modular backend architecture with separation of concerns.
- RESTful API development and database integration.
- Automated testing with 63 tests and 99% test coverage.
- Emphasis on code quality, reliability, and maintainability.

**Engineering Focus**

`Backend Development` `REST APIs` `Database Integration`
`Automated Testing` `Software Architecture`

---

### 02. [AskDB](https://github.com/abh511/askDB) — Natural Language to SQL

![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)
![Evaluation](https://img.shields.io/badge/Evaluation-100_Questions-blue?style=flat-square)
![Safety](https://img.shields.io/badge/Safety_Layers-4-success?style=flat-square)
![Database](https://img.shields.io/badge/Database-9_Tables_|_100K_Orders-informational?style=flat-square)

An LLM-powered text-to-SQL system that enables users to query
relational databases using natural language and receive SQL
queries, structured results, visualizations, and explanations.

**Engineering Highlights**

- Schema retrieval and dynamic few-shot example selection
  for context-aware SQL generation.
- PostgreSQL e-commerce database containing nine relational
  tables and approximately 100,000 orders.
- Four-layer SQL safety architecture using SQLGlot validation,
  read-only database access, query timeouts, and row limits.
- Five-second query timeout and a maximum 500-row result limit.
- Evaluation dataset of 100 manually verified questions
  across three difficulty levels.
- Evaluation isolation to prevent few-shot data leakage.
- Deterministic Python components for non-generation operations.

<details>
<summary><b>System Architecture</b></summary>

```mermaid
flowchart TD
    A[User Question] --> B[Schema Retrieval]
    B --> C[Few-shot Example Selection]
    C --> D[LLM SQL Generation]
    D --> E{SQL Safety Validation}
    E -->|Valid| F[Read-only PostgreSQL]
    E -->|Rejected| G[Query Correction]
    G --> D
    F --> H[Result Processing]
    H --> I[Table and Visualization]
    H --> J[Natural Language Answer]
```

</details>

**Tech Stack**

`Python` `FastAPI` `PostgreSQL` `LangChain` `Groq`
`ChromaDB` `SQLGlot` `MLflow` `Docker`

---

### 03. [AwarePDF](https://github.com/abh511/AwarePDF) — Hybrid RAG System

![Indexing](https://img.shields.io/badge/Pages_Indexed-1%2C126-blueviolet?style=flat-square)
![Processing](https://img.shields.io/badge/Indexing_Time-~5_Minutes-success?style=flat-square)
![Latency](https://img.shields.io/badge/Response_Time-5--8_Seconds-blue?style=flat-square)
![Citations](https://img.shields.io/badge/Source_Citations-Enabled-success?style=flat-square)

A retrieval-augmented generation system designed for
large engineering textbooks and technical documents,
supporting contextual question answering, source citations,
diagram retrieval, and structured summarization.

**Engineering Highlights**

- Hybrid retrieval combining dense vector search and
  BM25 lexical retrieval.
- Reciprocal Rank Fusion (RRF) for combining retrieval results.
- Cross-encoder reranking for improved contextual relevance.
- Layout-aware document processing using Docling.
- Preservation of page numbers, section metadata, and
  structured table information.
- Background diagram captioning using a vision model.
- File-hash-based resumable document processing.
- Indexed 1,126 pages in approximately five minutes,
  with observed response times of five to eight seconds.

<details>
<summary><b>System Architecture</b></summary>

```mermaid
flowchart TD
    A[PDF Document] --> B[Docling Processing]
    B --> C[Layout-aware Chunking]
    C --> D[Vector Index]
    C --> E[BM25 Index]

    Q[User Question] --> F[Dense Retrieval]
    Q --> G[Sparse Retrieval]

    D --> F
    E --> G

    F --> H[Reciprocal Rank Fusion]
    G --> H
    H --> I[Cross-Encoder Reranking]
    I --> J[Context Construction]
    J --> K[LLM Generation]
    K --> L[Answer with Source Citations]
```

</details>

**Tech Stack**

`Python` `FastAPI` `Docling` `ChromaDB` `BM25`
`Sentence Transformers` `Groq` `Docker`

---

### 04. [EnviroWatch AI](https://github.com/abh511/EAI) — Environmental Intelligence Platform

![Accuracy](https://img.shields.io/badge/Balanced_Accuracy-91%25-success?style=flat-square)
![Baseline](https://img.shields.io/badge/Baseline-80%25-blue?style=flat-square)
![Recall](https://img.shields.io/badge/High_Risk_Recall-98%25-success?style=flat-square)
![Tests](https://img.shields.io/badge/Automated_Tests-25-blue?style=flat-square)

A full-stack machine learning platform for environmental
risk monitoring, anomaly detection, forecasting, and
location-based decision support.

**Engineering Highlights**

- Monitors seven environmental indicators across 20
  locations in Pune and Mumbai.
- Random Forest and XGBoost ensemble for environmental
  risk prediction.
- Achieved 91% balanced accuracy against an 80% baseline
  using a temporal split of simulated sensor data.
- Detected 98% of high-risk periods in the evaluation.
- Hybrid anomaly detection using physical-limit rules
  and Isolation Forest.
- Interactive risk visualization, site-suitability
  assessment, and scenario simulation.
- PostgreSQL persistence with database migrations,
  seeding scripts, and CSV fallback.

**Tech Stack**

`Python` `FastAPI` `React` `Scikit-learn`
`XGBoost` `PostgreSQL` `Supabase` `pytest`

---

## Technical Skills

### Programming Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
</p>

### Backend Engineering & Databases

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Alembic-333333?style=for-the-badge" />
  <img src="https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge" />
</p>

### Generative AI & LLM Engineering

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
</p>

- Retrieval-Augmented Generation (RAG)
- Dense and Sparse Retrieval
- Hybrid Search and Reciprocal Rank Fusion
- Cross-Encoder Reranking
- Text-to-SQL Systems
- Prompt Engineering
- LLM Evaluation
- Vector Databases and Embeddings

### Machine Learning & Data Science

<p>
  <img src="https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" />
</p>

- Supervised and Unsupervised Learning
- Time-Series Forecasting
- Anomaly Detection
- Feature Engineering
- Model Evaluation and Experiment Tracking

### DevOps, Testing & Developer Tools

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
</p>

- Unit and Integration Testing
- Test Coverage
- Continuous Integration
- Containerization
- Version Control
- Database Migrations

---

## Engineering Interests

| Domain | Areas of Interest |
|---|---|
| Backend Engineering | REST APIs, caching, database design, scalable services |
| Generative AI | RAG, LLM applications, AI agents, retrieval optimization |
| Applied AI | Intelligent automation, NLP, text-to-SQL |
| Machine Learning | Forecasting, anomaly detection, model evaluation |
| Software Engineering | System design, testing, CI/CD, clean architecture |
| Data Engineering | SQL optimization, data pipelines, data processing |

---

## Education

**Bachelor of Engineering — Computer Engineering**

Honours in Data Science

Nutan Maharashtra Institute of Engineering and Technology (NMIET)

Savitribai Phule Pune University (SPPU)

**2023 – 2027 | CGPA: 8.57/10**

---

## Certifications

- **AI & Data Science** — Drishti CPS, IIT Indore
- **Python** — Kaggle
- **SQL** — Intellipaat

---

## Leadership & Activities

- **Technical Assistant — Technical Club, NMIET**
- **Bootcamp Mentor** — Mentored 100+ junior students
  in programming and problem-solving.
- Participated in technical events, collaborative
  projects, and hackathons.

---

## Currently Working On

- Improving backend architecture and API reliability.
- Evaluating and optimizing text-to-SQL pipelines.
- Improving retrieval quality in RAG applications.
- Strengthening system design and data structures.
- Deploying projects and improving technical documentation.
- Exploring scalable AI-powered software systems.

---

## Open to Opportunities

I am currently open to internships and entry-level
opportunities in:

- Python Backend Development
- Software Engineering
- Generative AI Engineering
- Applied AI Engineering
- LLM Engineering
- Machine Learning Engineering

Interested in opportunities involving real-world
engineering challenges, intelligent software systems,
and scalable backend infrastructure.

---

<p align="center">
  <b>Build. Test. Evaluate. Improve.</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-bhosale-6b0760292/">LinkedIn</a>
  •
  <a href="mailto:abhishekbhosale0511@gmail.com">Email</a>
  •
  <a href="https://github.com/abh511?tab=repositories">Projects</a>
</p>
