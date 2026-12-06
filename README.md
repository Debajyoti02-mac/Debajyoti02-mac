# Debajyoti Hazra

**AI Systems & Backend Engineer** · West Bengal, India · [GitHub](https://github.com/Debajyoti02-mac)

I build production-style REST APIs and deterministic agentic systems, and I practise DSA and system design alongside.

**Workflow:** Learn → Architect → Ship → Benchmark

---

## Focus

| Area | What I work on |
| :--- | :--- |
| Backend | FastAPI, REST API design, Pydantic validation |
| AI Systems | Hybrid RAG (dense + sparse), MCP, LangGraph agents |
| Foundations | Data Structures & Algorithms, System Design |

---

## Projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [fastapi-agents](https://github.com/Debajyoti02-mac/fastapi-agents) | REST endpoints wrapping multi-tool LLM workflows with strict schemas | FastAPI, Pydantic |
| [mcp-servers](https://github.com/Debajyoti02-mac/mcp-servers) | MCP servers for safe tool use (AST math, files, Git) | MCP SDK, Python |
| [self-rag](https://github.com/Debajyoti02-mac/self-rag) | RAG that decides when to retrieve and scores its own relevancy | LangChain, Ragas, Groq |
| [hybrid-rag-engine](https://github.com/Debajyoti02-mac/hybrid-rag-engine) | Dense + BM25 retrieval merged with Reciprocal Rank Fusion | ChromaDB, BM25, PyTorch |
| [dsa-patterns](https://github.com/Debajyoti02-mac/dsa-patterns) | Problem solving with time/space optimisation | Python |

---

## Tech Stack

- **Languages:** Python, SQL, Shell
- **Backend:** FastAPI, Pydantic, Uvicorn
- **AI:** LangChain, LangGraph, MCP, PyTorch, Ragas
- **Retrieval:** ChromaDB, FAISS, BM25
- **Inference:** Groq, Ollama (local, Apple Silicon)

---

## Principles

- **Safe tools:** parse expressions with AST instead of running unrestricted LLM code.
- **Better retrieval:** hybrid search plus rank fusion for less noise per query.
- **Keep it simple:** prefer single-agent or multi-tool services over heavy multi-agent setups.
- **Resource-aware:** tune local inference to fit memory limits.
