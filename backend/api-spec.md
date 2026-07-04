# Gnosis — REST API Specification (v1)

> **Audience**: Backend team (FastAPI + PostgreSQL)  
> **Schema Reference**: [`gnosis-schema.dbml`](./gnosis-schema.dbml)  
> **Tech Spec**: [`tech-spec-base.md`](../tech-spec-base.md)  
> **JSON Contracts**: See [Appendix A](#appendix-a--visualizationspec-json-contract) and [Appendix B](#appendix-b--challengespec-json-contract)

---

## Conventions

### Base URL
```
/api/v1
```

### Authentication
All protected routes require a Bearer token in the `Authorization` header:
```
Authorization: Bearer <JWT_ACCESS_TOKEN>
```

### Resource Identifiers — Slug vs UUID

| Context | Use | Example |
|---|---|---|
| **Public read endpoints** (GET) | **Slug** — SEO-friendly, human-readable | `GET /courses/system-design` |
| **Write / mutation endpoints** (PUT, POST) | **UUID** — unambiguous, from prior GET responses | `PUT /progress/submodules/550e8400-...` |
| **Nested list endpoints** | **UUID** — used as a parent filter | `GET /courses/550e8400-.../submodules` |

> The frontend obtains UUIDs from the initial `GET` responses and uses them for all subsequent writes.

### Pagination
**No pagination for v1.** All list endpoints return the full result set. Course catalog is expected to stay under 50 items during the hackathon. If this assumption changes, we will add offset-based pagination (`?page=1&page_size=20`) with a `{ data, total, page, page_size }` envelope.

### Error Responses

All errors follow a consistent shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description of the error.",
    "details": [
      { "field": "email", "message": "Email is required." }
    ]
  }
}
```

| Status | Code | When |
|---|---|---|
| `400` | `BAD_REQUEST` | Malformed request body or params |
| `401` | `UNAUTHORIZED` | Missing or expired JWT |
| `403` | `FORBIDDEN` | Valid JWT but insufficient role |
| `404` | `NOT_FOUND` | Resource does not exist |
| `409` | `CONFLICT` | Duplicate (e.g., email already registered) |
| `422` | `VALIDATION_ERROR` | Request body fails schema validation |
| `429` | `RATE_LIMITED` | On-demand generation credit exhausted |
| `500` | `INTERNAL_ERROR` | Unexpected server error |

> **FastAPI Note**: Use a custom exception handler to wrap FastAPI's default `RequestValidationError` into this shape. Do not expose raw Pydantic errors.

### CORS

Backend must configure CORS to allow:
- `http://localhost:3000` (dev)
- Production frontend domain (TBD)

---

## 1. Authentication (`/auth`)

### `POST /auth/register`
Register a new learner account.

- **Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "display_name": "John Doe"
}
```
- **Response `201 Created`:**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "display_name": "John Doe",
    "role": "learner"
  },
  "tokens": {
    "access_token": "eyJ...",
    "refresh_token": "eyJ..."
  }
}
```
- **Errors**: `409 CONFLICT` if email already registered, `422` if body invalid.

---

### `POST /auth/login`
Authenticate an existing user.

- **Body:** `{ "email", "password" }`
- **Response `200`:** Same shape as register.
- **Errors**: `401` if credentials invalid.

---

### `POST /auth/refresh`
Get a new access token using a refresh token.

- **Body:** `{ "refresh_token": "eyJ..." }`
- **Response `200`:**
```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ..."
}
```
- **Errors**: `401` if refresh token is invalid, expired, or revoked.

> **Implementation note**: Rotate the refresh token on every use (issue new one, revoke old one). Store hashed tokens in the `refresh_tokens` table.

---

### `POST /auth/logout`
Revoke the refresh token.

- **Body:** `{ "refresh_token": "eyJ..." }`
- **Response `200`:** `{ "message": "Logged out successfully" }`

---

