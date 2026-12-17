# 🔍 Semantic Search & Retrieval Engine for Text Intelligence

### Hybrid Retrieval | Neural Re-Ranking | Adaptive User Feedback

<p align="center">
  <a href="https://github.com/cse23r01a05cq/semantic-search-retrieval-engine">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github" alt="GitHub Repository"/>
  </a>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
</p>

An intelligent document retrieval system that combines **semantic understanding and keyword-based search** to deliver more relevant results than traditional keyword-only search.

Built using Python, FastAPI, Sentence-Transformers, FAISS, BM25, and React, the system implements hybrid retrieval, weighted score fusion, Cross-Encoder re-ranking, and adaptive user feedback to improve search relevance.

---

## ✨ Key Features

### 🧠 Hybrid Search Engine
- Combines BM25 keyword retrieval with dense vector search.
- Understands natural-language queries and semantic relationships.
- Preserves exact keyword matching for names, identifiers, and technical terms.
- Uses configurable weighted score fusion to balance keyword and semantic relevance.

### ⚡ Dense Vector Retrieval
- Generates 384-dimensional text embeddings using Sentence-BERT.
- Uses `all-MiniLM-L6-v2` for semantic representation.
- Implements FAISS IndexFlatIP for efficient similarity search.
- Uses cosine similarity for semantic matching.

### 🎯 Cross-Encoder Re-Ranking
- Applies neural re-ranking to shortlisted search results.
- Uses joint query-document attention to estimate relevance.
- Combines Cross-Encoder scores with hybrid retrieval scores.
- Improves the ordering of retrieved documents.

### 🔄 Adaptive User Feedback
- Collects relevant and not-relevant feedback from users.
- Stores feedback for future retrieval operations.
- Uses query similarity and feedback decay to adjust ranking scores.
- Applies feedback boosts when query similarity meets the configured threshold.

### 📂 Multi-Format Document Ingestion
Supports uploading and indexing:
- PDF
- DOCX
- TXT and Markdown
- CSV and XLSX
- JSON
- Source code
- HTML and XML
- Logs and configuration files
- ZIP batches

Includes structure-preserving extraction and sentence-aware sliding-window chunking.

### 📊 Evaluation Dashboard
Includes an Information Retrieval evaluation framework with:
- Precision@K
- Recall@K
- Mean Reciprocal Rank (MRR@K)
- Normalized Discounted Cumulative Gain (NDCG@K)
- Mean Average Precision (MAP)

Supports comparative evaluation of multiple retrieval configurations.

### 🖥️ Interactive Web Interface
- Modern dark-themed glassmorphism UI.
- Search interface with configurable hybrid search weights.
- Real-time retrieval pipeline visualization.
- Ranked search results with relevance explanations.
- Document upload and management.
- Evaluation dashboard and feedback controls.

---

## 🏗️ Retrieval Architecture

The system follows a multi-stage retrieval pipeline:

```text
                 USER QUERY
                      |
          +-----------+-----------+
          |                       |
          ▼                       ▼
    BM25 KEYWORD             DENSE VECTOR
     RETRIEVAL                RETRIEVAL
          |                       |
          ▼                       ▼
    BM25 SCORES             FAISS SIMILARITY
          |                       |
          +-----------+-----------+
                      |
                      ▼
              WEIGHTED SCORE
                  FUSION
                      |
                      ▼
              TOP CANDIDATES
                  SELECTION
                      |
                      ▼
             CROSS-ENCODER
                RE-RANKING
                      |
                      ▼
              USER FEEDBACK
                ADAPTATION
                      |
                      ▼
              FINAL RANKED
                 RESULTS
                      |
                      ▼
                REACT UI
                      |
                      ▼
              RELEVANCE FEEDBACK
```

### Retrieval Pipeline Components

| Stage | Technology | Purpose |
|---|---|---|
| Keyword Retrieval | BM25Okapi | Exact keyword matching |
| Dense Retrieval | Sentence-BERT + FAISS | Semantic similarity |
| Score Fusion | Weighted Linear Fusion | Combines retrieval scores |
| Re-Ranking | Cross-Encoder | Improves result relevance |
| Feedback Adaptation | Feedback Manager | Adjusts ranking using user feedback |

### Hybrid Score Fusion

The system combines normalized BM25 and dense retrieval scores:

```text
Score_fused = α × S_BM25 + (1 - α) × S_Dense
```

The configurable alpha parameter controls the retrieval balance:

- `α = 1.0` — Pure keyword search.
- `α = 0.0` — Pure semantic search.
- `α = 0.5` — Balanced hybrid search.

### Neural Re-Ranking

The Cross-Encoder combines with the fused retrieval score:

```text
Score_reranked =
    0.70 × Score_CE
  + 0.30 × Score_fused
```

### Adaptive Feedback

Historical relevance feedback is incorporated into the final ranking score:

```text
Score_final =
    Score_reranked + FeedbackBoost
```

Feedback adaptation is triggered when query similarity meets the configured threshold of `0.70`.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | React 19, Vite, JavaScript |
| Semantic Embeddings | Sentence-Transformers |
| Vector Search | FAISS-CPU |
| Keyword Search | Rank-BM25 |
| Re-Ranking | Cross-Encoder |
| Machine Learning | PyTorch |
| Database | SQLite, SQLAlchemy |
| Text Processing | NLTK |
| Evaluation | Precision@K, Recall@K, MRR, NDCG, MAP |

