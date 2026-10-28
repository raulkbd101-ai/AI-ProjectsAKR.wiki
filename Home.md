# JobG's — Executive Career & Job Application Engine

JobG's is a personal executive career platform for organizing career evidence, evaluating manually supplied job descriptions, and preparing targeted application materials.

The local MVP keeps the candidate in control with evidence-based retrieval, explainable triage suggestions, and human review. It does not submit applications or send messages automatically.

## Architecture principles

### Local-first processing
Candidate evidence and retrieval data stay in a local SQLite database. Semantic embeddings are generated locally through Ollama for evidence retrieval, so profile content does not need to be sent to a hosted AI service for this workflow.

### Cost-aware FinOps
Local keyword search and embedding-based retrieval avoid per-query hosted-model charges. Any future smart-routing layer should reserve hosted models for tasks where they add value and only with clear data handling, cost, and approval behavior.

### Human review
The system presents evidence, triage reasons, and drafts for review. Retrieval relevance is not a job-fit score, proficiency rating, or hiring prediction; claims are candidate-provided and should be substantiated before reuse.

## Executive personas

JobG's organizes evidence and application materials around three target tracks:

- **Director / Senior Director** — organizational leadership, strategy, platform transformation, and measurable business outcomes.
- **Senior Platform Architect** — cloud and platform architecture, technical governance, security, reliability, and modernization.
- **Principal TPM / Delivery Lead** — complex program delivery, cross-functional execution, stakeholder alignment, and delivery governance.

Persona labels help organize and retrieve evidence. They do not independently verify a claim or determine whether a candidate is qualified for a role.

## Current foundation

The local application uses FastAPI for its web interface and API, SQLite for profile, company inventory, and role-tracking data, and Python modules for transparent triage and local hybrid evidence retrieval. Job intake uses manually supplied job details. Outreach and technology bridges are drafts; no messages are sent and no applications are submitted automatically.

- [Week 1 — Local Vector Index & Hybrid RAG Search](Week-1-Milestone)
- [Week 2 — Executive Decision Co-Pilot & SQLite Ingestion](Week-2-Milestone:-Executive-Decision-Co%E2%80%90Pilot-&-SQLite-Ingestion)
- [Week 3 — Persona Switcher & Advanced Tech Bridges](Week-3-Milestone:-Persona-Switcher-&-Advanced-Tech-Bridges)
- [Week 4 — Executive Dashboard, Lifecycle & FinOps Analytics](Week-4-Milestone:-Executive-Dashboard,-Lifecycle-&-FinOps-Analytics)

## Roadmap and project status

The initial four-week MVP roadmap is complete and documented through the **v1.6** release. Week 4 delivered the dashboard, guarded opportunity lifecycle, multidimensional filters, activity analytics, and offline exports.

This closes the initial MVP milestone, not the broader JobG's product vision. Any future phase—such as historical status-event analytics, data-source ingestion, or additional AI-assisted workflows—will be planned separately with its own scope, acceptance criteria, and release. Automated job scraping, autonomous applications, and production hosting are not part of the completed MVP.
