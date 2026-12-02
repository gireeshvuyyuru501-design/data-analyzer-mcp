# DataAnalyzer MCP

A local analytics demo for synthetic transaction disputes. A Streamlit dashboard calls a LangGraph workflow that inspects a CSV schema and runs parameterized DuckDB SQL through FastMCP. The dashboard shows a Plotly chart alongside the query, date parameters, and source columns.

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run dashboard.py
```

Select November 2026. The sample returns Harbor Cafe with 3 disputes and Oak Market with 2.

| Evidence | File |
| --- | --- |
| Dashboard walkthrough | [MP4](demo/data-analyzer-dashboard.mp4) |
| Baseline query output | [November counts](screenshots/november-dispute-counts.webp) |
| MCP result metadata | [Source columns](screenshots/mcp-source-columns.webp) |
| Query provenance | [Parameterized SQL](screenshots/mcp-parameterized-sql.webp) |
