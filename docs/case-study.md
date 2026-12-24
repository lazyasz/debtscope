# Case Study: DebtScope (4-Person PBL Team)

## Context

- **Setting:** 5th-semester Project-Based Learning (PBL) capstone.
- **Team size:** 4 members (`Adesh`, `Dhruv`, `Jiya`, `Vaishnavi`).
- **Role:** Team Lead — scope definition, cross-track handoff contracts, review preparation, and decision-engine specification.

## Problem

Engineering teams often sit on long backlogs of static-analysis warnings with no shared way to rank them against release deadlines or customer impact. We set out to demonstrate a prioritization workflow that bridges raw repository data and sprint-level decisions.

## How the Work Was Divided

Rather than having four people edit the same files simultaneously, we split the project by clear interface boundaries:

1. **Data engineering (`data_pipeline/`):** Produced structured, validated feature tables for downstream consumption.
2. **ML modeling (`ml_engine/`):** Consumed feature tables and output defect-risk probabilities and feature explanations.
3. **Prioritization backend (`backend/`):** Combined technical metrics, ML risk, and business weights behind a documented REST API contract (`docs/API_CONTRACT.md`).
4. **Dashboard frontend (`frontend/`):** Rendered API outputs into priority quadrants, hotspot views, and review screens.

See [GROUP_CONTRIBUTION_MATRIX.md](GROUP_CONTRIBUTION_MATRIX.md) for the exact ownership table and [PRESENTATION_MAPPING.md](PRESENTATION_MAPPING.md) for how each review slide mapped to a team member.

## Key Scope & Trade-off Decisions

- **API contract first:** Agreeing on JSON inputs/outputs between the backend and frontend let tracks progress independently instead of blocking on each other.
- **Sandbox integration mode:** Third-party integrations (GitHub, Jira, Notion) include mock/sandbox fallbacks so demos never depend on live OAuth credentials or expose secrets.
- **Academic dataset vs. live repos:** Core historical validation uses a published academic dataset; live repository scanning is framed as an exploratory prototype.

## Retrospective

- **What worked:** Splitting into four tracks with explicit artifacts made integration reviews predictable and gave every team member clear ownership.
- **What I would improve next time:**
  - Keep root folders tidy from Sprint 1 instead of cleaning build artifacts and helper scripts later.
  - Sanitize demo profiles and mock tokens before the first commit rather than in a cleanup pass.
  - Scope down extra features (like secondary integrations) earlier so validation and testing receive more attention before reviews.
  - Maintain smaller, sprint-aligned documentation instead of large multi-topic spec dumps.