## 2. Users & Onboarding (`/users`)

### `GET /users/me` 🔒
Get current authenticated user's details and profile.

- **Response `200`:**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "display_name": "John Doe",
  "role": "learner",
  "profile": {
    "tech_preferences": ["databases", "caching"],
    "learning_goals": "Master system design concepts",
    "experience_level": "intermediate",
    "preferred_topics": ["distributed-systems"],
    "onboarding_completed": true
  }
}
```

> If `profile` is `null`, the user hasn't completed onboarding — frontend redirects to onboarding flow.

---

### `PUT /users/me/profile` 🔒
Create or update user profile. Used during onboarding and profile settings.

- **Semantics**: **UPSERT** — creates `user_profiles` row on first call, updates on subsequent calls.
- **Body:**
```json
{
  "tech_preferences": ["databases", "caching"],
  "learning_goals": "Master system design concepts",
  "experience_level": "intermediate",
  "preferred_topics": ["distributed-systems"],
  "onboarding_completed": true
}
```
- **Response `200`:** Updated profile object.

---

## 3. Core Content — Read Endpoints (`/courses`)

### `GET /courses`
List all published courses. Returns full result set (no pagination).

- **Query Params (all optional):**
  - `?category=System Design` — filter by category
  - `?difficulty=intermediate` — filter by difficulty level
  - `?tag=caching` — filter by tag name
- **Response `200`:**
```json
[
  {
    "id": "uuid",
    "title": "System Design",
    "slug": "system-design",
    "description": "Learn how to design large-scale systems.",
    "thumbnail_url": "https://storage.../thumbnail.jpg",
    "category": "System Design",
    "difficulty": "intermediate",
    "tags": ["networking", "databases", "caching"],
    "module_count": 5,
    "created_at": "2026-07-04T00:00:00Z"
  }
]
```

> Only returns courses with `status = 'published'`. Sorting by `sort_order ASC`.

---

### `GET /courses/{course_slug}`
Get full course overview with nested modules and submodules.

- **Response `200`:**
```json
{
  "id": "uuid",
  "title": "System Design",
  "slug": "system-design",
  "description": "...",
  "thumbnail_url": "https://storage.../thumbnail.jpg",
  "category": "System Design",
  "difficulty": "intermediate",
  "tags": ["networking", "databases", "caching"],
  "modules": [
    {
      "id": "uuid",
      "title": "Caching Mechanisms",
      "slug": "caching-mechanisms",
      "summary_md": "## Overview\nCaching is...",
      "sort_order": 0,
      "submodules": [
        {
          "id": "uuid",
          "title": "Read-Through Cache",
          "slug": "read-through-cache",
          "estimated_minutes": 10,
          "sort_order": 0
        }
      ]
    }
  ]
}
```

> Only includes modules and submodules with `status = 'published'`. Sorted by `sort_order ASC`.

---

### `GET /courses/{course_id}/submodules`
**Flat list** of all submodules across all modules for a course. Optimized for progress dashboards — avoids deep nesting.

- **Response `200`:**
```json
[
  {
    "id": "uuid",
    "module_id": "uuid",
    "module_title": "Caching Mechanisms",
    "title": "Read-Through Cache",
    "slug": "read-through-cache",
    "estimated_minutes": 10,
    "sort_order": 0
  }
]
```

> Uses the denormalized `course_id` on the `submodules` table — no JOINs through `modules`.

---

## 4. Submodule Content (`/submodules`)

### `GET /submodules/{submodule_slug}`
Get submodule details and its **active** content version.

- **Response `200`:**
```json
{
  "id": "uuid",
  "title": "Read-Through Cache",
  "slug": "read-through-cache",
  "summary_md": "## Read-Through Cache\nIn a read-through pattern...",
  "estimated_minutes": 10,
  "module": {
    "id": "uuid",
    "title": "Caching Mechanisms",
    "slug": "caching-mechanisms"
  },
  "course": {
    "id": "uuid",
    "title": "System Design",
    "slug": "system-design"
  },
  "content": {
    "content_version_id": "uuid",
    "version_number": 1,
    "video_url": "https://storage.../read-through-cache.mp4",
    "video_duration_secs": 180,
    "visualization_spec": { },
    "challenge_spec": { }
  }
}
```

> `content` resolves to the row in `content_versions` where `is_active = true` for this submodule.  
> The `visualization_spec` and `challenge_spec` objects follow the JSON contracts in Appendix A and B below.  
> Returns `404` if submodule not found or not published. Returns `content: null` if no active content version exists yet.

---

## 5. User Progress & Telemetry (`/progress`)

### `GET /progress/courses/{course_id}` 🔒
Get the authenticated user's progress for a specific course.

- **Response `200`:**
```json
{
  "course_id": "uuid",
  "total_submodules": 12,
  "completed_submodules": 5,
  "completion_pct": 41.67,
  "submodules": [
    {
      "submodule_id": "uuid",
      "submodule_title": "Read-Through Cache",
      "video_watch_pct": 95.0,
      "diagram_completed": true,
      "best_challenge_score": 85.0,
      "challenge_attempts": 3,
      "is_completed": true,
      "total_time_spent_secs": 600
    }
  ]
}
```

> Uses denormalized `course_id` on `user_progress` — no JOINs through modules.  
> `completion_pct` is computed as `completed_submodules / total_submodules * 100`.  
> Submodules with no progress record are included with default zeroed values.

---

### `PUT /progress/submodules/{submodule_id}` 🔒
Sync video watch time, diagram interaction, and time spent. Called periodically by the frontend (debounced, every ~30s or on pause/tab-switch).

- **Semantics**: **UPSERT** — creates a progress row on first interaction, updates on subsequent calls.
- **Field semantics**:
  - `video_watch_pct`, `last_video_position`, `diagram_completed` → **absolute values** (overwrite)
  - `time_spent_delta_secs` → **additive** (increment `total_time_spent_secs`)
- **`content_version_id` resolution**: Backend auto-resolves to the currently active content version on first interaction. Progress is **retained** across content version changes (no reset).

- **Body:**
```json
{
  "video_watch_pct": 45.5,
  "last_video_position": 120,
  "diagram_completed": true,
  "time_spent_delta_secs": 30
}
```
- **Response `200`:** Updated `user_progress` object.

> **Completion logic**: Backend auto-sets `is_completed = true` and `completed_at = now()` when `video_watch_pct >= 90` AND (`diagram_completed = true` OR `best_challenge_score >= passing threshold from challenge_spec`).

---

### `POST /progress/submodules/{submodule_id}/challenge` 🔒
Submit a challenge attempt.

- **Body:**
```json
{
  "time_taken_secs": 45,
  "submitted_answer": {
    "nodes": [
      { "id": "app", "type": "custom", "position": { "x": 300, "y": 50 }, "data": { "label": "Application" } }
    ],
    "edges": [
      { "id": "app-to-cache", "source": "app", "target": "cache" }
    ]
  }
}
```

- **Response `200`:**
```json
{
  "attempt_id": "uuid",
  "score": 85.0,
  "is_passed": true,
  "new_best_score": 85.0,
  "total_attempts": 3
}
```

> **Scoring**: Server-side. Backend compares `submitted_answer` against the active `challenge_spec` for this submodule. See [Challenge Scoring Algorithm](#challenge-scoring-algorithm) below.  
> Backend also updates `user_progress.best_challenge_score` and `user_progress.challenge_attempts` atomically.

#### Challenge Scoring Algorithm

The AI pipeline pre-generates the ideal solution inside `challenge_spec.solution_edges` and `challenge_spec.solution_nodes`. The backend evaluates:

1. **Edge accuracy**: `(correct_edges / total_solution_edges) * 70%` — an edge is "correct" if `source` and `target` match a solution edge.
2. **Node placement**: `(correctly_placed_nodes / total_solution_nodes) * 30%` — a node is "correctly placed" if it exists with the correct `id` and `label`.
3. **Final score**: Sum of the two components (0–100 scale).
4. **Pass threshold**: Defined in `challenge_spec.rules.passing_score` (default: 70).
5. **`is_passed`**: `score >= passing_score`.

> **Backlog note**: The exact scoring weights and partial-credit logic should be finalized with the AI team once they've stabilized `challenge_spec` output quality. The above is a reasonable starting point.

---

## 6. AI Content Pipeline (`/pipeline`)

### `POST /pipeline/generate` 🔒
Trigger on-demand submodule generation for a user-requested topic.

- **Rate Limiting**: Each user gets **5 on-demand generation credits**. Once exhausted, returns `429`. No full-course generation via this endpoint — only single submodules.
- **Body:**
```json
{
  "course_id": "uuid",
  "module_id": "uuid",
  "topic_input": "Consistent Hashing"
}
```

- **Response `202 Accepted`:**
```json
{
  "job_id": "uuid",
  "remaining_credits": 4
}
```

> **Flow**:
> 1. Backend creates a `pipeline_jobs` row with `job_type = 'on_demand'`, `is_on_demand = true`, `target_course_id` set, `target_module_id` set.
> 2. Backend decrements the user's remaining credits (tracked in `user_profiles` or a separate counter — implementation choice).
> 3. When the pipeline completes, it creates a new `submodule` + `content_version` under the specified module.
> 4. The completion response (via polling) includes the result IDs so the frontend can navigate.

- **Errors**: `429` if no credits remaining, `404` if course/module not found, `422` if body invalid.

---

### `GET /pipeline/jobs/{job_id}` 🔒
Poll the status of an ongoing generation job.

- **Response `200` (in progress):**
```json
{
  "job_id": "uuid",
  "status": "processing",
  "progress_pct": 65.0,
  "error_message": null,
  "result": null
}
```

- **Response `200` (completed):**
```json
{
  "job_id": "uuid",
  "status": "completed",
  "progress_pct": 100.0,
  "error_message": null,
  "result": {
    "submodule_id": "uuid",
    "submodule_slug": "consistent-hashing",
    "content_version_id": "uuid"
  }
}
```

- **Response `200` (failed):**
```json
{
  "job_id": "uuid",
  "status": "failed",
  "progress_pct": 30.0,
  "error_message": "LLM output failed validation: missing required field 'nodes'",
  "result": null
}
```

> `status` values: `queued` → `processing` → `completed` | `failed`.  
> Frontend should poll every 3–5 seconds. Consider SSE/WebSocket for v2.

---

## 7. Admin — Content Management (`/admin`) 🔒 `role: admin | content_creator`

> All admin endpoints require JWT with `role = 'admin'` or `role = 'content_creator'`. Return `403` for learner tokens.  
> All mutations are logged to `admin_audit_log`.

### Courses

#### `POST /admin/courses`
Create a new course.

- **Body:**
```json
{
  "title": "System Design",
  "slug": "system-design",
  "description": "Learn to design large-scale distributed systems.",
  "thumbnail_url": "https://storage.../thumbnail.jpg",
  "category": "System Design",
  "difficulty": "beginner",
  "tags": ["networking", "databases"]
}
```
- **Response `201`:** Full course object.
- **Errors**: `409` if slug already exists.

#### `PUT /admin/courses/{course_id}`
Update a course.

- **Body:** Partial update — only send fields to change.
- **Response `200`:** Updated course object.

#### `PATCH /admin/courses/{course_id}/status`
Change course status (publish, archive, revert to draft).

- **Body:** `{ "status": "published" }`
- **Response `200`:** Updated course object.

---

### Modules

#### `POST /admin/courses/{course_id}/modules`
Create a module within a course.

- **Body:**
```json
{
  "title": "Caching Mechanisms",
  "slug": "caching-mechanisms",
  "description": "...",
  "summary_md": "...",
  "difficulty": "intermediate",
  "sort_order": 0
}
```
- **Response `201`:** Full module object.
- **Errors**: `409` if slug already exists within course.

#### `PUT /admin/modules/{module_id}`
Update a module.

#### `PATCH /admin/modules/{module_id}/status`
Change module status.

---

### Submodules

#### `POST /admin/modules/{module_id}/submodules`
Create a submodule within a module.

- **Body:**
```json
{
  "title": "Read-Through Cache",
  "slug": "read-through-cache",
  "description": "...",
  "summary_md": "...",
  "difficulty": "intermediate",
  "estimated_minutes": 10,
  "sort_order": 0
}
```
- **Response `201`:** Full submodule object.

> Backend auto-populates `course_id` from the parent module's `course_id` (denormalization).

#### `PUT /admin/submodules/{submodule_id}`
Update a submodule.

#### `PATCH /admin/submodules/{submodule_id}/status`
Change submodule status.

---

### Content Versions

#### `POST /admin/submodules/{submodule_id}/content`
Upload or create a new content version for a submodule.

- **Body:**
```json
{
  "video_url": "https://storage.../video.mp4",
  "video_duration_secs": 180,
  "visualization_spec": { },
  "challenge_spec": { },
  "changelog": "Initial AI-generated version",
  "set_active": true
}
```
- **Response `201`:** Full content version object.

> If `set_active = true`, backend sets `is_active = false` on all other versions for this submodule, then sets this one to `is_active = true`.  
> `version_number` is auto-incremented: `MAX(version_number) + 1` for this submodule.  
> `generated_by` is set to `"manual_upload"`. If created by pipeline, it's set to `"ai_pipeline"`.

#### `PATCH /admin/content-versions/{content_version_id}/activate`
Set a specific content version as active (for rollback).

- **Body:** (none)
- **Response `200`:** Updated content version object.

---

### Pipeline (Admin)

#### `POST /admin/pipeline/generate`
Trigger batch content generation (admin only, no credit limit).

- **Body:**
```json
{
  "job_type": "full_course",
  "target_course_id": "uuid",
  "target_module_id": null,
  "target_submodule_id": null,
  "topic_input": "Generate all modules for System Design course"
}
```
- **Response `202`:** `{ "job_id": "uuid" }`

> Same polling via `GET /pipeline/jobs/{job_id}`.

---

## Appendix A — VisualizationSpec JSON Contract

> This is the JSONB structure stored in `content_versions.visualization_spec`.  
> **Source of truth**: Derived from the playground's [`lib/types.ts`](../../playground/lib/types.ts) TypeScript definitions.

```jsonc
{
  // --- Metadata ---
  "metadata": {
    "title": "Read-Through Cache Pattern",                    // required, string
    "description": "How a read-through caching layer works.", // required, string
    "category": "system-design"                                // required, enum: "algorithm" | "data-structure" | "system-design" | "concept"
  },

  // --- Nodes ---
  "nodes": [
    {
      "id": "cache-layer",                  // required, unique kebab-case string
      "type": "custom",                     // required, enum: "custom" | "annotation" | "group"
      "position": { "x": 300, "y": 220 },  // required, { x: number, y: number }
      "data": {
        "label": "Cache Layer (Redis)",     // required, string — display text
        "description": "In-memory cache.",  // optional, string — tooltip/hover text
        "icon": "⚡",                       // optional, string — emoji icon
        "style": {                          // optional
          "backgroundColor": "#451a03",     // optional, hex color
          "borderColor": "#f59e0b",         // optional, hex color — left accent border
          "textColor": "#fef3c7",           // optional, hex color
          "width": 220,                     // optional, number (px), range: 120-260
          "height": 80                      // optional, number (px), range: 60-100
        }
      },
      "parentId": "group-1",               // optional — ID of parent group node
      "extent": "parent"                    // optional — use "parent" only when parentId is set
    }
  ],

  // --- Edges ---
  "edges": [
    {
      "id": "app-to-cache",                // required, unique string
      "source": "app",                     // required, must reference an existing node id
      "target": "cache-layer",             // required, must reference an existing node id
      "label": "1. GET key",               // optional, string — edge label
      "type": "smoothstep",               // optional, enum: "default" | "smoothstep" | "step" | "straight"
      "animated": true,                    // optional, boolean — animated data flow
      "style": {                           // optional
        "strokeColor": "#6366f1",          // optional, hex color
        "strokeWidth": 2                   // optional, number
      },
      "markerEnd": {                       // optional
        "type": "arrowclosed"              // enum: "arrow" | "arrowclosed"
      }
    }
  ],

  // --- Steps (optional) — for step-by-step guided walkthrough ---
  "steps": [
    {
      "id": "step-1",                       // required, unique string
      "title": "Request Data",              // required, string
      "description": "The app sends...",    // required, string
      "highlightNodes": ["app", "cache"],   // required, array of node IDs
      "highlightEdges": ["app-to-cache"]    // required, array of edge IDs
    }
  ]
}
```

### Validation Rules
- All node `id` values must be unique
- All edge `id` values must be unique
- Edge `source` and `target` must reference existing node IDs
- `highlightNodes` and `highlightEdges` in steps must reference existing IDs
- `category` must be one of: `algorithm`, `data-structure`, `system-design`, `concept`
- `type` on nodes must be one of: `custom`, `annotation`, `group`
- `type` on edges must be one of: `default`, `smoothstep`, `step`, `straight`

### Recommended Color Palette
| Name | Accent | Background | Text |
|---|---|---|---|
| Indigo (primary) | `#6366f1` | `#1e1b4b` | `#e0e7ff` |
| Emerald (success/DB) | `#10b981` | `#022c22` | `#d1fae5` |
| Amber (cache/warning) | `#f59e0b` | `#451a03` | `#fef3c7` |
| Violet (secondary) | `#8b5cf6` | `#2e1065` | `#ede9fe` |
| Cyan (info) | `#06b6d4` | `#083344` | `#cffafe` |
| Rose (error/critical) | `#f43f5e` | `#4c0519` | `#ffe4e6` |
| Zinc (inactive) | `#3f3f46` | `#18181b` | `#d4d4d8` |

