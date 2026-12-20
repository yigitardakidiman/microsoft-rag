# 🤖 Local RAG AI Assistant with Microsoft Foundry Local

**English** · [Türkçe](README.tr.md)

This project is a local question-answering assistant built with **Microsoft Foundry Local** and the **RAG (Retrieval-Augmented Generation)** pattern. It runs fully offline, with no internet connection.

It pulls information from your own documents (for example lecture notes, guides or FAQ documents in `.txt` or `.md` format) and uses AI models running on your device to produce accurate, cited answers without relying on cloud services.

---

## 📐 Architecture and Project Layout

All source code lives under the **`src/`** folder in a modular layout:

```
microsoft-rag/
├── 📄 README.md                 # Main project documentation
├── 📄 requirements.txt           # Required dependencies
├── 📁 src/                      # Source code folder
│   ├── ⚙️ foundry_client.py     # Foundry Local API client connection
│   ├── 🗄️ database.py           # SQLite database and metadata management
│   ├── 🔄 ingest.py             # Text chunking and vectorization
│   ├── 🔍 retrieval.py          # Vector search with cosine similarity (Threshold: 0.58)
│   ├── 🖥️ app.py                # Streamlit web interface
│   ├── 🖥️ main.py               # Terminal CLI interface
│   └── 🧪 test_rag.py           # Automated test and evaluation script
├── 📁 data/                     # Source .txt / .md documents for RAG
│   ├── 📄 genel_muzik_bilgileri.md
│   ├── 📄 kurs_notlari_ai.md
│   ├── 📄 teknik_kilavuz_muzik.md
│   ├── 📄 urun_sss_foundry.txt
│   └── 📄 yazilim_kilavuzu_python.txt
└── 🗄️ rag_database.db           # SQLite database created by ingest.py (not committed)
```

---

## 🛠️ Setup and Usage

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Start the Foundry Local Server
Start the Foundry local server and load the models:
```bash
foundry server start -p 64390
foundry model load qwen3-embedding-0.6b-generic-cpu:1
foundry model load qwen3-0.6b-generic-cpu:4
```

### 3. Process the Documents (Data Ingestion)
```bash
# To load the documents into the database:
python src/ingest.py --reset
```

### 4. Start the Assistant

#### Option A: Web Interface (Streamlit)
```bash
streamlit run src/app.py
```

#### Option B: Terminal CLI Interface
```bash
python src/main.py
```

### 5. Testing and Evaluation
```bash
python src/test_rag.py
```
