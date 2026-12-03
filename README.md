# Hi, I'm Marvin 👋

I'm transitioning from **Shopware 6 web development** (PHP/JavaScript) into **Data Science & AI**, and recently graduated from WBS Coding School's Data Science & AI Bootcamp (Nov 2025 – Nov 2026). My focus is on **LLMs, Generative AI, and RAG systems**, with a secondary interest in computer vision.

- 🤖 Currently building the **Shopware Datasheet Agent** — an AI agent that extracts product attributes from manufacturer datasheets and writes them into Shopware 6
- 🎓 Completed **RoadVision AI** — my WBS graduation project, a traffic-sign analysis system combining computer vision (YOLO) with an LLM-powered reporting chatbot
- 🔍 Actively looking for an internship in the Paderborn / OWL region, ideally with strong data science mentoring
- 🛠️ Background in Shopware 6 plugin & theme development, now applying that engineering experience to AI-powered applications
- 📫 Reach me here on GitHub — happy to connect

---

## 🧰 Tech Stack

**Languages**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**AI / ML**
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Anthropic](https://img.shields.io/badge/-Anthropic%20Claude-D97757?style=flat&logoColor=white)
LlamaIndex · LangChain · ChromaDB · OpenCV

**Frameworks & Infra**
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)

**Data & Visualization**
Pandas · NumPy · SQLAlchemy · Matplotlib · Seaborn · Tableau · BigQuery · Looker Studio

---

## 🚀 Featured Projects

### [Shopware Datasheet Agent](https://github.com/MarvinAtorf/shopware-datasheet-agent)
AI agent that reads supplier datasheets (PDF), extracts the technical product data and writes it as custom fields into Shopware 6. Every value comes with a quote from the PDF as evidence, and a human accepts, rejects or edits each field directly in the Shopware Administration (Shopware App, admin modal) before anything is written. Categories are defined as schema files, so a new category needs no new code. Model choice is backed by an eval pipeline with a reviewed gold set: Claude Haiku 5.5 matched Sonnet 5.5 on field accuracy at about 1/18 of the cost, compared against three EU-hosted open-weight models on accuracy, latency and real cost per datasheet.
`Python` `FastAPI` `HTMX` `Shopware App System` `LLM Data Extraction` `Evals` `Docker`

### [roadvision_copilot](https://github.com/MarvinAtorf/roadvision_copilot) — WBS Graduation Project
Traffic-sign analysis system combining a computer-vision pipeline (YOLO, 43 GTSDB classes) with an LLM chatbot backend for German road-sign (StVO) lookups and report generation.
`FastAPI` `Streamlit` `Docker Compose` `LlamaIndex` `ChromaDB` `Claude Haiku/Sonnet`

### [cv-chatbot](.)
A standalone RAG chatbot that analyzes uploaded CVs, with hierarchical chunking, auto-merging retrieval, and cross-encoder reranking for accurate document Q&A.
`LlamaIndex` `Claude Sonnet` `Ragas evaluation` `Streamlit`

### [Shopware AI Chatbot](.)
RAG-enabled sales assistant for a Shopware 6 shop, combining product knowledge retrieval with RFM/UMAP/HDBSCAN customer segmentation for personalized recommendations.
`FastAPI` `Claude Haiku/Sonnet` `ChromaDB` `Streamlit`

### [Lawn Health Analyzer](https://github.com/MarvinAtorf/lawn-health-analyzer)
Analyzes drone footage to assess lawn health using a U-Net CNN for grass segmentation combined with HSV color analysis and local weather data.
`PyTorch` `OpenCV` `Streamlit` `ReportLab`

### [WM 2026 Tournament Simulator](https://github.com/MarvinAtorf/wm2026-tournament-simulator)
Simulates the full World Cup 2026 knockout bracket using a Dixon-Coles model and Monte Carlo simulation, including an "AI vs. betting market" ROI comparison.
`Streamlit` `Monte Carlo` `Odds API`

### [WM 2026 Match Predictor](https://github.com/MarvinAtorf/wm2026-predictor)
Predicts World Cup 2026 match outcomes using an XGBoost classifier and a Poisson regression + Monte Carlo model, with SHAP explainability.
`XGBoost` `SHAP` `Streamlit`


---

## 🎓 Certifications

- WBS Coding School — *Data Science & AI* Graduation Certificate (Nov 2026)
- IBM — *Generative AI-Powered Applications with Python* (Oct 2025)
- Scikit-learn Associate Practitioner

---

<sub>Some project repos are private or link placeholders — ask me for a walkthrough!</sub>