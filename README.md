# Gnosis — Documentation Hub

> Single source of truth for specs, schemas, and coordination across the Gnosis project.

Gnosis is an **AI-powered interactive learning platform** that teaches technical concepts (system design, algorithms, data structures) through AI-generated videos, step-by-step interactive diagrams, and drag-and-drop challenges.

---

## Repo Structure

```
docs/
├── README.md                          ← you are here
├── tech-spec-base.md                  ← start here — project overview & architecture
│
├── backend/
│   ├── api-spec.md                    ← REST API spec (27 endpoints, full contracts)
│   ├── backend-delegation.md          ← backend team requirements & priorities
│   └── gnosis-schema.dbml             ← database schema (13 tables, DBML format)
│
├── frontend/
│   └── frontend-spec.md              ← frontend spec (pages, wireframes, types, API mapping)
│
└── ai/                                ← AI pipeline docs (TBD)
```

---

## Quick Navigation — What Should I Read?

### Everyone (start here)

| Doc | What it covers |
|---|---|
| [`tech-spec-base.md`](./tech-spec-base.md) | Project overview, system architecture (3-repo split), data flow, team responsibilities, open decisions |

### 🎨 Frontend Team

| Doc | What it covers |
|---|---|
| [`frontend/frontend-spec.md`](./frontend/frontend-spec.md) | **Your primary spec.** Route map, page-by-page requirements with ASCII wireframes, full TypeScript types, API-to-page mapping, progress sync protocol, component inventory, file structure, implementation phases |
| [`backend/api-spec.md`](./backend/api-spec.md) | API contract reference — request/response shapes, error format, Appendix A (VisualizationSpec) & B (ChallengeSpec) JSON contracts |

**Key sections in the frontend spec:**
- Section 2 Route Map—all 18 routes with auth/role guards
- Section 4 Page Specifications—9 pages with wireframes and requirements
- Section 7 Data Types—copy-paste-ready TypeScript interfaces
- Section 8 API-to-Page Mapping—quick reference table
- Section 9 Progress Sync Protocol—debouncing strategy and field semantics
- Section 13 File Structure—suggested Next.js App Router layout
- Section 14 Implementation Priority—4-phase plan (Phase 1 needs no backend)

### ⚙️ Backend Team

| Doc | What it covers |
|---|---|
| [`backend/backend-delegation.md`](./backend/backend-delegation.md) | **Your primary spec.** Critical path (what frontend is blocked on), key implementation details, JSON contract pointers, seed data reference |
| [`backend/api-spec.md`](./backend/api-spec.md) | Full API spec — 27 endpoints, conventions (slug vs UUID), error shape, pagination strategy, CORS config, Appendix C endpoint summary table |
| [`backend/gnosis-schema.dbml`](./backend/gnosis-schema.dbml) | Database schema — 13 tables in DBML format, ready for Alembic migration |

**Critical path from the backend delegation doc:**
1. Auth flow (`/auth/*`)
2. User profile (`/users/me`)
3. Course listing & detail (`/courses/*`)
4. Submodule content (`/submodules/{slug}`)
5. Seed data (at least 2 courses with content)

### 🧠 AI Team

| Doc | What it covers |
|---|---|
| [`backend/api-spec.md` — Appendix A](./backend/api-spec.md#appendix-a--visualizationspec-json-contract) | VisualizationSpec JSON contract — the exact shape your pipeline must output for interactive diagrams |
| [`backend/api-spec.md` — Appendix B](./backend/api-spec.md#appendix-b--challengespec-json-contract) | ChallengeSpec JSON contract — drag-and-drop challenge configuration format |
| [`tech-spec-base.md`](./tech-spec-base.md) | Architecture context — how your pipeline output flows through the backend to the frontend |

> The `ai/` directory is reserved for AI pipeline documentation. Add your pipeline specs, prompt templates, and output format docs here.

---

## Related Repositories

| Repo | Purpose | Tech |
|---|---|---|
| **gnosis-fe** | Frontend application (landing page + app) | Next.js 16, Tailwind v4, React Flow |
| **gnosis-be** | Backend API server | FastAPI, PostgreSQL, JWT |
| **gnosis-ai** | AI content generation pipeline | Python, LangChain, LangGraph, Revideo |

---

## Cross-Team Dependencies & Open Items

### Backend needs from Frontend
- Final JSON schema definitions for `VisualizationSpec` and `ChallengeSpec` ✅ *(done — see API spec appendices)*
- Design tokens (colors, fonts) for AI video pipeline alignment

### Frontend needs from Backend
- [ ] `GET /admin/courses` endpoint (admin needs to see drafts/archived courses)
- [ ] `generation_credits_remaining` field on `GET /users/me` response
- [ ] Seed data — 2+ courses with modules, submodules, and content versions
- [ ] CORS configured for `http://localhost:3000`

### Frontend needs from AI Team
- [ ] 2–3 fixture `visualization_spec` JSONs for React Flow development
- [ ] 1+ fixture `challenge_spec` JSON for challenge mode development
- [ ] Video format confirmation (MP4/H.264 expected)

---

## Conventions

- **Docs format**: Markdown with GitHub Flavored Markdown extensions
- **Schema format**: [DBML](https://dbml.dbdiagram.io/) — render with dbdiagram.io or VS Code extension
- **API spec style**: Endpoint → body → response → error table → implementation notes
- **Branching**: `main` is the canonical branch for all docs
