# 📄 InsightDoc — RAG-Based Document Q&A System

InsightDoc is a local, privacy-first document question-answering system built with Retrieval-Augmented Generation (RAG). It lets you ask natural language questions over your own PDF documents and get accurate, context-grounded answers — all without sending your data to any external API.

---

## 🚀 Features

- 📂 **Batch PDF ingestion** — scans and processes an entire folder of PDFs automatically
- 🧹 **Text cleaning pipeline** — normalizes whitespace, removes non-printable characters, and prepares text for NLP
- ✂️ **Sentence-aware chunking** — splits documents into meaningful chunks using NLTK sentence tokenization
- 🔍 **TF-IDF retrieval** — converts chunks into vectors and finds the most relevant ones using cosine similarity
- 🤖 **Local LLM answering** — passes retrieved context to a locally running LLM via [Ollama](https://ollama.com) (default: `qwen:1.8b`)
- 💾 **Persistent index** — saves the TF-IDF vectorizer and chunk matrix to disk so you don't re-index every time
- 🖥️ **Streamlit UI** — clean web interface with adjustable settings (top-k, similarity threshold, model name)

---

## 🏗️ Architecture

```
PDFs
 └─► Text Extraction (PyPDF2)
      └─► Text Cleaning
           └─► Sentence-Based Chunking (NLTK)
                └─► TF-IDF Vectorization (scikit-learn)
                     └─► Cosine Similarity Search
                          └─► Context Assembly
                               └─► Prompt Construction
                                    └─► LLM Answer (Ollama)
```

---

## 📁 Project Structure

```
InsightDoc/
├── build_index.py      # Ingest PDFs, build and save TF-IDF index
├── rag_engine.py       # Core RAG logic: load index, retrieve, build context, generate answer
├── app.py              # Streamlit web UI
├── main.py             # CLI-based interactive Q&A loop
├── clean_code.py       # Standalone text cleaning utilities
├── data/
│   └── pdfs/           # Place your PDF documents here
└── index_data/         # Auto-generated index files (created by build_index.py)
    ├── tfidf_vectorizer.pk1
    ├── tfidf_matrix.npz
    └── chunks.pk1
```

---

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/sumbprasad/InsightDoc.git
cd InsightDoc
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Minimum dependencies:**
> `streamlit`, `PyPDF2`, `scikit-learn`, `scipy`, `nltk`, `ollama`

### 4. Install and run Ollama

Download Ollama from [ollama.com](https://ollama.com), then pull a model:

```bash
ollama pull qwen:1.8b
```

> You can use any model Ollama supports. Update the model name in the UI sidebar or in `rag_engine.py`.

---

## 🔧 Usage

### Step 1 — Add your PDFs

Place your PDF files inside `InsightDoc/data/pdfs/`.

### Step 2 — Build the index

```bash
cd InsightDoc
python build_index.py
```

This scans all PDFs, chunks the text, fits a TF-IDF model, and saves the index to `index_data/`.

### Step 3 — Run the app

**Streamlit UI (recommended):**

```bash
streamlit run app.py
```

**CLI mode:**

```bash
python main.py
```

---

## 🖥️ Streamlit UI

| Setting | Description |
|---|---|
| **Number of chunks to retrieve** | How many top-matching chunks to pass to the LLM (default: 5) |
| **Minimum similarity threshold** | Filters out chunks below this cosine similarity score (default: 0.1) |
| **LLM Model Name** | Any model available in your local Ollama install (default: `qwen:1.8b`) |

---

## 🧠 How It Works

1. **Indexing** — Each PDF is read page by page, cleaned, and split into sentence-aware chunks of ~500 characters. All chunks are vectorized using TF-IDF and saved to disk.

2. **Retrieval** — When you ask a question, it is converted into a TF-IDF vector and compared against all chunk vectors using cosine similarity. The top-K most relevant chunks are selected.

3. **Generation** — The selected chunks are assembled into a context block and passed to a local LLM via Ollama with a strict grounding prompt. The LLM answers using only the provided context.

---

## 📌 Notes

- `index_data/` is auto-generated — do not commit it to version control (it's in `.gitignore`).
- `data/pdfs/` is also gitignored — add your own documents locally.
- The system uses **keyword-based TF-IDF retrieval**, not semantic embeddings. For semantic search, consider upgrading to `sentence-transformers` + FAISS.
- LLM temperature is set to `0.0` by default for factual, deterministic answers.

---

## 🛣️ Roadmap

- [ ] Semantic retrieval with `sentence-transformers` + FAISS
- [ ] DOCX and TXT file support
- [ ] Answer citation with chunk highlighting
- [ ] Hybrid search (TF-IDF + embeddings)
- [ ] Multi-document conversation history

---

## 👨‍💻 Author

Built as a learning project to understand RAG architecture from scratch — document ingestion, chunking, retrieval, context assembly, prompt engineering, and local LLM integration.