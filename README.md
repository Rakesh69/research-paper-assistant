# 06. AI Research Paper Assistant

> Upload many papers, ask cross-document questions, compare findings with accurate citations.

![Level](https://img.shields.io/badge/level-Intermediate-blue) ![Estimated time](https://img.shields.io/badge/estimated%20time-7--10%20days-orange) ![Status](https://img.shields.io/badge/status-not%20started-lightgrey)

**Project 6 of 10** in the *RAG Learning Roadmap* — a series of practical Retrieval-Augmented Generation projects built on one consistent architecture, going from beginner to expert.

## Overview

An AI research assistant where users upload multiple academic papers and ask complex questions across all of them. It compares findings, summarizes methodologies, identifies limitations, and references the original papers.

## Features

- [ ] Upload multiple research papers
- [ ] Extract tables and text
- [ ] Cross-document question answering
- [ ] Research paper comparison
- [ ] Citation generation
- [ ] Summarization
- [ ] Research topic discovery

## What you will learn

Multi-hop RAG, contextual retrieval, reranking, citation accuracy.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15/16, React, TypeScript |
| UI | Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI |
| LLM | OpenAI API, Gemini |
| Database | PostgreSQL |
| Auth | NextAuth / Auth.js |
| Deployment | Docker, AWS EC2 |
| Vector DB | Qdrant |
| RAG | LlamaIndex |
| Extras | Reranker (cross-encoder / Cohere), PDF table extraction |

## Architecture

```
Next.js Frontend (React · TypeScript · Tailwind · shadcn/ui)
        │  REST / SSE
        ▼
FastAPI Backend (Auth · REST APIs · background jobs)
        │
        ▼
RAG Pipeline:  Document Loader → Chunking → Embeddings → Retrieval → Reranking → LLM
        │                                         │
        ▼                                         ▼
PostgreSQL (app data)              Qdrant (vector storage)
                                   LLM providers: OpenAI · Gemini
```

Primary RAG framework for this project: **LlamaIndex**.

## Suggested API endpoints

- POST /api/papers/upload
- GET /api/papers
- GET /api/papers/{id}/summary
- POST /api/ask — cross-paper QA with citations
- POST /api/compare — compare selected papers
- GET /api/topics — discovered topics/clusters
- GET /api/papers/{id}/citations — BibTeX/APA

## Suggested database tables

- papers (title, authors, year, doi, abstract)
- sections
- tables_extracted
- chunks (paper_id, section, page, embedding)
- collections (user paper sets)
- conversations / messages

## Suggested folder structure

```
rag-06-research-paper-assistant/
├── frontend/                # Next.js app
│   ├── app/
│   ├── components/
│   └── lib/
├── backend/                 # FastAPI app
│   ├── app/
│   │   ├── api/             # routers
│   │   ├── core/            # config, security
│   │   ├── models/          # SQLAlchemy models
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── services/        # business logic
│   │   └── rag/             # loaders, chunkers, embeddings, retrievers, prompts
│   ├── tests/
│   └── requirements.txt
├── docker-compose.yml
├── .env.example
└── README.md
```

## Implementation milestones

1. [ ] Section-aware parsing (abstract, methods, results, limitations) + table extraction
2. [ ] Contextual retrieval (prepend doc/section context to chunks)
3. [ ] Reranking on top-k results
4. [ ] Multi-hop / sub-question decomposition across papers
5. [ ] Comparison matrix (method, dataset, results, limitations)
6. [ ] Citation formatting and citation-accuracy checks
7. [ ] Topic discovery via clustering

## Stretch goals

- [ ] Import from arXiv / Semantic Scholar
- [ ] Literature review generator
- [ ] Citation-graph exploration

## Getting started

```bash
# 1. Clone
git clone https://github.com/Rakesh69/rag-06-research-paper-assistant.git
cd rag-06-research-paper-assistant

# 2. Configure environment
cp .env.example .env     # add OPENAI_API_KEY, GEMINI_API_KEY, DATABASE_URL, AUTH_SECRET

# 3. Run everything
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend API docs: http://localhost:8000/docs

## Environment variables

| Variable | Description |
| --- | --- |
| `OPENAI_API_KEY` | OpenAI API key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `DATABASE_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Auth.js secret |
| `NEXTAUTH_URL` | Frontend URL |

## Deployment (Docker + AWS EC2)

1. Launch an EC2 instance (Ubuntu) and install Docker + Docker Compose.
2. Clone the repo and create a production `.env`.
3. Run `docker compose -f docker-compose.prod.yml up -d --build`.
4. Put Nginx/Caddy in front for HTTPS and open ports 80/443 in the security group.

## Definition of done

- [ ] All features above are implemented and working end to end
- [ ] Authentication in place
- [ ] Dockerized (`docker compose up` works from a clean clone)
- [ ] Basic tests for the RAG pipeline and API
- [ ] README updated with screenshots/GIF demo and architecture notes
- [ ] Deployed (optional but recommended)

## RAG Learning Roadmap

| # | Project | Level | Estimated time | Link |
| --- | --- | --- | --- | --- |
| 1 | AI PDF Chat Application | Beginner | 4–5 days | [repo](https://github.com/Rakesh69/rag-01-pdf-chat) |
| 2 | AI Knowledge Base & Documentation Assistant | Beginner | 4–5 days | [repo](https://github.com/Rakesh69/rag-02-knowledge-base-assistant) |
| 3 | AI Website Chatbot Using RAG | Beginner | 5–6 days | [repo](https://github.com/Rakesh69/rag-03-website-chatbot) |
| 4 | AI Customer Support Agent Using RAG | Intermediate | 7–10 days | [repo](https://github.com/Rakesh69/rag-04-customer-support-agent) |
| 5 | AI SQL Database Assistant Using RAG | Intermediate | 7–8 days | [repo](https://github.com/Rakesh69/rag-05-sql-database-assistant) |
| 6 | **AI Research Paper Assistant** | Intermediate | 7–10 days | [repo](https://github.com/Rakesh69/rag-06-research-paper-assistant) |
| 7 | Multi-Tenant Enterprise RAG Platform | Advanced | 10–14 days | [repo](https://github.com/Rakesh69/rag-07-multi-tenant-enterprise-platform) |
| 8 | Agentic RAG Research Assistant | Advanced | 10–14 days | [repo](https://github.com/Rakesh69/rag-08-agentic-research-assistant) |
| 9 | Advanced RAG Evaluation & Optimization Platform | Advanced | 7–10 days | [repo](https://github.com/Rakesh69/rag-09-evaluation-optimization-platform) |
| 10 | Enterprise Multimodal RAG Platform | Expert | 15–20 days | [repo](https://github.com/Rakesh69/rag-10-multimodal-enterprise-platform) |

**Total estimated duration:** 76–102 days at ~2–3 hours/day.

⬅️ Previous: [05. AI SQL Database Assistant Using RAG](https://github.com/Rakesh69/rag-05-sql-database-assistant)  |  Next: [07. Multi-Tenant Enterprise RAG Platform](https://github.com/Rakesh69/rag-07-multi-tenant-enterprise-platform) ➡️
