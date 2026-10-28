# JobG's — Executive Career & Job Application Engine

JobG's is a personal executive career platform for organizing career evidence, evaluating job descriptions, and preparing targeted application materials.

The long-term vision is an autonomous job-search engine. The current foundation keeps the candidate in control: it supports evidence-based matching and human review rather than submitting applications automatically.

## Architecture principles

### Local-first processing

Candidate evidence and retrieval data stay in a local SQLite database. Semantic embeddings are generated locally through Ollama, so profile content does not need to be sent to a hosted AI service for the Week 1 search workflow.

### Cost-aware FinOps

Local keyword search and embedding-based retrieval avoid per-query hosted-model charges. A future smart-routing layer can reserve paid frontier models for tasks where their added reasoning is useful, such as carefully reviewed resume tailoring.

### Smart token routing

The intended design uses the least costly suitable method for each task:

1. Use local search to retrieve relevant evidence.
2. Present the retrieved evidence for human review.
3. Route only selected, higher-value tasks to an external model when needed and authorized.

Any future external-model integration should make its data handling, cost, and approval behavior clear.

## Executive personas

JobG's organizes evidence and application materials around three target tracks:

- **Director / Senior Director** — organizational leadership, strategy, platform transformation, and measurable business outcomes.
- **Senior Platform Architect** — cloud and platform architecture, technical governance, security, reliability, and modernization.
- **Principal TPM / Delivery Lead** — complex program delivery, cross-functional execution, stakeholder alignment, and delivery governance.

Persona labels help organize and retrieve evidence. They do not independently verify a claim or determine whether a candidate is qualified for a role.

## Current foundation

The local application uses FastAPI for its web interface, SQLite for profile and application data, and a Python hybrid retrieval tool for evidence search. The Week 1 milestone is documented in [Week 1 — Local Vector Index & Hybrid RAG Search](Week-1-Milestone).

## Roadmap

**Weeks 2–4 are planned and will be documented as they are implemented:**

- Multi-Agent Application Governor
- Form Automation
- Model Context Protocols (MCP)

These are roadmap items, not completed capabilities.