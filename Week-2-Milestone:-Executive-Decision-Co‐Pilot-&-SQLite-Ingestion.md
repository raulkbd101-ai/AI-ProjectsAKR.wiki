# Week 2 Milestone: Executive Decision Co-Pilot & SQLite Ingestion

**Release scope:** JobG's v1.4 Week 2 implementation, merged to main through PR #9 on October 28, 2026.

## What shipped

Week 2 adds a local, human-governed job intake flow to the existing FastAPI and SQLite application. It accepts job details supplied by the user, provides explainable triage suggestions, retrieves related profile evidence locally, drafts outreach for review, and can save a discovered role. It does not scrape career sites, submit applications, send outreach, or make an automated hiring decision.

## Architecture

1. **User supplies job details** — company, title, job URL, description, and optional location/company details. The API validates the request with Pydantic.
2. **Rule-based triage** — title and description signals suggest Director, Architect, or TPM; domain tags and location preference are reported with reasons. These are suggestions for the candidate to review.
3. **Local evidence retrieval** — JobG's calls the local hybrid retrieval module against candidate-authored SQLite evidence. The local Ollama embedding model is nomic-embed-text; lexical and semantic relevance are retrieval signals, not a fit, qualification, or truth score. If managed retrieval cannot run, the API reports an error rather than silently treating lexical fallback as hybrid.
4. **Reviewable drafts** — technology bridges and a short LinkedIn outreach draft are returned for human review. The app does not send the message.
5. **Optional intake logging** — /api/add-job saves the vacancy with DISCOVERED status for review. Discovery is not an application and does not count as an application submission.

## SQLite tables

### companies_inventory

Stores a lightweight company record: company_name (unique, case-insensitive), domain, hq, vertical, company_size, tech_stack_json, careers_url, core_services_json, and source_provenance, plus timestamps. Existing local tables are upgraded additively so their rows are retained.

### application_tracker

Stores company/role details, job URL, location/work model, raw description, suggested persona, domain tags, triage output, retrieval output, bridge drafts, outreach draft, review status, and timestamps. The job URL is unique. The initial status is DISCOVERED; supported later statuses include REVIEWED, APPLIED, INTERVIEW, OFFER, REJECTED, and WITHDRAWN.

This table is separate from the legacy daily_applications table: finding a job does not count as applying to it.

## API endpoints

| Method | Endpoint | Behavior |
|---|---|---|
| POST | /api/triage-job | Validates and evaluates supplied job information; returns suggestions, evidence retrieval, bridge drafts, and outreach draft without saving a tracker entry. |
| POST | /api/add-job | Runs the same review workflow and saves a new discovered role; duplicate job URLs return a conflict response. No application or message is sent. |
| POST | /api/ingest-companies | Accepts a bounded batch of company records and upserts them into the local inventory. |

Interactive request schemas and responses are available at http://127.0.0.1:8000/docs when the local server is running.

## Local verification

From projects/JobG's/jobgs-engine in PowerShell:

    ./venv/Scripts/Activate.ps1
    python -m unittest discover -s tests -v
    python database.py
    python app.py

Use a valid test request in Swagger at /docs. For /api/add-job, verify the response reports saved: true, a tracking_id, and status: DISCOVERED; then confirm the row in SQLite. With hybrid retrieval enabled, verify retrieval_mode: hybrid and model_name: nomic-embed-text. If Ollama is unavailable, the managed API should return an explicit service error; do not record lexical fallback as a successful hybrid run.

## Governance and limitations

- Job descriptions are user-provided; this release does not crawl job boards or career websites.
- Persona, industry, and location results are rule-based suggestions, not authoritative classifications.
- Evidence claims are candidate-provided and should be reviewed and substantiated before reuse.
- Retrieval relevance is not a job-fit percentage, proficiency rating, or hiring prediction.
- Bridge and outreach text is draft-only and requires human review.
- The local SQLite database is not encrypted by the application; protect the device and keep private data and database files out of Git.
- Although the project roadmap uses the phrase “Multi-Agent Application Governor,” this milestone implements a rule-based co-pilot workflow, not autonomous agents.

## Related pages

- Home
- Week 1 Milestone: Local Vector Index & Hybrid RAG Search