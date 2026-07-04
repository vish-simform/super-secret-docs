# Gnosis — Backend Requirements

> **Stack**: FastAPI · PostgreSQL 15+ · JWT Auth · Docker Compose  
> **Full API Spec**: [`api-spec.md`](./api-spec.md) — endpoint details, request/response shapes, JSON contracts  
> **DB Schema**: [`gnosis-schema.dbml`](./gnosis-schema.dbml) — 13 tables, ready for Alembic migration  
> **Architecture Context**: [`tech-spec-base.md`](../tech-spec-base.md)

---

## What We Need

A FastAPI backend serving the REST API defined in [`api-spec.md`](./api-spec.md). The frontend team is building in parallel against this spec — the sooner endpoints are live (even with hardcoded/seed data), the sooner we can integrate.

**27 endpoints total** — see the [endpoint summary table](./api-spec.md#appendix-c--endpoint-summary) in the API spec.

---

## Critical Path — What Frontend Is Blocked On

These are what the frontend team will hit first. Everything else can come after.

1. **Auth flow** — `POST /auth/register`, `/login`, `/refresh`, `/logout`
2. **User profile** — `GET /users/me`, `PUT /users/me/profile` (UPSERT)
3. **Course listing & detail** — `GET /courses`, `GET /courses/{slug}`, `GET /courses/{id}/submodules`
4. **Submodule content** — `GET /submodules/{slug}` (resolves active `content_version` with JSONB specs)
5. **Seed data** — at least 2 courses with modules, submodules, and content versions populated. Use the fixture JSONs from [`playground/data/fixtures/`](../../playground/data/fixtures/) as `visualization_spec` values.

Once those are up, frontend can build all the read-only pages. The write endpoints (progress, challenge, pipeline, admin) can land after.

---

## Key Implementation Details

Things that aren't obvious from the API spec alone:

### Resource Identifiers
- **Slugs** for all public GET endpoints (courses, submodules)
- **UUIDs** for all write/mutation endpoints (progress, challenge, pipeline, admin)
- Frontend gets UUIDs from initial GET responses

### Error Shape
All errors must follow:
```json
{ "error": { "code": "NOT_FOUND", "message": "...", "details": [] } }
```
Wrap FastAPI's default `RequestValidationError` — don't expose raw Pydantic errors.

### Progress Sync (`PUT /progress/submodules/{id}`)
- **UPSERT** semantics — create on first interaction, update on subsequent
- `video_watch_pct`, `last_video_position`, `diagram_completed` → **overwrite** (absolute)
- `time_spent_delta_secs` → **additive** (increment)
- Auto-resolve `content_version_id` to the active version
- Auto-set `is_completed` when: `video_watch_pct >= 90` AND (`diagram_completed` OR `best_challenge_score >= passing_score`)

### Challenge Scoring (Server-Side)
- Compare `submitted_answer` against `challenge_spec.solution_edges` and `challenge_spec.solution_nodes`
- Edge accuracy (70% weight) + node placement (30% weight) = final score
- Pass threshold from `challenge_spec.rules.passing_score` (default 70)
- Update `user_progress.best_challenge_score` atomically

### On-Demand Generation (`POST /pipeline/generate`)
- **5 credits per user** — return `429` when exhausted
- Creates `pipeline_jobs` row with `status = 'queued'`
- On completion: job response includes `result.submodule_id` + `result.submodule_slug`
- Actual AI pipeline integration is separate — just build the job management infrastructure for now

### Content Version Invariant
Only one `content_version` per submodule can have `is_active = true`. Enforce via:
```sql
CREATE UNIQUE INDEX ON content_versions (submodule_id) WHERE is_active = true;
```

### Denormalized Fields (Intentional)
- `submodules.course_id` — auto-populate from parent module on creation
- `user_progress.course_id`, `user_progress.module_id` — for query performance
- `challenge_attempts.course_id` — same

### CORS
Allow `http://localhost:3000` (frontend dev server).

---

## JSON Contracts

The `visualization_spec` and `challenge_spec` JSONB structures are fully documented in the API spec:
- [**Appendix A — VisualizationSpec**](./api-spec.md#appendix-a--visualizationspec-json-contract) — nodes, edges, steps for React Flow
- [**Appendix B — ChallengeSpec**](./api-spec.md#appendix-b--challengespec-json-contract) — given nodes, draggable nodes, solution edges, scoring rules

The backend doesn't need to understand the JSON internals — just store/serve them as JSONB. The only place the backend parses the JSON is in the **challenge scoring engine** (reading `solution_edges`, `solution_nodes`, `rules.passing_score`).

---

## Seed Data Reference

Use these fixture JSONs as `visualization_spec` values when seeding `content_versions`:

```
playground/data/fixtures/
├── read-through-cache.json    (system-design)
├── event-loop.json            (concept)
├── binary-search-tree.json    (data-structure)
└── merge-sort.json            (algorithm)
```

---

## Backlog / Cross-Team Items

Not blocking, but will need coordination:

- **Pipeline callback**: How does the AI pipeline notify the backend when a job completes? (callback URL? worker queue?)
- **Object storage**: MinIO vs S3 — depends on VM constraints
- **Scoring weights**: Current 70/30 split is a starting point — AI team may want to adjust after testing
- **Credit tracking**: Simple counter in `user_profiles` or separate table — your call
- **SSE/WebSocket**: Pipeline polling → real-time updates (stretch goal)
