
# 🧠 VaultRAG

> **Private. Offline. Open-Source. Secure.**  
> Local Retrieval-Augmented Generation (RAG) system using open-source LLMs—without sending your data to the cloud.

---

## ✨ Features

- 🔒 **Fully Offline**: No API keys, no external calls—your data stays private.
- 📄 **Multi-format File Support**: Ingest PDFs, DOCX, and text files effortlessly.
- 🧩 **Modular Architecture**: Customize loaders, chunkers, vector stores, and LLMs.
- 🧠 **LLM Flexibility**: Works with Ollama, LLaMA, Mistral, and other local models.
- ⚡ **Fast Retrieval**: Uses vector embeddings and similarity search for quick responses.
- 🌐 **Streamlit UI**: Simple, intuitive frontend for interacting with your local knowledge base.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/honey1205/VaultRAG.git
cd VaultRAG
```

### 2. Install Requirements

```bash
pip install -r requirements.txt
```

> ⚠️ Make sure you're using a Python 3.10+ environment.

### 3. Run the App

```bash
streamlit run app.py
```

---

## 📁 Folder Structure

```bash
VaultRAG/
├── app.py               # Streamlit app
├── ingest.py            # File loader and vector store builder
├── query.py             # Handles RAG logic
├── utils/               # Utility functions
├── data/                # Your source files go here
├── vectorstore/         # Persisted embeddings
└── requirements.txt     # Python dependencies
```

---

## 🔧 Configuration

You can modify model behavior, chunk size, or retriever type in `config.py`. Default setup uses `llama_index` with `Ollama`.

---

## 🌐 Using Local Ollama with a Deployed Website

If VaultRAG is hosted remotely, `http://localhost:11434` points to the hosting server rather than your machine. You can expose your local Ollama instance to the deployed app using a Cloudflare Quick Tunnel:

1. **Allow external origins in Ollama:**
   - **macOS App:**
     ```bash
     launchctl setenv OLLAMA_ORIGINS "*"
     ```
     *(Quit and reopen the Ollama app afterward.)*
   - **CLI / Linux / Terminal:**
     ```bash
     OLLAMA_ORIGINS="*" ollama serve
     ```

2. **Start a Cloudflare Tunnel pointing to Ollama** (use `127.0.0.1` to avoid IPv6 `localhost` issues and rewrite the `Host` header to avoid `403` errors):
   ```bash
   cloudflared tunnel --url http://127.0.0.1:11434 --http-host-header="localhost:11434"
   ```

3. **Connect in VaultRAG:**
   - Copy the generated `https://...trycloudflare.com` URL.
   - Open **Settings → Ollama Endpoint** in the deployed VaultRAG app, paste the URL, and click **Refresh**.
   - Select your local model from the **Model** dropdown.

> ⚠️ **Security Note:** Quick tunnel URLs have no authentication—anyone with the URL can access your Ollama instance while the tunnel is active. Stop the tunnel (`Ctrl+C`) when you're done.

---

## 📌 Example Models

Use with local models like:

- `llama2`
- `mistral`
- `gemma`
- `codellama`

```bash
ollama run mistral
```
