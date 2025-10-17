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

```bash
git clone https://github.com/Tharindu-Pathum/Simple-RAG-Application-with-LLaMA-on-Groq
cd simple-rag-llama-groq
pip install -r requirements.txt
```

Create a `.env` file with:
```
GROQ_API_KEY=your_api_key_here
```

> Get your API key at [https://console.groq.com](https://console.groq.com)

---

## 🧠 How to Run

**Option 1 – Notebook:**
```bash
jupyter notebook Simple_Rag_Application.ipynb
```

**Option 2 – Python Script:**
```bash
python app.py
```

---

## 📘 Example Usage

```text
Enter your query: What is this document about?
🧠 Answer: The document explains retrieval-augmented generation using Groq and LLaMA models.
```

---

## 🧩 Project Structure

```
simple-rag-llama-groq/
├── README.md
├── requirements.txt
├── app.py
├── .gitignore
└── Simple_Rag_Application.ipynb
```

## 🧠 Future Enhancements

- 🖥️ Streamlit web UI
- 📂 Support for multiple document formats (txt, docx)
- 🧾 Persistent FAISS storage
- 🧍 Add chat memory with conversational context
- ☁️ Optional cloud vector storage with ChromaDB or Pinecone

---

## 🪪 License

MIT License © 2025 <Your Name>
