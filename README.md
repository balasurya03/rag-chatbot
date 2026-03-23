# 📌 RAG PDF Chatbot (FastAPI + ChromaDB + HuggingFace)

## 🚀 Overview

This project is a **Retrieval-Augmented Generation (RAG) chatbot** that answers user queries based on uploaded PDF documents.

Instead of relying only on pre-trained knowledge, the system retrieves relevant content from documents and generates accurate, context-aware responses.

---

## 🧠 Key Features

* 📄 Upload PDF documents dynamically
* 🔍 Semantic search using embeddings
* 🧠 Context-aware response generation
* ⚡ FastAPI-based backend APIs
* 🗂️ Vector database using ChromaDB
* 🤖 HuggingFace (Flan-T5) for answer generation

---

## ⚙️ Tech Stack

* **Backend:** FastAPI
* **Embeddings:** SentenceTransformers (`all-mpnet-base-v2`)
* **Vector Database:** ChromaDB
* **LLM:** HuggingFace (`google/flan-t5-base`)
* **Text Processing:** SpaCy
* **PDF Parsing:** PyPDF2

---

## 🏗️ System Architecture

1. User uploads PDF
2. Text is extracted and preprocessed
3. Text is split into chunks
4. Embeddings are generated
5. Stored in ChromaDB
6. User query → embedding
7. Relevant chunks retrieved
8. LLM generates final answer

---

## 📂 Project Structure

```
rag-chatbot/
│── backend/
│   ├── main.py
│   ├── chatbot_rag.py
│   ├── __init__.py
│
│── frontend/
│   ├── script.js
│   ├── style.css
│   ├── package.json
│
│── requirements.txt
│── README.md
│── .gitignore
```

---

## 🔗 API Endpoints

### 📤 Upload PDF

```
POST /upload_pdf
```

### ❓ Ask Question

```
GET /ask_rag?question=your_question
```

### 📚 Retrieve Context

```
GET /retrieve_context?question=your_question
```

---

## ▶️ Getting Started

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/rag-chatbot.git
cd rag-chatbot
```

---

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

---

### 3️⃣ Run the Application

```
uvicorn backend.main:app --reload
```

---

### 4️⃣ Access API Docs

```
http://127.0.0.1:8000/docs
```

---

## 📌 Example Usage

### Input

```
What is Artificial Intelligence?
```

### Output

```
Artificial Intelligence refers to...
```

---

## ⚡ How Retrieval Works

* Query is converted into embedding
* Compared with stored embeddings
* Top relevant chunks retrieved
* Threshold filtering applied
* Context passed to LLM for answer generation

---

## 🚀 Future Improvements

* Add Streamlit / React UI
* Integrate OpenAI / Gemini API
* Improve retrieval accuracy
* Add multi-document support
* Deploy on cloud (AWS / Render)

---

## 🛡️ Important Notes

* `.env` file is excluded for security
* `chroma_db/` is not uploaded (generated dynamically)
* Large files are ignored using `.gitignore`

---

## 👨‍💻 Author

**Bala Surya R**
AI & Data Science Student | Aspiring Data Analyst / AI Engineer

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
