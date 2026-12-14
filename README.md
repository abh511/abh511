<!-- ==================== HEADER ==================== -->

<h1 align="center">Abhishek Bhosale</h1>

<p align="center">
  <a href="https://github.com/abh511">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=23&pause=1000&color=58A6FF&center=true&vCenter=true&width=750&lines=Python+Backend+Engineering;Generative+AI+%26+LLM+Engineering;Machine+Learning+%26+Applied+AI;Building+Reliable+and+Intelligent+Systems" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  Building at the intersection of Software Engineering,
  Artificial Intelligence and Data.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-bhosale-6b0760292/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:abhishekbhosale0511@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/abh511?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

---

<!-- ==================== ABOUT ME ==================== -->

## 👨‍💻 About Me

I'm a final-year Computer Engineering student with Honours
in Data Science at Savitribai Phule Pune University.

I enjoy building reliable backend systems, intelligent AI
applications and data-driven software. My work emphasizes
**modular architecture, automated testing, performance
evaluation and maintainability.**

<p align="center">
  <img src="https://img.shields.io/badge/Graduation-2027-2563EB?style=flat-square&logo=googlescholar&logoColor=white"/>
  <img src="https://img.shields.io/badge/CGPA-8.57%2F10-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Location-Pune%2C_India-EA580C?style=flat-square"/>
  <img src="https://img.shields.io/badge/Ubuntu-Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white"/>
</p>

<table>
<tr>
<td width="50%" valign="top">

### 🎓 Education

- B.E. Computer Engineering
- Honours in Data Science
- NMIET, SPPU
- Class of 2027
- CGPA: 8.57/10

</td>
<td width="50%" valign="top">

### 💻 Engineering Focus

- Python Backend Development
- Generative AI & LLM Engineering
- Retrieval-Augmented Generation
- Machine Learning & Applied AI
- Database & API Architecture

</td>
</tr>
</table>

### ⚡ What I Do

<table>
<tr>
<td width="50%" valign="top">

**🔧 Backend Engineering**

REST APIs, database architecture, caching,
database migrations and automated testing.

</td>
<td width="50%" valign="top">

**🧠 Generative AI**

RAG pipelines, LLM agents, hybrid retrieval,
cross-encoder reranking and evaluation.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📊 Machine Learning**

Predictive modelling, time-series forecasting,
anomaly detection and model evaluation.

</td>
<td width="50%" valign="top">

**⚙️ Software Engineering**

Modular architecture, containerization,
CI/CD and maintainable software systems.

</td>
</tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Available_for-Internships_%26_Entry_Level_Roles-16A34A?style=for-the-badge"/>
</p>

---

<!-- ==================== FEATURED PROJECTS ==================== -->

## 🚀 Featured Projects

### 01. Conduit — Python Backend Engineering

<p>
  <img src="https://img.shields.io/badge/Test_Coverage-99%25-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Automated_Tests-63-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Architecture-Modular-9333EA?style=flat-square"/>
</p>

A backend engineering project focused on building reliable,
maintainable and testable API-driven software.

**Key Engineering Highlights**

- Modular backend architecture with separation of concerns.
- RESTful API development and database integration.
- 63 automated tests with 99% test coverage.
- Emphasis on software reliability, maintainability
  and engineering best practices.

**Engineering Focus**

`Backend Development` `REST APIs` `Database Integration`
`Automated Testing` `Software Architecture`

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
</p>

---

### 02. [AskDB](https://github.com/abh511/askDB) — Natural Language to SQL

<p>
  <img src="https://img.shields.io/badge/Status-In_Development-EA580C?style=flat-square"/>
  <img src="https://img.shields.io/badge/Evaluation-100_Questions-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Safety_Layers-4-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Database-9_Tables_|_100K_Orders-9333EA?style=flat-square"/>
</p>

An LLM-powered text-to-SQL system that enables users to
interact with relational databases using natural language
and receive SQL queries, structured results, visualizations
and explanations.

**Key Engineering Highlights**

- Schema retrieval and dynamic few-shot example selection
  for context-aware SQL generation.
- PostgreSQL e-commerce database containing nine relational
  tables and approximately 100,000 orders.
- Four-layer SQL safety architecture using SQLGlot validation,
  read-only database access, query timeouts and row limits.
- Five-second query timeout and a maximum 500-row result limit.
- Evaluation dataset containing 100 manually verified questions
  across three difficulty levels.
- Evaluation isolation to prevent few-shot data leakage.
- Deterministic Python components for non-generation operations.

<details>
<summary><b>📐 View System Architecture</b></summary>

<br/>

