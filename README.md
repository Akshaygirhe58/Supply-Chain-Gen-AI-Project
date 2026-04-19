# 📦 GenAI Supply Chain Assistant

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.32+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-Anthropic-orange?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-TF--IDF-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

> **An AI-powered supply chain monitoring assistant that detects procurement risks, retrieves policy guidelines via RAG, and generates actionable LLM recommendations — built for AI/ML engineers with real-world production patterns.**

</div>

---

## 🧠 What This Project Does

Supply chain teams manage thousands of SKUs across global suppliers. Identifying risks — supplier delays, stockouts, quality failures — manually is slow and error-prone.

This assistant:
1. **Ingests** supply chain data (CSV/Excel) — lead times, stock levels, defect rates, delivery status
2. **Detects** issues automatically using rule-based thresholds aligned with procurement policy
3. **Retrieves** the most relevant policy sections using a **RAG pipeline** (TF-IDF + cosine similarity)
4. **Generates** structured, actionable recommendations using **Claude API** grounded in retrieved policy
5. **Visualises** everything in an interactive **Streamlit dashboard**

---

## 🏗️ Architecture

```
Supply Chain CSV
      │
      ▼
┌─────────────────┐     ┌──────────────────────┐     ┌──────────────────────────┐
│  Data Loader    │────▶│  Issue Detector      │────▶│   RAG Engine             │
│                 │     │                      │     │                          │
│ • Load CSV/XLSX │     │ • Lead Time > 21d    │     │ • Load policy document   │
│ • Validate cols │     │ • Stock < ROP        │     │ • Chunk into paragraphs  │
│ • Clean types   │     │ • Defect Rate > 3%   │     │ • Build TF-IDF matrix    │
│ • Summary stats │     │ • Delivery Delayed   │     │ • Query → cosine sim     │
└─────────────────┘     │ • Severity scoring   │     │ • Return top-k chunks    │
                        └──────────────────────┘     └──────────────────────────┘
                                    │                              │
                                    └──────────────┬───────────────┘
                                                   ▼
                                    ┌──────────────────────────┐
                                    │   LLM Advisor            │
                                    │                          │
                                    │ • Build structured prompt│
                                    │ • Inject policy context  │
                                    │ • Call Claude API        │
                                    │ • Return recommendation  │
                                    └──────────────────────────┘
                                                   │
                                                   ▼
                                    ┌──────────────────────────┐
                                    │   Streamlit Dashboard    │
                                    │                          │
                                    │ • KPI cards              │
                                    │ • 5 analytical charts    │
                                    │ • Issue detection table  │
                                    │ • Per-issue AI advisor   │
                                    │ • Data explorer          │
                                    └──────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Automated Issue Detection** | 4 rule categories across lead time, stock, defects, delivery |
| 🧠 **RAG Pipeline** | TF-IDF retrieval from policy doc — no vector DB required |
| 🤖 **Claude AI Recommendations** | Policy-grounded, structured action plans per issue |
| 📊 **Interactive Dashboard** | 6 KPI cards, 5 charts, filterable issue table |
| 📋 **Executive Summary** | One-click AI-generated summary of all issues |
| ⬇️ **Export** | Download issues + filtered data as CSV |
| 📓 **Study Notebook** | Full walkthrough with explanations of every component |

---

## 📁 Project Structure

```
genai-supply-chain/
├── app/
│   └── streamlit_app.py          ← Streamlit web application (4 tabs)
├── src/
│   ├── data_loader.py            ← CSV/Excel ingestion & validation
│   ├── issue_detector.py         ← Rule-based issue detection engine
│   ├── rag_engine.py             ← TF-IDF RAG retrieval pipeline
│   ├── llm_advisor.py            ← Claude API prompt builder + caller
│   └── visualizations.py         ← All matplotlib/seaborn charts
├── data/
│   ├── supply_chain_data.csv     ← 100-row synthetic supply chain dataset
│   └── supply_chain_policy.txt   ← Policy document (RAG knowledge base)
├── notebooks/
│   └── GenAI_Supply_Chain_Walkthrough.ipynb  ← Full study notebook
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/your-username/genai-supply-chain.git
cd genai-supply-chain
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set your Anthropic API key
```bash
# Mac/Linux
export ANTHROPIC_API_KEY="sk-ant-..."

# Windows
set ANTHROPIC_API_KEY=sk-ant-...
```
> Get a free API key at [console.anthropic.com](https://console.anthropic.com)

### 4. Run the Streamlit app
```bash
streamlit run app/streamlit_app.py
```
Open **http://localhost:8501** in your browser.

### 5. (Optional) Run the study notebook
```bash
cd notebooks
jupyter notebook GenAI_Supply_Chain_Walkthrough.ipynb
```

---

## 📊 Dataset

The `supply_chain_data.csv` contains 100 synthetic SKUs with these columns:

| Column | Description |
|---|---|
| `Product_ID` | Unique product identifier |
| `Product_Name` | Product description |
| `Category` | Machinery / Electronics / PPE / Raw Materials |
| `Supplier_Name` | Supplier company name |
| `Supplier_Country` | Supplier country |
| `Lead_Time_Days` | Days from order to delivery |
| `Stock_Level` | Current units in warehouse |
| `Reorder_Point` | Minimum stock level before reorder |
| `Defect_Rate_Percent` | % of units found defective |
| `Unit_Cost_USD` | Cost per unit |
| `Monthly_Demand` | Average monthly consumption |
| `Delivery_Status` | `On Time` / `Delayed` |

---

## 🤖 Issue Detection Rules

| Issue Type | Severity | Threshold |
|---|---|---|
| Lead Time | 🟡 Medium | 15–21 days |
| Lead Time | 🔴 High | > 21 days |
| Lead Time | 🚨 Critical | > 35 days |
| Stock Level | 🔴 High | Stock < Reorder Point |
| Stock Level | 🚨 Critical | Stock < 50% of Reorder Point |
| Defect Rate | 🟡 Medium | 1–3% |
| Defect Rate | 🔴 High | > 3% |
| Defect Rate | 🚨 Critical | > 8% |
| Delivery | 🔴 High | Status = Delayed |

---

## 💡 RAG Pipeline Explained

The RAG engine replaces a vector database with TF-IDF for simplicity:

```python
# 1. Load policy document and split into chunks
chunks = split_into_paragraphs("supply_chain_policy.txt")

# 2. Build TF-IDF matrix over all chunks
vectorizer = TfidfVectorizer(ngram_range=(1,2))
chunk_matrix = vectorizer.fit_transform(chunks)

# 3. For a given issue, retrieve most relevant policy sections
query_vec = vectorizer.transform([issue_query])
scores = cosine_similarity(query_vec, chunk_matrix)
top_chunks = chunks[scores.argsort()[-3:]]

# 4. Inject into LLM prompt as grounded context
prompt = f"Issue: {issue}\n\nPolicy Context:\n{top_chunks}\n\nProvide recommendation:"
```

**In production you would upgrade to:**
- `sentence-transformers` for semantic embeddings
- `FAISS` or `ChromaDB` as vector store
- `LangChain` for orchestration

---

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| LLM | Anthropic Claude (claude-sonnet-4) |
| RAG Retrieval | TF-IDF + Cosine Similarity (scikit-learn) |
| Web App | Streamlit |
| Data Processing | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| File Handling | openpyxl |

---

## 📄 Resume Bullet Points

Use these in your CV/LinkedIn:

> - Built a **GenAI-powered supply chain assistant** using **Anthropic Claude API** and a **RAG architecture**, automating risk detection across 100+ supplier SKUs and generating policy-grounded procurement recommendations
> - Designed a **TF-IDF-based RAG pipeline** that retrieves relevant sections from a procurement policy document and injects them as context into LLM prompts, demonstrating retrieval-augmented generation without a vector database
> - Engineered a **rule-based issue detection engine** covering 4 risk categories (lead time, stock levels, defect rates, delivery delays) aligned with industry-standard AQL and supply chain thresholds
> - Developed an interactive **Streamlit dashboard** featuring 6 real-time KPI cards, 5 analytical charts, an AI advisor with per-issue recommendations, and CSV export
> - **Tech stack:** Python, Anthropic Claude API, RAG (TF-IDF + cosine similarity), Streamlit, pandas, scikit-learn, matplotlib

---

## 📄 License

MIT License — free to use for learning and portfolio purposes.

---

<div align="center">

⭐ **Star this repo if it helped you!** ⭐

</div>
