# DeepLIT

DeepLIT is a literature-review machine for the moment when "I only need to read a few papers" turns into a small administrative state.

It ingests scientific papers, pulls metadata from OpenAlex, builds a knowledge graph, runs review workflows, and gives the user an AI assistant that can actually argue with the collection instead of just summarizing one PDF at a time.

![DeepLIT landing screen](docs/assets/deeplit-landing.png)

## What It Does

- Stores papers, PDFs, metadata, collections, and review history.
- Searches OpenAlex and imports scientific literature into a local workspace.
- Extracts evidence from papers with structured AI workflows.
- Clusters documents by topic and semantic similarity.
- Builds a Neo4j knowledge graph over articles, authors, keywords, and categories.
- Runs RAG over the user's own scientific corpus.
- Helps with screening, synthesis, and scientific writing tasks.

## The Weird Useful Bits

DeepLIT is not a "chat with your PDF" toy. The interesting part is orchestration:

- agents that decide which research tool to use,
- retrieval over user-owned paper collections,
- knowledge-graph context for relationship-aware exploration,
- background jobs for long document workflows,
- a frontend that tries to make systematic review work feel less like spreadsheet punishment.

## Stack

Backend:

- Python 3.12
- FastAPI
- MongoDB
- Neo4j
- LangChain / LangGraph-style agent workflows
- OpenAlex integration
- PDF and OCR processing

Frontend:

- React
- Vite
- vanilla CSS modules by domain
- dashboard, graph, review workflow, collection, and assistant views

## Repository Map

```text
.
|-- backend/
|   |-- app/
|   |   |-- ai_assistant/      # RAG, agents, routing, capabilities
|   |   |-- controllers/       # application orchestration layer
|   |   |-- models/            # Pydantic models
|   |   |-- repositories/      # persistence layer
|   |   |-- routers/           # FastAPI routes
|   |   |-- services/          # business logic and workflow services
|   |   `-- workers/           # background job processing
|   `-- requirements.txt
|
|-- frontend/
|   |-- src/
|   |   |-- api/               # typed-ish API wrappers
|   |   |-- components/        # reusable UI pieces
|   |   |-- context/           # auth, theme, collections
|   |   |-- pages/             # app screens
|   |   `-- styles/            # domain-organized CSS
|   `-- package.json
|
`-- docs/assets/               # screenshots and visual documentation
```

## Local Setup

Backend:

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

You will need local service configuration for MongoDB, Neo4j, model providers, and any optional document-processing services. The repository is structured as a development project, not a one-click SaaS demo.

## Why I Built It

Because scientific literature is too structured to be handled by a generic chatbot and too messy to be handled by a folder full of PDFs.

DeepLIT is my attempt at making the review process feel like software: searchable, inspectable, interruptible, and opinionated enough to be useful.

## Portfolio Note

This is a personal / academic project. Some edges are rough, some workflows are experimental, and that is part of the point: it shows the system growing from "a pile of papers" into a research workspace with agents, retrieval, graphs, and a UI around the chaos.