---

## Appendix B — ChallengeSpec JSON Contract

> This is the JSONB structure stored in `content_versions.challenge_spec`.  
> Defines the drag-and-drop assessment configuration for Challenge Mode.

```jsonc
{
  // --- Challenge metadata ---
  "metadata": {
    "title": "Build the Read-Through Cache",                 // required, string
    "description": "Recreate the read-through cache flow.",  // required, string
    "difficulty": "intermediate"                              // required, enum: same as difficulty_level
  },

  // --- Given nodes: pre-placed on the canvas for the user ---
  "given_nodes": [
    {
      "id": "app",
      "type": "custom",
      "position": { "x": 300, "y": 50 },
      "data": {
        "label": "Application",
        "description": "The client application.",
        "icon": "🖥️",
        "style": { "borderColor": "#6366f1", "backgroundColor": "#1e1b4b", "textColor": "#e0e7ff", "width": 220 }
      }
    }
  ],

  // --- Draggable nodes: user must place these on the canvas ---
  "draggable_nodes": [
    {
      "id": "cache",
      "type": "custom",
      "data": {
        "label": "Cache Layer (Redis)",
        "icon": "⚡",
        "style": { "borderColor": "#f59e0b", "backgroundColor": "#451a03", "textColor": "#fef3c7", "width": 220 }
      }
      // No position — user places it
    }
  ],

  // --- Solution: the correct edges the user must create ---
  "solution_edges": [
    {
      "id": "app-to-cache",
      "source": "app",
      "target": "cache",
      "label": "1. GET key"
    },
    {
      "id": "cache-miss",
      "source": "cache",
      "target": "db",
      "label": "2. Cache MISS → query DB"
    }
  ],

  // --- Solution: correct node set for validation ---
  "solution_nodes": ["app", "cache", "db"],

  // --- Rules ---
  "rules": {
    "passing_score": 70,                   // required, number (0-100)
    "max_attempts": null,                  // optional, null = unlimited
    "time_limit_secs": null,               // optional, null = no limit
    "hints_enabled": true                  // optional, boolean
  },

  // --- Hints (optional) ---
  "hints": [
    "The application always talks to the cache first, never directly to the database.",
    "Think about what happens when data is NOT in the cache."
  ]
}
```