---

## 📁 Project Structure

```text
semantic-search-retrieval-engine/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes.py
│   │   ├── database/
│   │   │   ├── models.py
│   │   │   └── db.py
│   │   ├── ingestion/
│   │   │   ├── extractor.py
│   │   │   └── chunker.py
│   │   ├── retrieval/
│   │   │   ├── bm25_retriever.py
│   │   │   ├── dense_retriever.py
│   │   │   ├── fusion.py
│   │   │   └── reranker.py
│   │   ├── feedback/
│   │   │   └── feedback_manager.py
│   │   ├── schemas/
│   │   │   └── search_schemas.py
│   │   ├── services/
│   │   │   ├── search_service.py
│   │   │   └── ingestion_service.py
│   │   ├── main.py
│   │   ├── config.py
│   │   └── init_corpus.py
│   │
│   ├── data/
│   ├── indexes/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── SearchHeader.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   ├── PipelineVisualizer.jsx
│   │   │   ├── ResultCard.jsx
│   │   │   ├── DocumentManager.jsx
│   │   │   ├── EvaluationDashboard.jsx
│   │   │   └── ArchitectureGuide.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── index.css
│   └── package.json
│
├── sample_data/
│
├── evaluation/
│   ├── metrics.py
│   ├── benchmark_dataset.json
│   └── evaluator.py
│
├── tests/
│   └── test_retrieval_pipeline.py
│
├── run_backend.bat
├── run_frontend.bat
├── run_all.bat
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11
- Node.js 18 or later
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/cse23r01a05cq/semantic-search-retrieval-engine.git

cd semantic-search-retrieval-engine
```

### 2. Create a Python Virtual Environment

```bash
py -3.11 -m venv venv

.\venv\Scripts\activate
```

### 3. Install Backend Dependencies

```bash
pip install --upgrade pip

pip install torch --index-url https://download.pytorch.org/whl/cpu

pip install -r backend/requirements.txt
```

### 4. Initialize the Sample Corpus

```bash
python sample_data/create_sample_files.py

python backend/app/init_corpus.py
```

### 5. Install Frontend Dependencies

```bash
cd frontend

npm install

cd ..
```

---

## ▶️ Running the Application

### Option 1: One-Click Launch (Windows)

Run:

```bash
.\run_all.bat
```

This launches the backend and frontend using the provided startup script.

### Option 2: Manual Execution

**Terminal 1 – Backend**

```bash
.\venv\Scripts\activate

cd backend

python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

**Terminal 2 – Frontend**

```bash
cd frontend

npm run dev
```

### Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |

Use the backend's configured port if it differs from the example above.

---

## 🔌 REST API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/api/search` | POST | Execute hybrid retrieval and re-ranking |
| `/api/feedback` | POST | Submit relevance feedback |
| `/api/feedback/stats` | GET | Retrieve feedback statistics |
| `/api/documents/upload` | POST | Upload and index a document |
| `/api/documents/upload-batch` | POST | Upload multiple documents or ZIP batches |
| `/api/documents/index` | POST | Rebuild retrieval indexes |
| `/api/documents` | GET | List indexed documents |
| `/api/documents/{doc_id}` | DELETE | Remove a document |
| `/api/evaluation/run` | GET | Run retrieval benchmark evaluation |
| `/api/system/status` | GET | Check system and corpus status |

---

## 📈 Information Retrieval Evaluation

The project includes a comparative evaluation framework to assess different retrieval strategies.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision@K | Measures relevant results among retrieved results |
| Recall@K | Measures how many relevant documents are retrieved |
| MRR@K | Evaluates the ranking position of the first relevant result |
| NDCG@K | Measures ranking quality with position-based discounting |
| MAP@K | Evaluates average precision across queries |

### Compared Retrieval Configurations

1. BM25 Keyword Retrieval.
2. Dense Semantic Retrieval using Sentence-BERT and FAISS.
3. Hybrid Weighted Score Fusion.
4. Hybrid Retrieval with Cross-Encoder Re-Ranking.
5. Adaptive Hybrid Retrieval with Re-Ranking and User Feedback.

---

## 🎯 Project Highlights

- Combines lexical and semantic retrieval in one search pipeline.
- Implements vector similarity search using FAISS.
- Integrates neural Cross-Encoder re-ranking.
- Supports heterogeneous document ingestion.
- Uses user relevance feedback for adaptive ranking.
- Includes a dedicated information retrieval evaluation framework.
- Provides an interactive frontend for search, document management, and performance evaluation.

---

## 👩‍💻 Developer

**Sathwika Anumula**

Computer Science and Engineering | AI/ML & Full Stack Development

- GitHub: [@cse23r01a05cq](https://github.com/cse23r01a05cq)
- LinkedIn: [Sathwika Anumula](https://linkedin.com/in/sathwika-anumula-83bb87290)

---

<p align="center">
  <b>Making information retrieval smarter through semantic understanding, hybrid search, and adaptive ranking.</b>
  <br/><br/>
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
