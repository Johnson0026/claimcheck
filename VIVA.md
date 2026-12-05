# ClaimCheck — Viva Reference

**Author:** Johnson Pillai (Roll No: 150096724110)

## Quick Summary
ClaimCheck verifies a user's question against both a PDF document and live web search. A LangChain `create_agent` loop calls `pdf_search` (pypdf + BM25) and `web_search` (`ddgs`), a CrewAI Evidence Referee compares both evidence sets, and Pydantic validates the final `DuelReport` (`AGREE`, `CONFLICT`, or `INSUFFICIENT`).

## Key Design Decisions
- **LangChain Agent (`main.py`, `search_tools.py`)**: Uses `create_agent`, `@tool`, `ChatGroq`, and `RecursiveCharacterTextSplitter` with `ToolCallLimitMiddleware` and `ModelCallLimitMiddleware` to bound API usage.
- **CrewAI Referee (`reviewer.py`)**: A dedicated CrewAI `Agent` and `Task` in a sequential `Crew` compare PDF vs. web evidence and output a structured verdict.
- **Pydantic Validation (`models.py`)**: Enforces schemas for `Question`, `Evidence`, `Review`, and `DuelReport` so malformed outputs are caught before rendering.
- **Streaming Web UI (`app.py`, `static/index.html`)**: Streams NDJSON progress events (`tool_call`, `tool_result`, final verdict) from a worker thread to the browser.