```mermaid
flowchart TD
    A[User Question] --> B[Schema Retrieval]
    B --> C[Few-shot Example Selection]
    C --> D[LLM SQL Generation]
    D --> E{SQL Safety Validation}
    E -->|Valid| F[(Read-only PostgreSQL)]
    E -->|Rejected| G[Query Correction]
    G --> D
    F -->|Execution Error| G
    F -->|Success| H[Result Processing]
    H --> I[Table and Visualization]
    H --> J[Natural Language Answer]
```

</details>

**Tech Stack**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square"/>
  <img src="https://img.shields.io/badge/SQLGlot-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

---

### 03. [AwarePDF](https://github.com/abh511/AwarePDF) — Hybrid RAG System

<p>
  <img src="https://img.shields.io/badge/Pages_Indexed-1%2C126-9333EA?style=flat-square"/>
  <img src="https://img.shields.io/badge/Indexing_Time-~5_Minutes-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Response_Time-5--8_Seconds-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Source_Citations-Enabled-16A34A?style=flat-square"/>
</p>

A retrieval-augmented generation system designed for large
engineering textbooks and technical documents, supporting
contextual question answering, source citations, diagram
retrieval and structured summarization.

**Key Engineering Highlights**

- Hybrid retrieval combining dense vector search and
  BM25 lexical retrieval.
- Reciprocal Rank Fusion (RRF) for combining retrieval results.
- Cross-encoder reranking for improved contextual relevance.
- Layout-aware document processing using Docling.
- Preservation of page numbers, section metadata and
  structured table information.
- Background diagram captioning using a vision model.
- File-hash-based resumable document processing.
- Indexed 1,126 pages in approximately five minutes,
  with observed response times of five to eight seconds.

<details>
<summary><b>📐 View System Architecture</b></summary>

<br/>

```mermaid
flowchart TD
    A[PDF Document] --> B[Docling Processing]
    B --> C[Layout-aware Chunking]
    C --> D[(Vector Index)]
    C --> E[(BM25 Index)]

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

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docling-6E40C9?style=flat-square"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square"/>
  <img src="https://img.shields.io/badge/BM25-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=flat-square"/>
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

---

### 04. [EnviroWatch AI](https://github.com/abh511/EAI) — Environmental Intelligence Platform

<p>
  <img src="https://img.shields.io/badge/Balanced_Accuracy-91%25-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Baseline-80%25-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/High_Risk_Recall-98%25-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Automated_Tests-25-9333EA?style=flat-square"/>
</p>

A full-stack machine learning platform for environmental
risk monitoring, anomaly detection, forecasting and
location-based decision support.

**Key Engineering Highlights**

- Monitors seven environmental indicators across 20 locations
  in Pune and Mumbai.
- Random Forest and XGBoost ensemble for environmental
  risk prediction.
- Achieved 91% balanced accuracy against an 80% baseline
  using a temporal split of simulated sensor data.
- Detected 98% of high-risk periods in the evaluation.
- Hybrid anomaly detection using physical-limit rules
  and Isolation Forest.
- Interactive risk visualization, site-suitability
  assessment and scenario simulation.
- PostgreSQL persistence with migrations, seeding scripts
  and CSV fallback.

<details>
<summary><b>📐 View System Architecture</b></summary>

<br/>

```mermaid
flowchart TD
    A[Environmental Sensor Data] --> B[Data Validation]
    B --> C[Feature Engineering]
    C --> D[Random Forest]
    C --> E[XGBoost]
    D --> F[Ensemble Prediction]
    E --> F
    B --> G[Anomaly Detection]
    F --> H[FastAPI Backend]
    G --> H
    H --> I[(PostgreSQL)]
    H --> J[React Dashboard]
    J --> K[Risk Map and Forecasts]
