# Week 4 Milestone: Executive Dashboard, Lifecycle & FinOps Analytics

## Milestone summary

Week 4 completes JobG's first four-week local MVP build: an executive job-search dashboard, human-managed opportunity lifecycle, multidimensional prioritization, activity analytics, and offline export. This closes the planned Week 4 milestone and v1.6 release; it does not mean the longer-term product roadmap is finished.

## Architecture

- **FastAPI** serves the dashboard, tracker, lifecycle update, and export routes.
- **SQLite** is the local source of truth for companies, opportunities, current status, job details, profile-coverage metadata, evidence retrieval, transferable bridge drafts, and outreach drafts.
- **Jinja2** renders the responsive slate/sky-blue dashboard and tracker.
- **Local RAG** can attach retrieved evidence to tracked opportunities. Retrieval relevance is informational and is not a job-fit probability, proficiency rating, or hiring prediction.
- **Human review** remains responsible for state changes and all external application or outreach actions.

## Application lifecycle

The tracker supports guarded status transitions across:

`DISCOVERED → USER_REVIEWED → APPLIED → INTERVIEWING → OFFER`

Roles may also be marked `REJECTED`, `WITHDRAWN`, or `ARCHIVED`; `ARCHIVED` is terminal. Legacy values `REVIEWED` and `INTERVIEW` are migrated to `USER_REVIEWED` and `INTERVIEWING` without discarding existing rows. The database stores current status, not a full status-change event history.

## Filtering and prioritization

The tracker filters by:

- Persona: Director, Architect, TPM, or Unclear.
- Domain: Fintech, Banking, Data/AI, or Startups.
- Lifecycle status and search text across company, role, and location.
- Minimum/maximum profile keyword coverage and RAG relevance.
- Sort by newest, relevance, profile coverage, or company name.

Coverage is literal saved-profile term coverage. RAG relevance is the highest saved evidence retrieval score. Neither is a calibrated suitability or hiring score.

## Dashboard and FinOps metrics

Dashboard widgets show total tracked roles, active outreach drafts, current status counts, roles logged today, remaining daily slots, and progress toward the 10-role daily cap. The cap counts roles logged through the human-reviewed workflow; it does not validate that an external application was submitted.

Applied, interview, and offer ratios are current-status snapshots. They are not historical cohort conversion rates because transition events are not yet stored.

## Offline exports

- `GET /export/applications?format=markdown`
- `GET /export/applications?format=json`

Exports include tracked role details, saved evidence matches, bridge drafts, and outreach drafts. Evidence marked confidential has its claim text redacted. Export files contain sensitive career information and should be stored accordingly.

## Human-in-the-loop and privacy

- JobG's does not automatically submit applications or send outreach messages.
- Outreach and transferable bridge text are drafts for candidate review.
- Lifecycle updates are validated against allowed transitions.
- The local application has no user login. Keep the development server bound to `127.0.0.1` and do not expose it to untrusted networks.

## Verification and release

- **Local test suite:** 34 tests passed before publishing the Week 4 branch.
- **Release:** v1.6, tagged on the merged PR #12 commit `306a66ae986a791344c0d2f9622506e82045cd1f`.
- **Release branch:** `release/v1.6-dashboard-and-analytics`.

The local work also passed Python compilation and `git diff --check`. A local FastAPI TestClient smoke test was unavailable because the optional `httpx` dependency was missing; route-level tests and OpenAPI route verification passed.

## Project closure and next steps

The initial four-week MVP milestone is complete: local evidence organization, hybrid retrieval, rule-based triage, guarded job tracking, analytics, and offline reporting are documented and versioned through v1.6. The next phase should be planned as new work with its own acceptance criteria and release, for example status-history analytics, a reviewed global company-data ingestion strategy, or carefully governed AI-assisted drafting. Web scraping, fully autonomous applications, and production hosting are not delivered by this milestone.
