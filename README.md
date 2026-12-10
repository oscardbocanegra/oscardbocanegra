# Oscar David Bocanegra Capera

**Machine Learning Engineer · Data Engineer**  
Bogotá, Colombia · Open to hybrid roles in Bogotá and remote opportunities

**[Explore my projects](#selected-projects)** · **[Technical stack](#technical-stack)** · **[Portfolio](https://oscardbocanegra.github.io/)** · **[LinkedIn](https://www.linkedin.com/in/oscardavidbocanegracapera/)**

I build and validate financial data pipelines, automate document processing, and deploy ML inference services in the cloud. I’m currently pursuing a Master’s degree in Artificial Intelligence at UNIR.

## Selected projects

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

<details>
<summary><b>See how I use these tools at work</b></summary>

- **Inetum · BBVA project** — I validate data for branch and ATM cash forecasting with Python, PySpark, SQL, and AWS EMR. I also configure Google Cloud Document AI for document classification and extraction.
- **ShapYA** — I built a multimodal pipeline with Gemini and Vertex AI and deployed inference services with FastAPI, Docker, and Cloud Run.

</details>
