# 🚀 RAGDoc AI – Intelligent Document Q&A System

> *Ask your documents, get intelligent answers.*

---

## 📌 Overview

**RAGDoc AI** is an AI-powered **Retrieval-Augmented Generation (RAG)** system that enables users to perform **question answering over documents**. It leverages **LangChain**, **Ollama (LLaMA3)**, and vector databases like **FAISS** and **Chroma** to retrieve relevant context and generate accurate responses.

---

## 🧠 Features

* 📄 Load data from multiple sources:

  * Text files (`.txt`)
  * PDF documents (`.pdf`)
  * Web pages (URLs)
* ✂️ Smart text chunking using `RecursiveCharacterTextSplitter`
* 🔎 Semantic search using:

  * FAISS (fast similarity search)
  * Chroma (vector database)
* 🤖 Local LLM support via **LLaMA3 (Ollama)**
* 🧩 Custom prompt engineering with `ChatPromptTemplate`
* 🔗 End-to-end RAG pipeline using LangChain (LCEL)

---

## 🏗️ Tech Stack

* Python
* LangChain
* Ollama (LLaMA3)
* FAISS
* ChromaDB
* BeautifulSoup (bs4)

---

## ⚙️ How It Works

1. **Data Ingestion**

   * Load documents from TXT, PDF, or web sources

2. **Text Splitting**

   * Break large documents into smaller chunks

3. **Embedding Generation**

   * Convert text into vector embeddings using Ollama

4. **Vector Storage**

   * Store embeddings in FAISS or Chroma

5. **Retrieval**

   * Perform similarity search to fetch relevant chunks

6. **Generation (RAG)**

   * Pass retrieved context to LLM to generate accurate answers

---

## 📂 Project Structure

```
ragdoc-ai/
│── main.py              # Main script
│── speech.txt           # Sample text data
│── attention.pdf        # Sample PDF
│── requirements.txt     # Dependencies
│── README.md
```

---

## 🔧 Installation

```bash
# Clone the repository
git clone https://github.com/AyushGup11/ragdoc-ai.git

# Navigate to project folder
cd ragdoc-ai

# Create virtual environment
python -m venv venv

# Activate environment
venv\Scripts\activate      # Windows
source venv/bin/activate   # Linux/Mac

# Install dependencies
pip install -r requirements.txt
```

---

## 📦 Requirements

```
langchain
langchain-community
langchain-core
langchain-text-splitters
faiss-cpu
chromadb
bs4
ollama
```

---

## ▶️ Usage

```bash
python main.py
```

### Example Query

```
What is this document about?
```

---

## 📊 Example Output

* Retrieves relevant document chunks
* Generates context-aware answer using LLaMA3

---

## 🧩 What is RAG?

Retrieval-Augmented Generation (RAG) improves LLM responses by:

1. Retrieving relevant data from documents
2. Providing it as context to the model
3. Generating accurate and grounded answers

---

## 🚀 Future Improvements

* Add Streamlit UI for chatbot interface
* Support multiple file uploads
* Deploy on cloud (Streamlit / HuggingFace)
* Add conversation memory
* Improve retrieval accuracy

---

## 👨‍💻 Author

Ayush Gupta

