# 🧠 DualModel Q&A Chatbot — OpenAI & Ollama

This repository contains simple Generative AI Applications, showcasing how to create Q&A chatbots using **different Large Language Models (LLMs)**.  
You can explore both versions independently — one powered by **OpenAI** and one powered by **Ollama**.

---

## 📂 Repository Structure
```
.
├── 1.1-openai/ # Q&A Chatbot using OpenAI models
├── 1.2-ollama/ # Q&A Chatbot using Ollama local models
├── .gitignore
├── requirements.txt # Python dependencies for both apps
└── README.md
```

---

### 1️⃣ `1.1-openai` — Q&A Chatbot with OpenAI Models
- Uses **LangChain** + **OpenAI** to build an interactive **Question-Answering chatbot**.
- Allows uploading documents (PDF) and asking context-aware questions.
- Handles chat history to keep conversations coherent.
- Streamlit interface for a clean and easy-to-use UI.

**Main files:**
- `1.1.1-GettingStarted.ipynb` — Intro & quick setup.
- `1.1.2-Simpleapp.ipynb` — Step-by-step notebook showing how to build the app.
- `app.py` — Final Streamlit application to deploy.

Run locally:
```bash
cd 1.1-openai
pip install -r ../requirements.txt
streamlit run app.py
```

### 2️⃣ 1.2-ollama — Q&A Chatbot with Ollama Models

- Similar app but uses Ollama to run models locally instead of cloud APIs.
- Demonstrates how to work with local LLMs in LangChain.
- Great for private or offline use cases.

Run locally:
```bash
cd 1.2-ollama
pip install -r ../requirements.txt
streamlit run app.py
```

---

## ⚡ Key Features

- End-to-End Q&A app using LangChain retrievers + embeddings
- Handles chat history for better context retention
- Works with both OpenAI cloud models & local Ollama models
- Built with Streamlit for a simple interactive UI

---

## 🛠️ Tech Stack

- Python 3.8+
- LangChain
- Streamlit
- OpenAI API / Ollama
- FAISS / Chroma Vector DB (optional for RAG)
