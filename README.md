# 🧠 Simple RAG Application with LLaMA on Groq

This project demonstrates a **Retrieval-Augmented Generation (RAG)** pipeline built using **LangChain**, **FAISS**, and **LLaMA (via Groq API)** — all in a simple, lightweight setup.  
You can load a PDF, embed its text, and query it intelligently using the **LLaMA 3.3 70B** model from Groq.

---

## 🚀 Features

- 📝 Load and process PDF documents  
- 🔍 Split and embed text using `HuggingFaceEmbeddings`  
- 🧠 Store embeddings with `FAISS`  
- 💬 Query your data using **LLaMA 3.3 70B (Groq)**  
- ☁️ Built and tested in **Google Colab**, deployable anywhere  

---

## 🧰 Tech Stack

| Component | Library / Tool |
|------------|----------------|
| **LLM** | LLaMA 3.3 (via Groq API) |
| **Framework** | LangChain |
| **Embeddings** | SentenceTransformers |
| **Vector Store** | FAISS |
| **Data Source** | PDF Documents |
| **Runtime** | Python 3.10+ |

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/[Tharindu-Pathum]/simple-rag-llama-groq.git
cd simple-rag-llama-groq
