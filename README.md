# llm-note-organizer

> 🧠 Transform chaotic, oversized notes into structured, deduplicated knowledge bases using LLMs.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-green.svg)](https://openai.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 The Problem

You have **years of accumulated notes** from apps like Evernote, Workflowy, Notion, or Obsidian. They're:
- 📄 **Massive** - hundreds of thousands of characters
- 🔀 **Fragmented** - ideas scattered across thousands of entries
- 🔁 **Redundant** - the same information repeated in different contexts
- 🧩 **Unstructured** - no logical organization or hierarchy

Manually organizing them would take **weeks**. This tool does it in **hours**.

### Why not use built-in AI features?

Apps like Notion and Evernote are now adding AI-powered organization. But:

- 🔒 **Black box** - You don't know *how* they process your data behind the scenes
- 🎛️ **No control** - You can't customize the chunking, prompts, or clustering logic

**This tool gives you full transparency and control.** You preprocess your raw notes exactly the way you want, then import only the clean, organized output into your app of choice.

## ✨ What It Does

```
Raw Notes → Chunking → LLM Extraction → Semantic Clustering → Master Documents
```

1. **📦 Smart Chunking** - Splits large files using a sliding window with overlap to preserve context
2. **🔍 Topic Extraction** - LLM identifies and extracts structured topics from each chunk
3. **🧠 Semantic Clustering** - Groups similar topics using AI-powered categorization
4. **📝 Master Consolidation** - Generates deduplicated, organized "Master Documents" per category

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- OpenAI API key

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/llm-note-organizer.git
cd llm-note-organizer

# Install dependencies
pip install openai
```

### Usage

1. **Export your notes** to HTML or Markdown format
2. **Place files** in the `input_files/` folder
3. **Run the notebook** `organizar-notas.ipynb` cell by cell
4. **Find results** in `final_masters/` - organized by category

## 📁 Project Structure

```
llm-note-organizer/
├── input_files/          # Place your raw note exports here
├── chunks_raw/           # Intermediate: chunked text files
├── chunks_extracted/     # Intermediate: extracted topics
├── final_masters/        # Output: consolidated master documents
└── organizar-notas.ipynb # Main processing notebook
```

## ⚙️ Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `CHUNK_SIZE` | 10,000 | Characters per chunk |
| `OVERLAP` | 800 | Overlap between chunks (preserves context) |
| `MAX_SIMULTANEOUS_WORKERS` | 7 | Parallel API calls (adjust for rate limits) |

## 📊 Example Results

**Input:** 1.8 million characters of raw notes (1,500+ entries)

**Output:**
- 36 organized categories
- ~65% size reduction after deduplication
- Processing time: ~2 hours

**Sample Categories Generated:**
- `CRM, Salesforce e Operações Comerciais`
- `Machine Learning, MLOps e IA em Geral`
- `Governança, Compliance, Segurança e LGPD`
- `RH, Carreira, Avaliação e Cultura`

## 🔧 How It Works

### 1. Sliding Window Chunking
```python
def sliding_window(text, size=10000, overlap=800):
    # Preserves context at chunk boundaries
```

### 2. LLM Extraction (Parallel)
- Uses multi-threading for speed (7 workers default)
- Structured JSON output with topic + content
- Resume capability (skips already processed chunks)

### 3. Semantic Clustering
- Sends only topic names to LLM (token-efficient)
- Groups by semantic similarity
- Handles edge cases with "Others" category

### 4. Master Document Generation
- Deduplicates and consolidates content
- Creates executive summaries
- Preserves dates, names, and technical details

## 🛡️ Features

- ✅ **Resume Support** - Restart without losing progress
- ✅ **Rate Limit Safe** - Configurable parallelism
- ✅ **Token Efficient** - Minimal API usage during clustering
- ✅ **Format Agnostic** - Handles HTML, Markdown, plain text
- ✅ **Multi-source** - Process notes from any app

---

## 📝 Licença

Este projeto é licenciado sob a **Apache License 2.0**.  
Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

* Uso comercial livre.
* Modificação e distribuição permitidas.
* Proteção contra processos de patentes.

---

<p align="center">
  <i>Turn your knowledge chaos into organized wisdom.</i> ✨
</p>
