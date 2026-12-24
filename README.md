# DebtScope

A 4-person Project-Based Learning (PBL, 5th semester) platform exploring how teams can prioritize technical debt using defect risk, business impact, and remediation effort rather than static code warnings alone.

## My Role

- **Team Lead / Coordinator** across a 4-member team (`docs/GROUP_CONTRIBUTION_MATRIX.md`).
- Defined the cross-team handoff contract connecting four independent tracks: data pipeline, defect-risk modeling, prioritization backend, and web dashboard.
- Owned milestone alignment, documentation structure, review mapping (`docs/PRESENTATION_MAPPING.md`), and the scoring/prioritization scope.

> **Attribution note:** Code across `backend/`, `data_pipeline/`, `ml_engine/`, and `frontend/` reflects team deliverables and assisted prototyping. I am documenting this project from a Project Management and delivery perspective rather than claiming sole authorship of the implementation code.

## Problem and Scope

Static analysis tools flag thousands of code issues without helping a team decide which ones actually matter this sprint. DebtScope splits the problem into four tracks:

1. **Data pipeline (`data_pipeline/`):** Ingests and cleans repository history using a Bronze/Silver/Gold lakehouse layout with data quality checks.
2. **Risk model (`ml_engine/`):** Estimates defect probability and exposes factor explanations.
3. **Decision engine (`backend/`):** Combines risk, business impact, urgency, and effort into a ranked priority score and quadrant matrix.
4. **Dashboard (`frontend/`):** Displays prioritized debt items, project health summaries, and simulated what-if views.

The primary empirical dataset referenced in documentation is *The Technical Debt Dataset* (Lenarduzzi et al., PROMISE '19). Sandbox/demo modes use synthetic or mock integrations so reviewers do not need live third-party credentials.

## Key Management Artifacts

- [Project Case Study](docs/case-study.md) — Problem framing, track coordination, trade-offs, and retrospective.
- [Group Contribution Matrix](docs/GROUP_CONTRIBUTION_MATRIX.md) — Subsystem ownership, inter-member contracts, and deliverables checklist.
- [Presentation Mapping](docs/PRESENTATION_MAPPING.md) — Slide-to-module review plan across all four team members.
- [Architecture Overview](docs/ARCHITECTURE_MASTER.md) · [API Contract](docs/API_CONTRACT.md) · [Data Schema](docs/DATA_SCHEMA.md)
- [ML Model Specification](docs/ML_MODEL_SPECIFICATION.md) · [Scoring Formula](docs/MATHEMATICAL_FORMULA.md) · [Google Auth Spec](docs/google_auth_specification.md)

## Repository Structure

```text
debtscope/
├── backend/          FastAPI service, prioritization logic, tests, .env.example
├── data_pipeline/    Ingestion and Medallion transformation scripts
├── docs/             Case study, team matrix, architecture and API specs
├── frontend/         React + Vite dashboard UI
├── members/          Per-member module summaries and review notes
├── ml_engine/        Model training and explainability scripts
└── scripts/          Local launchers and packaging scripts
```

## Local Setup (Reference)

Copy `backend/.env.example` to `backend/.env` before running with custom settings. Never commit real credentials.

```bash
# Backend
pip install -r requirements.txt
uvicorn backend.main:app --reload --port 8000

# Frontend
cd frontend && npm install && npm run dev
```

Windows helper scripts live under `scripts/` (`scripts/run_project.bat` and `scripts/run_project.ps1`).
