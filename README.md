# Empathetic AI Chatbot

**Project Idea**

Empathetic AI Chatbot is a supportive mental health assistant designed to provide a safe space for reflection and companionship.

It listens empathetically, responds in **English & Arabic**, and retrieves information from trusted online mental health resources.

The system is built using **Retrieval-Augmented Generation (RAG)**:

* Resources are stored in a JSON file (links to websites & PDFs).
* The backend scrapes web pages / extracts text from PDFs → builds a searchable **vector database** with embeddings.
* When a user asks a question, the chatbot retrieves relevant info, processes it with a **Large Language Model (LLM)**, and responds compassionately.
* Supports **Arabic ↔ English translation** for bilingual conversations.
* A **Streamlit frontend** provides an easy-to-use chat interface with session history.

⚠️ **Disclaimer:** This chatbot is for educational purposes only.
It is **not a licensed therapist** and should not be used for diagnosis or crisis support.

---

## Tools & Technologies

### Backend (FastAPI)

* **FastAPI** → API backend
* **LangChain** → Conversational Retrieval Chain (RAG)
* **Groq LLM** (`llama3-70b-8192`) → Main language model
* **HuggingFace Sentence Transformers** → Embeddings for semantic search
* **ChromaDB** → Vector database for document storage
* **BeautifulSoup4** → Web scraping
* **pdfplumber** → Extracts text from PDFs
* **Transformers (Helsinki-NLP models)** → Translation (Arabic ↔ English)
* **langdetect** → Detects input language

### Frontend (Streamlit)

* **Streamlit** → Chat UI with history
* **JSON-based storage** → Keeps past sessions

---

## Installation:
**install:**
fastapi
uvicorn
pydantic
requests
beautifulsoup4
pdfplumber
langchain
langchain-community
langchain-groq
chromadb
sentence-transformers
transformers
langdetect
streamlit

**Set Environment Variables**
Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_api_key
LANGCHAIN_API_KEY=your_langchain_api_key
```

---

## Running the Project

1. **Start Backend (FastAPI)**

```bash
uvicorn health:app --reload --port 8000
```

2. **Start Frontend (Streamlit)**

```bash
streamlit run frontend.py
```
---

## Data Source

`mental_health_resources.json` contains trusted resources (titles, descriptions, categories, and links).

* The backend **scrapes web pages & extracts PDFs**
* Cleans the text
* Stores it in **ChromaDB** for retrieval

---