### Scoring Reference
- **Edge accuracy (70%)**: `(correct_edges / total_solution_edges) × 70`
- **Node placement (30%)**: `(correctly_placed_nodes / total_solution_nodes) × 30`
- **Pass**: `total_score >= rules.passing_score`

---

## Appendix C — Endpoint Summary

| # | Method | Endpoint | Auth | Description |
|---|---|---|---|---|
| 1 | POST | `/auth/register` | ❌ | Register |
| 2 | POST | `/auth/login` | ❌ | Login |
| 3 | POST | `/auth/refresh` | ❌ | Refresh token |
| 4 | POST | `/auth/logout` | ❌ | Logout |
| 5 | GET | `/users/me` | 🔒 | Get current user + profile |
| 6 | PUT | `/users/me/profile` | 🔒 | Upsert profile |
| 7 | GET | `/courses` | ❌ | List published courses |
| 8 | GET | `/courses/{slug}` | ❌ | Course detail + nested tree |
| 9 | GET | `/courses/{id}/submodules` | ❌ | Flat submodule list for course |
| 10 | GET | `/submodules/{slug}` | ❌ | Submodule + active content |
| 11 | GET | `/progress/courses/{id}` | 🔒 | User's course progress |
| 12 | PUT | `/progress/submodules/{id}` | 🔒 | Sync progress (upsert) |
| 13 | POST | `/progress/submodules/{id}/challenge` | 🔒 | Submit challenge attempt |
| 14 | POST | `/pipeline/generate` | 🔒 | On-demand generation (credit-limited) |
| 15 | GET | `/pipeline/jobs/{id}` | 🔒 | Poll job status |
| 16 | POST | `/admin/courses` | 🔒👑 | Create course |
| 17 | PUT | `/admin/courses/{id}` | 🔒👑 | Update course |
| 18 | PATCH | `/admin/courses/{id}/status` | 🔒👑 | Publish/archive course |
| 19 | POST | `/admin/courses/{id}/modules` | 🔒👑 | Create module |
| 20 | PUT | `/admin/modules/{id}` | 🔒👑 | Update module |
| 21 | PATCH | `/admin/modules/{id}/status` | 🔒👑 | Publish/archive module |
| 22 | POST | `/admin/modules/{id}/submodules` | 🔒👑 | Create submodule |
| 23 | PUT | `/admin/submodules/{id}` | 🔒👑 | Update submodule |
| 24 | PATCH | `/admin/submodules/{id}/status` | 🔒👑 | Publish/archive submodule |
| 25 | POST | `/admin/submodules/{id}/content` | 🔒👑 | Create content version |
| 26 | PATCH | `/admin/content-versions/{id}/activate` | 🔒👑 | Activate content version |
| 27 | POST | `/admin/pipeline/generate` | 🔒👑 | Admin batch generation |

🔒 = Requires JWT · 👑 = Requires `admin` or `content_creator` role
