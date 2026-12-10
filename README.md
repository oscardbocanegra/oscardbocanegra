# Oscar David Bocanegra Capera

**Machine Learning Engineer · Data Engineer**  
Bogotá, Colombia · Open to hybrid roles in Bogotá and remote opportunities

**[Professional experience](#professional-experience)** · **[Independent projects](#independent-projects)** · **[Public projects](#public-projects)** · **[GitHub activity](#github-activity)** · **[Portfolio](https://oscardbocanegra.github.io/)** · **[LinkedIn](https://www.linkedin.com/in/oscardavidbocanegracapera/)**

I build and validate financial data pipelines, automate document processing, and deploy ML inference services in the cloud. I’m currently pursuing a Master’s degree in Artificial Intelligence at UNIR.

## Professional experience

### Inetum · BBVA project | 2026–present

I validate the data used to forecast cash needs for bank branches and ATMs, tracing mismatches between source tables and final outputs with Python, PySpark, SQL, and AWS EMR. I also configure Google Cloud Document AI processors for document classification and OCR extraction, review extracted fields, and map them to downstream metadata.

### ShapYA | 2024–2026

I built a multimodal pipeline with Gemini and Vertex AI to generate descriptions from images and deployed inference microservices with FastAPI, Docker, and Cloud Run. I implemented request validation, rate limiting, and access control.

## Independent projects

### Inversiones · Portfolio Simulator

**Built independently · Private repository**

A full-stack simulator for comparing investment portfolios across three risk profiles in the Colombian and U.S. markets. It analyzes stocks and ETFs and adjusts the simulated allocation to a budget in COP.

<details>
<summary><b>Explore the portfolio simulation</b></summary>

- Compares scenarios using metrics such as Sharpe ratio, Sortino ratio, and maximum drawdown.
- Uses correlation to filter similar positions and accounts for whole-share affordability before redistributing the budget.
- Built with Python, FastAPI, JavaScript, and Chart.js.

</details>

### Personal Finance App · Gentleman Wealth Tracker

**Built independently · Private repository**

A local-first application for tracking accounts in COP and USD, transfers, cash balances, investments, and monthly reports.

<details>
<summary><b>Explore the app architecture</b></summary>

- Built with React, TypeScript, and Vite on the frontend, with FastAPI and SQLite on the backend.
- Separates real and test profiles into distinct local databases.
- Includes a read-only copilot using a local Ollama model to answer questions about the recorded data.

</details>

## Public projects

### RAG Assistant

An assistant that answers questions about public institutional content and cites the sources it retrieves. Built as a technical assessment with FastAPI, Qdrant, Ollama, and Streamlit.

[Browse the code and setup guide](https://github.com/oscardbocanegra/bbva-rag-assistant)

<details>
<summary><b>Explore the RAG architecture</b></summary>

```mermaid
flowchart TB
    documents[Public documents] --> preparation[Text chunks and embeddings]
    preparation --> index[(Qdrant)]
    interface[Streamlit] --> api[FastAPI]
    api --> index
    index --> model[Ollama]
    model --> response[Answer with sources]
    api --> storage[(PostgreSQL)]
```

Qdrant retrieves relevant passages. Ollama uses them to generate the answer, while PostgreSQL stores conversations and metrics.

</details>

### EDA Library

A Python utility for checking the shape, data types, missing values, duplicates, and memory usage of pandas DataFrames.

[View the code and usage guide](https://github.com/oscardbocanegra/projects/tree/main/python-projects/eda-library)

<details>
<summary><b>See a Python example</b></summary>

```python
from libreria_eda import analyze_data

results = analyze_data(df)
print(results["Column-wise Missing Values"])
```

</details>

## Technical stack

| Data engineering | Applied ML and AI | APIs and cloud |
| --- | --- | --- |
| Python · PySpark · SQL · AWS EMR | Document AI · Gemini · Vertex AI · Qdrant | FastAPI · Docker · Cloud Run · PostgreSQL |

## Education

- **Master’s in Artificial Intelligence · UNIR** — 2026–2027, in progress. Current academic work includes natural language processing.
- **Computer Engineering · UNIR** — 2022–2026.
- **Graduate training in Business Data Analytics · UNIR** — 2025.

## GitHub activity

[![Public GitHub activity: 9 public repositories, 7 stars received, and a breakdown by main language.](assets/github-activity.svg)](https://github.com/oscardbocanegra?tab=repositories)

*Snapshot from December 10, 2026. The chart counts repositories by main language.*
