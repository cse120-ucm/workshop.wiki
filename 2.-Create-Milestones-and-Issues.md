We will use these milestones and issue for the second part of this workshop next week.

## Steps:
1. Create the milestones in the GitHub repository
2. Create issues for each milestone using appropriate templates.
3. Show project board and how to link issues to the project board.
4. Assign issues

## Milestone 1: Project Scaffolding

This milestone focuses on setting up the initial project structure, including a FastAPI backend with a health check endpoint, basic tests, CI/CD integration, and Docker support.

### Issue 1 (Feature Request) - Initial FastAPI App
**Summary:** Create initial FastAPI app with a single /health endpoint for uptime checks.

**Motivation / Rationale:** Establishes an executable service anchor for CI, tests, future UI integration.

**Proposed Implementation:** 
- [ ] Add `app/main.py` with FastAPI instance `Average Workshop API`; 
- [ ] `/health` returns {"status":"ok"}. No extra routes.
- [ ] Service runs `uvicorn app.main:app` and curl returns expected JSON.

### Issue 2 (Task) - Add first tests

**Objective:** Add pytest ensuring `/health` returns 200 + exact JSON.

**Details / Subtasks:**
- [ ] Create `tests/test_health.py`
- [ ] Use TestClient
- [ ] Assert status + JSON

**Acceptance Criteria:** Test passes locally; fails if contract changes.

### Issue 3 (Task) - Introduce CI and Docker

**Objective:** Introduce CI workflow and Dockerfile for baseline.

**Details / Subtasks:**
- [ ] Add GitHub Actions workflow (lint, type, test) on PR
- [ ] Add minimal Dockerfile (python:3.11-slim, uv install, run uvicorn)
- [ ] Add GitHub Actions job to build and publish Docker image

**Acceptance Criteria:** 
- [ ] CI passes on PR
- [ ] Docker image builds successfully

### Issue 4 (Feature Request) - Add NiceGUI Shell

**Summary:** Add NiceGUI shell with the website title and subtitle at root page.

**Motivation / Rationale:** Establish UI integration boundary before adding logic.

**Proposed Implementation:** Add NiceGUI to the project, create a main page with a title and subtitle using NiceGUI components.

## Milestone 2: Average Calculation

This milestone focuses on implementing the core functionality of calculating the average of user-provided numeric tokens.

### Issue 5 (Feature Request) - Average Calculation Form

**Summary:** Add form for users to input comma/space separated numeric tokens, compute average.

**Motivation / Rationale:** Introduces interactive computation; core learning objective.

**Proposed Implementation:** Parse tokens by splitting on commas then spaces; convert to float; display mean; no non-numeric guard yet.
