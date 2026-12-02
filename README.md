<h1 align="center">Hi, I'm Arhaan Alam 👋</h1>

<p align="center">
  <b>Software Engineer Intern candidate</b><br>
  LLM agents · Semantic search · Python backends<br>
  B.Tech Mathematics &amp; Computing @ BCE Patna
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Software%20Engineering%20Internships-2ea44f?style=for-the-badge" alt="Open to internships">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arhaan07/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:arhaan77pro@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/arhaan77pro-cmyk/job-search"><img src="https://img.shields.io/badge/Featured%20Project-job--search-181717?style=for-the-badge&logo=github&logoColor=white" alt="job-search"></a>
</p>

---

## 👨‍💻 About me

First-year B.Tech student who likes building things that retrieve, rank and reason over data. I started in data analytics and moved into **LLM agents, search and backend engineering**. I measure my work with evals instead of guessing.

- 🔎 Built a hybrid search engine and a tool-calling agent, evaluated on 35 hand-labeled queries
- 🗄️ Designed a normalised SQL schema with per-user profiles
- 🧪 Care about reliability: validated outputs, retries and guardrails
- 🏆 2nd place, college ideathon pitching competition

---

## 🚀 Featured project: [job-search](https://github.com/arhaan77pro-cmyk/job-search)

Hybrid job retrieval over 4,000 LinkedIn postings, with an evaluation harness and a career agent on top.

```mermaid
flowchart LR
    Q[User query] --> B[BM25 keyword ranking]
    Q --> V[Embedding search]
    B --> F[Reciprocal rank fusion]
    V --> F
    F --> R[Top-k jobs]
    A[Career agent] -->|search_jobs| F
    A -->|mark_job, skill_gap, update_profile| D[(SQLite)]
```

**Results on 35 hand-labeled queries**

| Mode | MRR | Recall@10 | Precision@10 |
|---|---|---|---|
| BM25 | 0.861 | 0.540 | 0.711 |
| Embeddings | 0.874 | 0.615 | 0.763 |
| **Hybrid** | **0.900** | 0.602 | 0.760 |

- On descriptive queries like "protect company systems from hackers", BM25 fell to **0.37 Recall@10** versus **0.63** for embeddings.
- The agent once claimed to save a job without calling the tool. I fixed it with search-result grounding, id validation and a code-level guard.

`Python` `SQLite` `FastAPI` `sentence-transformers` `Pydantic` `Streamlit`

---

## 📂 More projects

| Project | What it does | Stack |
|---|---|---|
| [E-commerce Funnel Analysis](https://github.com/arhaan77pro-cmyk/ecommerce-funnel-analysis) | Found where users drop off across funnel stages; calculated conversion and drop-off rates to pinpoint the biggest bottlenecks | `SQL` `Python` `Excel` |
| [Credit Card Fraud Detection](https://github.com/arhaan77pro-cmyk/Credit-Card-Fraud-Detection-) | Cleaned imbalanced transaction data and built a classifier, evaluated with precision, recall and F1-score | `Python` `Pandas` `Scikit-learn` `Matplotlib` |

---

## 🛠️ Tech stack

**Languages and backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

**LLM, search and ML**

![Hugging Face](https://img.shields.io/badge/sentence--transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**Tools and analytics**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

**Concepts:** LLM tool calling · Structured outputs · Embeddings · Hybrid search · Reciprocal rank fusion · Retrieval evaluation (MRR, Recall@k) · Database schema design

---

## 🔭 What I'm working on next

- Cross-encoder reranking for vague queries
- Incremental indexing for a constantly changing jobs feed
- LLM-as-judge evals for agent replies

---

## 🎓 Education, experience and certifications

- **B.Tech, Mathematics and Computing**, BCE Patna (2026 - 2030, expected)
- **Deloitte Australia** Data Analytics Job Simulation (Forage): Excel analysis, Tableau dashboard, client presentation
- **Tata Group** Data Visualization Job Simulation (Forage): business questions to dashboards and stakeholder insights

---

## 📫 Get in touch

- 📧 arhaan77pro@gmail.com
- 💼 [linkedin.com/in/arhaan07](https://www.linkedin.com/in/arhaan07/)
- 📍 Patna, India

<p align="center">
  <i>Measure it, then improve it.</i>
</p>
