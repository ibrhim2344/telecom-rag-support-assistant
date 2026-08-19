# Telecom RAG Support Assistant

A Retrieval-Augmented Generation (RAG) system that answers Egyptian-Arabic customer support tickets using an internal telecom knowledge base (SLA policies, router troubleshooting, and error codes). Built as part of an AI Bootcamp task to lower Average Handling Time (AHT) and resolve customer complaints accurately.

---

## 📁 Repository Structure

```
telecom-rag-support-assistant/
├── data/
│   └── Telecom_Internal_KB.txt
├── notebooks/
│   └── 01_telecom_rag_demo.ipynb
├── docs/
│   └── Experiments_Documentation.docx
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Setup & Installation

Follow these steps to get the environment up and running locally:

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/telecom-rag-support-assistant.git
cd telecom-rag-support-assistant
```

### 2. Create and Activate a Virtual Environment
- **Linux/macOS:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```
- **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  ```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env` and add your Google Gemini API key:
```bash
cp .env.example .env
```
Open `.env` and update the key:
```env
GOOGLE_API_KEY=your_actual_google_gemini_api_key_here
```

### 5. Run the Demonstration Notebook
Open Jupyter Lab/Notebook or VS Code and run:
```bash
jupyter notebook notebooks/01_telecom_rag_demo.ipynb
```
Execute the cells in order to load the Knowledge Base, chunk documents, create the FAISS index, and execute customer ticket resolution queries using Gemini.

---

## 🧪 Experiments

Two core RAG optimizations were conducted and evaluated:
1. **Chunking Strategy Experiment:** Comparing chunk sizes and overlaps (`chunk_size=500, chunk_overlap=100` vs alternative split sizes) to balance context retention with precise chunk retrieval.
2. **Prompt Engineering Experiment:** Tailoring system instructions to produce professional, polite Egyptian-Arabic responses while restricting the LLM strictly to internal SLA guidelines and preventing hallucinated brand names.

Detailed methodology, test cases, and evaluation results can be found in the documentation:  
📄 [docs/Experiments_Documentation.docx](docs/Experiments_Documentation.docx)

---

## 🛠️ Tech Stack

- **Framework:** [LangChain](https://www.langchain.com/) (Document Loaders, Text Splitters, Runnable Chains)
- **LLM:** Google Gemini (`gemini-2.5-flash`) via `langchain-google-genai`
- **Embeddings:** HuggingFace Multilingual (`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`) via `langchain-huggingface`
- **Vector Database:** [FAISS](https://github.com/facebookresearch/faiss) (`faiss-cpu`)
- **Environment Management:** `python-dotenv`

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
