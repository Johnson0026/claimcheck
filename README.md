# ClaimCheck — LangChain Agent Web Search

**Author:** Johnson Pillai (Roll No: 150096724110) · **Course:** B.Tech CSE, ITM Skills University  
**Assignment:** LangChain Agent Web Search  
**Repository:** https://github.com/Johnson0026/claimcheck

ClaimCheck is an evidence-verification web app that cross-checks user questions against an uploaded **PDF document** and **live web search** results. A **LangChain** agent plans and executes tool calls across both sources, and a **CrewAI** referee evaluates whether the evidence **AGREE**s, **CONFLICT**s, or is **INSUFFICIENT**—backed by **Pydantic**-validated reports with exact PDF page numbers and clickable web URLs.

---

## How It Works

```mermaid
flowchart LR
    U[Question + PDF] --> A[LangChain Agent<br/>Groq gpt-oss-120b]
    A --> P[pdf_search<br/>pypdf + BM25]
    A --> W[web_search<br/>ddgs live web]
    P --> R[CrewAI Evidence Referee]
    W --> R
    R --> O[Pydantic DuelReport<br/>Web UI / HTML + JSON]
```

1. **Tool Planning (`search_tools.py`)**: The LangChain `create_agent` loop decides how to query `pdf_search` (page-aware `pypdf` extraction + `RecursiveCharacterTextSplitter` + BM25 ranking) and `web_search` (`ddgs` live web search). Call limits prevent runaway loops.
2. **Live Activity Stream (`app.py`)**: FastAPI executes the pipeline in a worker thread and streams NDJSON events (`tool_call`, `tool_result`, verdict) to the browser in real time.
3. **Referee Verdict (`reviewer.py`)**: A CrewAI `Agent` and `Task` compare the retrieved PDF passages against the web snippets to return `AGREE`, `CONFLICT`, or `INSUFFICIENT` with reasoning.
4. **Structured Validation (`models.py`)**: Pydantic models (`Question`, `Evidence`, `Review`, `DuelReport`) validate all inputs, tool traces, and final outputs.

---

## Project Structure

| File | Role |
|---|---|
| `app.py` | FastAPI server with NDJSON streaming and rate limiting |
| `main.py` | Core agent orchestration and CLI entry point |
| `search_tools.py` | `pdf_search` and `web_search` LangChain tools + trace logger |
| `reviewer.py` | CrewAI Evidence Referee agent and Groq adapter |
| `models.py` | Pydantic schemas for requests, evidence, and reports |
| `report_html.py` | Shared HTML report renderer for Web UI and CLI |
| `static/index.html` | Single-page slate-themed web interface |
| `demo_claims.pdf` | Bundled sample PDF for testing |

---

## Quick Start

```bash
git clone https://github.com/Johnson0026/claimcheck.git
cd claimcheck
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export GROQ_API_KEY="your_groq_api_key"
uvicorn app:app --port 8000
```

Open `http://localhost:8000`, or run the CLI demo directly via `./run_demo.sh`.