```

</details>

**Tech Stack**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=flat-square"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
</p>

---

<!-- ==================== TECH STACK ==================== -->

## 🛠️ Technical Arsenal

<table>
<tr>
<td valign="top" width="50%">

### 💻 Programming Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
</p>

</td>
<td valign="top" width="50%">

### ⚙️ Backend Engineering

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Alembic-333333?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/REST_API-005571?style=for-the-badge"/>
</p>

</td>
</tr>

<tr>
<td valign="top" width="50%">

### 🗄️ Databases & Storage

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=for-the-badge"/>
</p>

</td>
<td valign="top" width="50%">

### 🧠 Generative AI & LLMs

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/Docling-6E40C9?style=for-the-badge"/>
</p>

</td>
</tr>

<tr>
<td valign="top" width="50%">

### 📊 Machine Learning & Data

<p>
  <img src="https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white"/>
</p>

</td>
<td valign="top" width="50%">

### 🐳 DevOps & Testing

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
</p>

</td>
</tr>

<tr>
<td valign="top" width="50%">

### 🌐 Frontend & Visualization

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
</p>

</td>
<td valign="top" width="50%">

### 🧰 Development Environment

<p>
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"/>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

</td>
</tr>
</table>

---

<!-- ==================== ENGINEERING EXPERTISE ==================== -->

## 🔬 Engineering Expertise

| Domain | Technical Focus |
|:---|:---|
| **Backend Engineering** | REST APIs, caching, database design, ORM, migrations |
| **Generative AI** | RAG, LLM agents, prompt engineering, text-to-SQL |
| **Information Retrieval** | Dense retrieval, BM25, hybrid search, RRF, reranking |
| **Machine Learning** | Classification, regression, forecasting, anomaly detection |
| **Software Engineering** | Modular architecture, automated testing, CI/CD |
| **Data Engineering** | SQL, data pipelines, data processing, relational databases |
| **AI Evaluation** | Baseline comparison, evaluation datasets, experiment tracking |

---

<!-- ==================== PROJECT METRICS ==================== -->

## 📈 Engineering in Numbers

<table>
<tr>
<td align="center" width="25%">

<h2>99%</h2>

Conduit Test Coverage

</td>
<td align="center" width="25%">

<h2>1,126</h2>

PDF Pages Indexed

</td>
<td align="center" width="25%">

<h2>91%</h2>

ML Balanced Accuracy

</td>
<td align="center" width="25%">

<h2>100</h2>

Text-to-SQL Evaluation Questions

</td>
</tr>
<tr>
<td align="center" width="25%">

<h2>63</h2>

Conduit Automated Tests

</td>
<td align="center" width="25%">

<h2>4</h2>

SQL Safety Layers

</td>
<td align="center" width="25%">

<h2>98%</h2>

High-Risk Recall

</td>
<td align="center" width="25%">

<h2>100+</h2>

Students Mentored

</td>
</tr>
</table>

<sub>
Metrics are project-specific. EnviroWatch AI model results
are based on simulated sensor data.
</sub>

---

<!-- ==================== CERTIFICATIONS ==================== -->

## 🎓 Education, Certifications & Leadership

<table>
<tr>
<td valign="top" width="50%">

### 📜 Certifications

- **AI & Data Science**  
  Drishti CPS, IIT Indore

- **Python**  
  Kaggle

- **SQL**  
  Intellipaat

</td>
<td valign="top" width="50%">

### 🤝 Leadership & Activities

- **Technical Assistant**  
  Technical Club, NMIET

- **Bootcamp Mentor**  
  Mentored 100+ junior students in
  programming and problem-solving.

- **Technical Events & Hackathons**  
  Collaborative development and
  engineering problem-solving.

</td>
</tr>
</table>

---

<!-- ==================== CURRENT FOCUS ==================== -->

## 🎯 Currently Working On

- Building reliable and maintainable Python backend systems.
- Evaluating and optimizing text-to-SQL pipelines.
- Improving retrieval quality in RAG applications.
- Strengthening data structures, algorithms and system design.
- Improving project deployment and technical documentation.
- Exploring scalable AI-powered software architectures.

---

<!-- ==================== OPPORTUNITIES ==================== -->

## 💼 Open to Opportunities

I'm interested in internships and entry-level engineering
opportunities where I can contribute to real-world software
and AI systems while continuing to grow as an engineer.

<p align="center">
  <img src="https://img.shields.io/badge/Software_Engineering-181717?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python_Backend-3776AB?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Generative_AI-6E40C9?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Applied_AI-009688?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LLM_Engineering-2563EB?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Machine_Learning-F7931E?style=for-the-badge"/>
</p>

---

<!-- ==================== GITHUB ACTIVITY ==================== -->

## 📊 GitHub Activity

<p align="center">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=abh511&theme=github-dark&hide_border=true&area=true&custom_title=Contribution%20Activity" alt="GitHub Activity Graph"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=abh511&theme=github-dark-blue&hide_border=true" alt="GitHub Contribution Streak"/>
</p>

---

<!-- ==================== CONTACT ==================== -->

## 📬 Let's Connect

I'm always interested in discussing software engineering,
artificial intelligence, interesting projects and
collaboration opportunities.

<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-bhosale-6b0760292/">
    <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:abhishekbhosale0511@gmail.com">
    <img src="https://img.shields.io/badge/Send_an_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <b>Build. Test. Evaluate. Improve.</b>
</p>

<p align="center">
  <i>Engineering reliable software and intelligent systems.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=abh511&label=Profile%20Views&color=2563EB&style=flat-square" alt="Profile Views"/>
</p>
