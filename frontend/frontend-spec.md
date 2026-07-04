# Gnosis — Frontend Specification (v1)

> **Audience**: Frontend team (Next.js + Tailwind v4 + React Flow)
> **API Spec**: [`api-spec.md`](../backend/api-spec.md) — 27 endpoints, full request/response shapes
> **Tech Spec**: [`tech-spec-base.md`](../tech-spec-base.md) — architecture context
> **Landing Page Repo**: [`gnosis-fe`](../../gnosis-fe/) — existing design system reference
> **Backend Delegation**: [`backend-delegation.md`](../backend/backend-delegation.md) — backend team handoff

---

## 1. Tech Stack & Existing Foundation

| Layer | Choice | Notes |
|---|---|---|
| **Framework** | Next.js 16 (App Router) | Already initialised in `gnosis-fe/` |
| **Styling** | Tailwind CSS v4 | Design tokens in `globals.css` `@theme` block |
| **Fonts** | Instrument Sans + Geist Mono | Already configured in `layout.tsx` |
| **Animations** | `motion` (Framer Motion) | Already a dependency |
| **Icons** | `lucide-react` | Already a dependency |
| **Diagrams** | `@xyflow/react` (React Flow) | **To add** — for visualization & challenge canvases |
| **State** | React Context + `useReducer` | Keep it simple; no external state lib for now |
| **HTTP Client** | Native `fetch` with thin wrapper | See [Section 10 API Client](#10-api-client-layer) |

### Design System Reference

The landing page in `gnosis-fe/` establishes the visual language. **Reuse as-is**:

- **Color tokens**: `--color-bg`, `--color-surface`, `--color-elevated`, `--color-primary`, `--color-cyan`, etc.
- **Glass utilities**: `.glass`, `.glass-strong`
- **Typography**: `.mono-label`, `.mono-annotation`, `.text-gradient`, `.code-pill`
- **Buttons**: `.btn-gradient`, `.glow-primary`
- **Backgrounds**: Ambient glow (`body::before`), noise texture (`body::after`), `.grid-lines`
- **Motion curve**: `--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1)`

> Dark mode is the default. Light mode support is on the roadmap — keep colour tokens in the `@theme` block so switching is one `@media (prefers-color-scheme: light)` override away.

---

## 2. Route Map

```
/                                    → Landing page (existing)
/auth                                → Auth page (login/register toggle)
/onboarding                          → Multi-step onboarding wizard
/dashboard                           → User dashboard (enrolled courses, progress)
/courses                             → Course catalog (browse all)
/courses/:courseSlug                  → Course detail (modules tree + progress)
/courses/:courseSlug/:moduleSlug/:submoduleSlug
                                     → Learning view (video + diagram + challenge)
/generate                            → On-demand topic generation
/settings                            → Profile & account settings
/admin                               → Admin dashboard
/admin/courses                       → Admin course list
/admin/courses/new                   → Admin create course
/admin/courses/:id/edit              → Admin edit course
/admin/courses/:id/modules           → Admin module list for course
/admin/modules/:id/submodules        → Admin submodule list for module
/admin/submodules/:id/content        → Admin content version management
/admin/pipeline                      → Admin pipeline job management
```

### Route Protection

| Route pattern | Auth required | Role required | Redirect on fail |
|---|---|---|---|
| `/auth` | ❌ | — | Redirect to `/dashboard` if already logged in |
| `/onboarding` | ✅ | — | Redirect to `/auth` if not logged in |
| `/dashboard`, `/courses/*`, `/generate`, `/settings` | ✅ | — | Redirect to `/auth` |
| `/admin/*` | ✅ | `admin` or `content_creator` | Redirect to `/dashboard` with toast |

> **Implementation**: Use Next.js middleware or a layout-level auth guard component that checks JWT validity and calls `GET /users/me` on mount. If `profile` is `null` (onboarding not completed), redirect to `/onboarding`.

---

## 3. Auth & Token Management

### Storage Strategy

| Token | Storage | Lifetime |
|---|---|---|
| `access_token` | In-memory (React Context) | Short-lived (~15 min) |
| `refresh_token` | `httpOnly` cookie or `localStorage` | Long-lived (~7 days) |

### Auth Flow

```
                    ┌──────────────────┐
                    │   App Mounts     │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │ Has refresh token?│
                    └──┬───────────┬───┘
                   Yes │           │ No
              ┌────────▼────┐      │
              │POST /refresh│      │
              └──┬──────┬───┘      │
           OK    │      │ 401      │
       ┌────────▼──┐ ┌──▼─────────▼───┐
       │Store access│ │Redirect /auth  │
       │GET /users/me│ └───────────────┘
       └──────┬────┘
              │
     ┌────────▼────────┐
     │profile === null? │
     └──┬──────────┬───┘
    Yes │          │ No
  ┌─────▼──────┐ ┌─▼──────────┐
  │ /onboarding│ │ /dashboard  │
  └────────────┘ └────────────┘
```

### Auto-Refresh

Wrap `fetch` to intercept `401` responses → call `POST /auth/refresh` → retry original request. If refresh also fails → clear tokens, redirect to `/auth`.

---

## 4. Page Specifications

---

### 4.1 Auth Page (`/auth`)

**API Endpoints**:
- `POST /auth/register` — `{ email, password, display_name }`
- `POST /auth/login` — `{ email, password }`

**Layout**: Centered card on ambient background. Toggle between "Sign In" and "Sign Up" tabs.

```
┌─────────────────────────────────────────────────┐
│                  [Gnosis Logo]                  │
│                                                 │
│         ┌──────────┬──────────┐                 │
│         │ Sign In  │ Sign Up  │  ← tab toggle   │
│         └──────────┴──────────┘                 │
│                                                 │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐      │
│  │  [Sign Up only] Display Name         │      │
│  │  ┌─────────────────────────────┐     │      │
│  │  │                             │     │      │
│  │  └─────────────────────────────┘     │      │
│  │                                      │      │
│  │  Email                               │      │
│  │  ┌─────────────────────────────┐     │      │
│  │  │                             │     │      │
│  │  └─────────────────────────────┘     │      │
│  │                                      │      │
│  │  Password                            │      │
│  │  ┌─────────────────────────────┐     │      │
│  │  │                             │     │      │
│  │  └─────────────────────────────┘     │      │
│  │                                      │      │
│  │  ┌─────────────────────────────┐     │      │
│  │  │      Sign In / Sign Up      │ btn │      │
│  │  └─────────────────────────────┘     │      │
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘      │
│                                                 │
│        "Don't have an account? Sign up"         │
└─────────────────────────────────────────────────┘
```

**Requirements**:
- `glass-strong` card with `rounded-3xl`
- Client-side validation: email format, password min 8 chars, display_name required for register
- Show API error messages inline (e.g., `409 CONFLICT` → "Email already registered")
- On success: store tokens → call `GET /users/me` → route based on `onboarding_completed`
- Loading state on submit button with spinner

> **⚠️ MOCK NOTE**: For initial prototype, mock the auth flow with a hardcoded token. Add `// TODO: Replace with real API call — POST /auth/login` comments at every mock point. Store a fake JWT in context. Remove mocks when backend auth endpoints are ready.

---

### 4.2 Onboarding Wizard (`/onboarding`)

**API Endpoint**: `PUT /users/me/profile` (UPSERT)

**Layout**: Full-screen wizard, 3 steps with progress indicator.

```
Step indicator:  ●────────○────────○
                 1        2        3

┌──────────────────────────────────────────────────────────┐
│  STEP 1 OF 3 — EXPERIENCE LEVEL                         │
│                                                         │
│  "What's your experience level?"                        │
│                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │  🌱          │ │  🔧          │ │  🚀          │       │
│  │  Beginner    │ │ Intermediate│ │  Advanced   │       │
│  │             │ │  ✓ selected  │ │             │       │
│  │  "I'm new   │ │  "I know    │ │  "I design  │       │
│  │   to this"  │ │   basics"   │ │   systems"  │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
│                                                         │
│                              [Next →]                   │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  STEP 2 OF 3 — TOPIC PREFERENCES                        │
│                                                         │
│  "What topics interest you?"                            │
│                                                         │
│  ┌───────────────┐ ┌──────────────┐ ┌─────────────┐    │
│  │ 🗄️ Databases   │ │ ⚡ Caching    │ │ 🌐 Network  │    │
│  └───────────────┘ └──────────────┘ └─────────────┘    │
│  ┌───────────────┐ ┌──────────────┐ ┌─────────────┐    │
│  │ 🔄 Dist.Sys    │ │ 📊 Algorithms │ │ 🏗️ DS       │    │
│  └───────────────┘ └──────────────┘ └─────────────┘    │
│  ┌───────────────┐ ┌──────────────┐                     │
│  │ 🔒 Security    │ │ ☁️ Cloud      │                     │
│  └───────────────┘ └──────────────┘                     │
│                                                         │
│                      [← Back]    [Next →]               │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  STEP 3 OF 3 — LEARNING GOALS                           │
│                                                         │
│  "What do you want to achieve?"                         │
│                                                         │
│  ┌─────────────────────────────────────────────┐        │
│  │  Tell us your learning goals...              │        │
│  │  (textarea, 2-3 lines)                       │        │
│  └─────────────────────────────────────────────┘        │
│                                                         │
│                      [← Back]   [Complete setup →]      │
└──────────────────────────────────────────────────────────┘
```

**Requirements**:
- Step 1: Three selectable cards for `experience_level` → `"beginner"` | `"intermediate"` | `"advanced"`
- Step 2: Multi-select topic pills. Maps to `tech_preferences[]` and `preferred_topics[]`
- Step 3: Free-text `learning_goals`
- Progress bar at top animates between steps
- On final submit: `PUT /users/me/profile` with `onboarding_completed: true`
- Success → redirect to `/dashboard`
- Animate step transitions with `motion` (slide left/right)
- Skip button available on steps 2 & 3 (not on step 1 — experience level is required)

**API Payload on submit**:
```json
{
  "experience_level": "intermediate",
  "tech_preferences": ["databases", "caching"],
  "preferred_topics": ["distributed-systems"],
  "learning_goals": "Master system design concepts",
  "onboarding_completed": true
}
```

---

### 4.3 Dashboard (`/dashboard`)

**API Endpoints**:
- `GET /courses` — all published courses (for "Explore" section)
- `GET /progress/courses/{course_id}` — per-course progress (for each enrolled course)
- `GET /users/me` — user display name, profile

**Layout**: Top greeting + stats bar, then two sections: "Continue Learning" and "Explore Courses".

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar — Gnosis logo | Dashboard | Courses | Generate | Settings | Avatar] │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Welcome back, John 👋                                              │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │ 📚 3          │ │ ✅ 12         │ │ ⏱️ 4.5h       │                │
│  │ Active        │ │ Completed    │ │ Total time   │                │
│  │ Courses       │ │ Submodules   │ │ Spent        │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                     │
│  ─── CONTINUE LEARNING ──────────────────────────────────────────  │
│                                                                     │
│  ┌──────────────────────────┐ ┌──────────────────────────┐         │
│  │ System Design            │ │ Algorithms               │         │
│  │ ████████░░░░  65%        │ │ ██████░░░░░░  42%        │         │
│  │                          │ │                          │         │
│  │ Next: Read-Through Cache │ │ Next: Merge Sort         │         │
│  │ [Continue →]             │ │ [Continue →]             │         │
│  └──────────────────────────┘ └──────────────────────────┘         │
│                                                                     │
│  ─── EXPLORE COURSES ────────────────────────────── [View all →]   │
│                                                                     │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐      │
│  │ Course A   │ │ Course B   │ │ Course C   │ │ Course D   │      │
│  │ [Card]     │ │ [Card]     │ │ [Card]     │ │ [Card]     │      │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Stats bar**: Computed client-side from progress data. Three `glass` cards with icon + number + label.
- **Continue Learning**: Show courses where the user has progress (`completed_submodules > 0` but `completion_pct < 100`). Each card shows:
  - Course title
  - Progress bar (`completion_pct`)
  - Next incomplete submodule title (first where `is_completed === false`)
  - "Continue" button → navigates to that submodule's learning view
- **Explore Courses**: Horizontal scroll or grid of `CourseCard` components (reuse landing page pattern). Only show courses the user hasn't started.
- Empty state for "Continue Learning" if no courses started → show CTA "Start your first course"
- **Data fetch**: On mount, fetch `GET /courses` for full catalog. For each course the user is enrolled in, fetch `GET /progress/courses/{course_id}`. Consider fetching progress for all courses in parallel.

> **Note**: The API currently has no explicit "enroll" endpoint. A user is implicitly enrolled when they first interact with a submodule (progress UPSERT creates the record). The dashboard should show a course in "Continue Learning" if any submodule has progress data.

---

### 4.4 Course Catalog (`/courses`)

**API Endpoint**: `GET /courses` with optional query params `?category=...&difficulty=...&tag=...`

**Layout**: Filter bar at top, grid of course cards below.

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar]                                                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  COURSE CATALOG                                                     │
│  "Discover AI-generated courses across every technical domain"      │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────┐      │
│  │ [All] [System Design] [Algorithms] [Data Structures] ... │      │
│  │                                                           │      │
│  │ Difficulty: [All ▼]     Sort: [Newest ▼]                 │      │
│  └───────────────────────────────────────────────────────────┘      │
│                                                                     │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐                      │
│  │            │ │            │ │            │                      │
│  │ CourseCard │ │ CourseCard │ │ CourseCard │                      │
│  │            │ │            │ │            │                      │
│  └────────────┘ └────────────┘ └────────────┘                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐                      │
│  │            │ │            │ │            │                      │
│  │ CourseCard │ │ CourseCard │ │ CourseCard │                      │
│  │            │ │            │ │            │                      │
│  └────────────┘ └────────────┘ └────────────┘                      │
│                                                                     │
│  [Showing 12 courses]                                               │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Category tabs**: Horizontal pill buttons. "All" + unique categories from course data. Client-side filter or query param `?category=`.
- **Difficulty filter**: Dropdown — All / Beginner / Intermediate / Advanced. Maps to `?difficulty=`.
- **Sort**: Client-side — Newest first (default), A-Z.
- **Course cards**: Reuse `CourseCard` component from landing page. Display:
  - `thumbnail_url` (background gradient fallback if null)
  - `title`, `category` badge, `difficulty` badge
  - `tags[]` as small pills
  - `module_count` as "X modules"
- **Click**: Navigate to `/courses/:courseSlug`
- **No pagination** for v1 (catalog expected < 50 items). If list grows, add client-side search filter.
- **Empty state**: "No courses match your filters" with reset button.
- **Loading**: Show skeleton card grid (3×2) during fetch.

**API Data Mapping**:
```
GET /courses → [{ id, title, slug, description, thumbnail_url, category, difficulty, tags[], module_count, created_at }]
```
| API field | UI element |
|---|---|
| `slug` | URL param for navigation |
| `id` | Stored in card data for progress API calls |
| `category` | Category tab + badge |
| `difficulty` | Filter + badge colour |
| `tags[]` | Small pills below description |
| `module_count` | "X modules" label |
| `thumbnail_url` | Card hero image / fallback gradient |

---

### 4.5 Course Detail (`/courses/:courseSlug`)

**API Endpoints**:
- `GET /courses/{course_slug}` — course with nested modules + submodules
- `GET /progress/courses/{course_id}` 🔒 — user's progress (if logged in)

**Layout**: Course hero + module accordion/tree sidebar + content area.

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar]                                                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─ Course Hero ──────────────────────────────────────────────┐    │
│  │  ← Back to Courses                                         │    │
│  │                                                             │    │
│  │  [Category Badge]  [Difficulty Badge]                       │    │
│  │  SYSTEM DESIGN                                              │    │
│  │  "Learn how to design large-scale systems."                 │    │
│  │                                                             │    │
│  │  5 modules · 12 submodules · ~2h estimated                  │    │
│  │                                                             │    │
│  │  ┌───────────────────────────────────────────────┐          │    │
│  │  │ Progress: ████████████░░░░░░░  65%            │          │    │
│  │  └───────────────────────────────────────────────┘          │    │
│  │                                                             │    │
│  │  [Start Learning →]  or  [Continue from X →]                │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ─── MODULES ──────────────────────────────────────────────────    │
│                                                                     │
│  ┌─ Module 1: Caching Mechanisms ─────────── ▼ ────────────────┐   │
│  │                                                              │   │
│  │  summary_md rendered here (markdown)                         │   │
│  │                                                              │   │
│  │  ┌─────────────────────────────────────────────────┐         │   │
│  │  │ ✅ Read-Through Cache          10 min    [→]    │         │   │
│  │  │ ○  Write-Behind Cache          8 min     [→]    │         │   │
│  │  │ ○  Cache Invalidation          12 min    [→]    │         │   │
│  │  └─────────────────────────────────────────────────┘         │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─ Module 2: Load Balancing ─────────── ► ────────────────────┐   │
│  │  (collapsed)                                                 │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Hero section**:
  - Breadcrumb: Courses > {course.title}
  - Category badge, difficulty badge (colour-coded), tags
  - `description` text
  - Stats: module count, total submodules, total estimated time (sum of `estimated_minutes`)
  - Overall progress bar (from progress API, 0% if no progress)
  - CTA: "Start Learning" (first submodule link) or "Continue from [X]" (first incomplete submodule)
- **Module list**: Accordion pattern. Each module expandable.
  - Module header: title, sort_order number, expand/collapse chevron
  - Module body: `summary_md` rendered as markdown (use a simple md renderer or `dangerouslySetInnerHTML` with sanitisation)
  - Submodule list inside each module:
    - Status icon: ✅ completed | ○ not started | ◐ in progress
    - Submodule title
    - `estimated_minutes` display
    - Click → navigate to `/courses/:courseSlug/:moduleSlug/:submoduleSlug`
- **Progress overlay**: If logged in, merge progress data onto submodule list:
  - `is_completed` → ✅ icon
  - `video_watch_pct > 0 && !is_completed` → ◐ icon (in progress)
  - No progress entry → ○ icon (not started)

**API Data Mapping**:
```
GET /courses/{slug} → {
  id, title, slug, description, thumbnail_url, category, difficulty, tags[],
  modules: [{
    id, title, slug, summary_md, sort_order,
    submodules: [{ id, title, slug, estimated_minutes, sort_order }]
  }]
}

GET /progress/courses/{id} → {
  course_id, total_submodules, completed_submodules, completion_pct,
  submodules: [{ submodule_id, video_watch_pct, diagram_completed, best_challenge_score, is_completed, total_time_spent_secs }]
}
```

> **Merge strategy**: After fetching both, create a `Map<submodule_id, ProgressEntry>` and look up each submodule in the course tree to determine its completion status.

---

### 4.6 Learning View (`/courses/:courseSlug/:moduleSlug/:submoduleSlug`)

**This is the core learning experience page. Three tabs/modes:**

**API Endpoints**:
- `GET /submodules/{submodule_slug}` — submodule + active content version (video URL, visualization_spec, challenge_spec)
- `PUT /progress/submodules/{submodule_id}` 🔒 — sync progress (debounced)
- `POST /progress/submodules/{submodule_id}/challenge` 🔒 — submit challenge attempt

#### 4.6.1 Overall Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar — compact mode]                                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ← System Design / Caching Mechanisms /                             │
│                                                                     │
│  READ-THROUGH CACHE                                                 │
│  "In a read-through pattern..."                                     │
│                                                                     │
│  ┌────────────┬─────────────────┬──────────────┐                   │
│  │  📹 Video  │  🔀 Diagram     │  🧩 Challenge │  ← tab bar       │
│  └────────────┴─────────────────┴──────────────┘                   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  │              [Active Tab Content]                           │   │
│  │                                                             │   │
│  │              (see sections below)                           │   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ [← Previous Submodule]              [Next Submodule →]     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Page-level requirements**:
- **Breadcrumb**: Course > Module > Submodule (clickable back to course detail)
- **Title**: `submodule.title` + `summary_md` excerpt
- **Tab bar**: Three tabs: Video, Diagram ("Try by Yourself"), Challenge
- **Tab persistence**: Remember last active tab in URL hash or `sessionStorage`
- **Prev/Next navigation**: Navigate between submodules within the module. Show module title if crossing module boundary.
- **Progress sync**: On tab switch, pause, or every 30 seconds — fire `PUT /progress/submodules/{id}` with debouncing.
- **Content null check**: If `content === null`, show placeholder: "Content is being generated. Check back soon." with a refresh button.

---

#### 4.6.2 Video Tab

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │                   <video> player                        │   │
│  │                                                         │   │
│  │              ▶ ──────●──────────── 1:20 / 3:00          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  summary_md rendered below the player                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Video player**: Native HTML5 `<video>` with custom controls or a lightweight player component.
  - Source: `content.video_url`
  - Track `currentTime` for progress reporting
  - On `timeupdate` (throttled): compute `video_watch_pct = (max_watched_position / duration) * 100`
  - On `pause`, `ended`, or `visibilitychange`: fire progress sync
- **Progress fields to sync**:
  ```json
  {
    "video_watch_pct": 75.5,          // highest % watched (not current position)
    "last_video_position": 135,        // current time in seconds
    "time_spent_delta_secs": 30        // additive — time since last sync
  }
  ```
- **Resume**: On load, if progress exists, seek to `last_video_position`
- `summary_md` rendered below player

> **⚠️ BACKLOG**: Video content is pending AI pipeline finalisation. For prototype, use a placeholder video or show a styled "Video content coming soon" card with the `summary_md` text below it.

---

#### 4.6.3 Diagram Tab ("Try by Yourself")

**Driven entirely by `content.visualization_spec`** — see [Appendix A in API spec](../backend/api-spec.md#appendix-a--visualizationspec-json-contract).

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌─ Step Panel ──────────┐  ┌─ React Flow Canvas ────────────────┐ │
│  │                       │  │                                     │ │
│  │  Step 1: Request Data │  │     ┌──────────┐                   │ │
│  │  ● (active)           │  │     │   App    │─────┐             │ │
│  │  "The app sends..."   │  │     └──────────┘     │             │ │
│  │                       │  │                      ▼             │ │
│  │  Step 2: Cache Check  │  │              ┌──────────┐          │ │
│  │  ○                    │  │              │  Cache   │          │ │
│  │                       │  │              │ (Redis)  │          │ │
│  │  Step 3: DB Fallback  │  │              └──────────┘          │ │
│  │  ○                    │  │                      │             │ │
│  │                       │  │                      ▼             │ │
│  │                       │  │              ┌──────────┐          │ │
│  │                       │  │              │ Database │          │ │
│  │                       │  │              └──────────┘          │ │
│  │                       │  │                                     │ │
│  │ [← Prev] [Next →]    │  │         [Zoom +] [Zoom -] [Fit]   │ │
│  └───────────────────────┘  └─────────────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **React Flow canvas**: Render nodes and edges from `visualization_spec.nodes[]` and `visualization_spec.edges[]`
- **Custom node component**: Render `data.label`, `data.icon`, `data.description` (as tooltip). Apply `data.style` colours (backgroundColor, borderColor, textColor, width, height).
- **Edge styling**: Apply `style.strokeColor`, `style.strokeWidth`, `animated`, `markerEnd`, `label`, `type`.
- **Step-by-step mode** (if `visualization_spec.steps[]` exists):
  - Left sidebar shows step list with title + description
  - Active step highlights its `highlightNodes[]` and `highlightEdges[]`
  - Non-highlighted nodes/edges get dimmed (opacity 0.2)
  - Prev/Next buttons to navigate steps
  - Auto-fit view to highlighted nodes on step change
- **If no steps**: Show full diagram, no sidebar. User can pan/zoom freely.
- **Controls**: Zoom in/out, fit-to-view, minimap (optional).
- **Canvas interactions**: Pan, zoom (scroll). Nodes not draggable in diagram mode (read-only).
- **On step complete (last step reached)**: Fire progress sync with `diagram_completed: true`

**Data mapping from `visualization_spec`**:
```
nodes[] → React Flow nodes with custom node component
edges[] → React Flow edges with custom styling
steps[] → Step panel state machine (currentStep index)
metadata.title → Panel header
```

> **⚠️ BACKLOG**: Exact diagram rendering and visual fidelity is pending AI pipeline output quality. Build the React Flow infrastructure and custom node component now. Refine styling once real `visualization_spec` JSONs are available from the AI team.

---

#### 4.6.4 Challenge Tab

**Driven entirely by `content.challenge_spec`** — see [Appendix B in API spec](../backend/api-spec.md#appendix-b--challengespec-json-contract).

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌─ Challenge Info ───────────────────────────────────────────────┐ │
│  │  BUILD THE READ-THROUGH CACHE                                  │ │
│  │  "Recreate the read-through cache flow."                       │ │
│  │  Difficulty: Intermediate    Passing: 70%    Attempts: 2       │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─ Toolbox ─────────────┐  ┌─ React Flow Canvas (editable) ────┐ │
│  │                       │  │                                     │ │
│  │  Drag these nodes:    │  │     ┌──────────┐ (given, locked)   │ │
│  │                       │  │     │   App    │                   │ │
│  │  ┌─────────────┐     │  │     └──────────┘                   │ │
│  │  │ ⚡ Cache     │     │  │                                     │ │
│  │  │  (Redis)    │ drag│  │                                     │ │
│  │  └─────────────┘     │  │         (drop zone)                 │ │
│  │                       │  │                                     │ │
│  │  ┌─────────────┐     │  │                                     │ │
│  │  │ 🗄️ Database  │     │  │                                     │ │
│  │  │             │ drag│  │                                     │ │
│  │  └─────────────┘     │  │                                     │ │
│  │                       │  │                                     │ │
│  │  ── Hints ──────────  │  │                                     │ │
│  │  [Show hint] (3 left) │  │         [Zoom +] [Zoom -] [Fit]   │ │
│  └───────────────────────┘  └─────────────────────────────────────┘ │
│                                                                     │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ [Reset Canvas]                              [Submit Answer →] │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─ Results (shown after submit) ─────────────────────────────────┐ │
│  │  Score: 85/100   ✅ PASSED                                     │ │
│  │  Best score: 85   Attempts: 3                                  │ │
│  │                                                                 │ │
│  │  [Try again]    [Next submodule →]                             │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Given nodes**: Render on canvas at their pre-set `position`. Not draggable, visually distinct (subtle lock icon or border).
- **Draggable nodes**: Show in a "Toolbox" sidebar. User drags them onto the canvas. Once placed, they become draggable within the canvas.
- **Edge creation**: User connects nodes by dragging from source handle to target handle (standard React Flow behavior).
- **Hints**: If `challenge_spec.rules.hints_enabled` and `challenge_spec.hints[]` exist, show "Show hint" button with progressive reveal (one at a time).
- **Timer**: If `challenge_spec.rules.time_limit_secs` is set, show countdown. Auto-submit on expiry.
- **Submit**:
  - Collect all nodes (with id, position) and edges (with source, target) from canvas
  - `POST /progress/submodules/{id}/challenge` with:
    ```json
    {
      "time_taken_secs": 45,
      "submitted_answer": {
        "nodes": [{ "id": "cache", "type": "custom", "position": { "x": 300, "y": 200 }, "data": { "label": "Cache Layer (Redis)" } }],
        "edges": [{ "id": "e1", "source": "app", "target": "cache" }]
      }
    }
    ```
  - Display result: score, pass/fail, best score, total attempts
- **Reset**: Clear all user-placed nodes and edges, re-render given nodes
- **Max attempts**: If `rules.max_attempts` is set and reached, disable "Try again" button
- **Result animation**: On pass → confetti or green glow. On fail → subtle shake + encouragement text.

> **⚠️ BACKLOG**: Challenge mode is pending AI pipeline finalisation of `challenge_spec` output. Build the drag-and-drop React Flow canvas infrastructure and submit flow. Refine scoring feedback UI once real challenge data is available.

---

### 4.7 On-Demand Generation (`/generate`)

**API Endpoints**:
- `GET /courses` — to populate course/module selector
- `GET /courses/{course_slug}` — to get modules for selected course
- `POST /pipeline/generate` 🔒 — trigger generation
- `GET /pipeline/jobs/{job_id}` 🔒 — poll status

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar]                                                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  GENERATE A NEW TOPIC                                               │
│  "AI will create a complete learning module for any topic."         │
│                                                                     │
│  ┌─ Credits ─────────────────────────────────────┐                 │
│  │  🎫 4 / 5 credits remaining                   │                 │
│  │  ████████████████░░░░                          │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
│  ┌─ Generate Form ───────────────────────────────┐                 │
│  │                                                │                 │
│  │  Course:  [System Design          ▼]           │                 │
│  │  Module:  [Caching Mechanisms     ▼]           │                 │
│  │                                                │                 │
│  │  Topic:                                        │                 │
│  │  ┌──────────────────────────────────────┐      │                 │
│  │  │  e.g., "Consistent Hashing"          │      │                 │
│  │  └──────────────────────────────────────┘      │                 │
│  │                                                │                 │
│  │  [Generate →]                                  │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
│  ┌─ Active Job (shown while generating) ─────────┐                 │
│  │                                                │                 │
│  │  ⏳ Generating "Consistent Hashing"...          │                 │
│  │  Status: processing                            │                 │
│  │  ████████████████████░░░░░░░  65%              │                 │
│  │                                                │                 │
│  │  [Cancel] (if possible)                        │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
│  ┌─ Completed (shown on success) ────────────────┐                 │
│  │                                                │                 │
│  │  ✅ "Consistent Hashing" is ready!              │                 │
│  │  [Go to lesson →]                              │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- **Credit counter**: Show `remaining_credits` from generate response or user profile (badge style, with progress bar)
- **Form**:
  - Course dropdown: populated from `GET /courses`
  - Module dropdown: populated from `GET /courses/{slug}` modules after course selected
  - Topic text input: free text, required, max ~100 chars
- **Submit**: `POST /pipeline/generate` → `{ course_id, module_id, topic_input }`
- **Polling**: On `202 Accepted`, start polling `GET /pipeline/jobs/{job_id}` every 4 seconds.
  - Show animated progress bar with `progress_pct`
  - Status text: "Queued..." → "Generating..." → "Finalizing..."
- **Completion**: On `status: "completed"`, show success card with link to `/courses/.../result.submodule_slug`
- **Failure**: On `status: "failed"`, show `error_message` with "Try again" button (does not consume another credit? — clarify with backend)
- **429 handling**: If no credits remaining, disable generate button, show "Credits exhausted" message
- **Persist polling across tab close**: Store `job_id` in `localStorage`. On page mount, check for active job and resume polling.

> **⚠️ BACKEND TODO**: The current API spec does not expose `remaining_credits` on `GET /users/me`. Backend should add `generation_credits_remaining: number` to the user profile response so the frontend can show the credit counter without triggering a generation. Add this to the backend API spec.

---

### 4.8 Settings (`/settings`)

**API Endpoints**:
- `GET /users/me` — current profile
- `PUT /users/me/profile` — update profile

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Navbar]                                                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SETTINGS                                                           │
│                                                                     │
│  ┌─ Profile ─────────────────────────────────────┐                 │
│  │                                                │                 │
│  │  Display Name:  [John Doe            ]         │                 │
│  │  Email:         user@example.com  (read-only)  │                 │
│  │                                                │                 │
│  │  Experience Level:                             │                 │
│  │  [Beginner] [Intermediate ✓] [Advanced]        │                 │
│  │                                                │                 │
│  │  Topic Preferences:                            │                 │
│  │  [databases ×] [caching ×] [+ Add topic]       │                 │
│  │                                                │                 │
│  │  Learning Goals:                               │                 │
│  │  ┌──────────────────────────────────────┐      │                 │
│  │  │  Master system design concepts       │      │                 │
│  │  └──────────────────────────────────────┘      │                 │
│  │                                                │                 │
│  │  [Save changes]                                │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
│  ┌─ Account ─────────────────────────────────────┐                 │
│  │                                                │                 │
│  │  [Log out]                                     │                 │
│  └────────────────────────────────────────────────┘                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- Pre-populate form from `GET /users/me` response
- `email` is read-only (no change password for v1)
- Experience level: three selectable buttons (same as onboarding)
- Topic preferences: tag input with remove (×) buttons
- Learning goals: textarea
- Save: `PUT /users/me/profile` — show success toast
- Logout: `POST /auth/logout` with refresh token → clear tokens → redirect to `/auth`

---

### 4.9 Admin Panel (`/admin/*`)

**API Endpoints**: All 12 admin endpoints (#16–#27 in API spec). All require `admin` or `content_creator` role.

#### 4.9.1 Admin Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│ [Admin Navbar — Gnosis Admin | user dropdown]                       │
├───────────────┬─────────────────────────────────────────────────────┤
│               │                                                     │
│  NAVIGATION   │  [Active Page Content]                              │
│               │                                                     │
│  📚 Courses   │                                                     │
│  🔧 Pipeline  │                                                     │
│               │                                                     │
│               │                                                     │
│               │                                                     │
│               │                                                     │
│               │                                                     │
└───────────────┴─────────────────────────────────────────────────────┘
```

- Left sidebar navigation (collapsible)
- Admin-specific navbar (different from learner navbar)
- Role check on mount — redirect non-admin users

---

#### 4.9.2 Admin: Course List (`/admin/courses`)

```
┌────────────────────────────────────────────────────────────────────┐
│  COURSES                                         [+ New Course]    │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ Title              │ Category      │ Status   │ Actions      │  │
│  ├────────────────────┼───────────────┼──────────┼──────────────┤  │
│  │ System Design      │ System Design │ 🟢 pub   │ [Edit] [···] │  │
│  │ Algorithms         │ Algorithms    │ 🟡 draft │ [Edit] [···] │  │
│  │ Data Structures    │ DS            │ 🔴 arch  │ [Edit] [···] │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- Table view of all courses (admin sees all statuses, not just published)
- Status badges: 🟢 published, 🟡 draft, 🔴 archived
- Actions: Edit → `/admin/courses/:id/edit`, More (···) dropdown: Publish, Archive, Manage Modules
- "+ New Course" button → `/admin/courses/new`
- Clicking a row → `/admin/courses/:id/modules` to manage its module tree

> Note: `GET /courses` only returns published. Admin needs an admin-specific course list endpoint. **⚠️ BACKEND TODO**: Add `GET /admin/courses` that returns all courses regardless of status. Alternatively, add `?include_drafts=true` query param to `GET /courses` for admin role. Add this to backend API spec backlog.

---

#### 4.9.3 Admin: Create/Edit Course (`/admin/courses/new`, `/admin/courses/:id/edit`)

**API**:
- Create: `POST /admin/courses`
- Update: `PUT /admin/courses/{course_id}`
- Status: `PATCH /admin/courses/{course_id}/status`

**Form fields** (from API body):
- `title` — text input, required
- `slug` — auto-generated from title (editable), validated for uniqueness
- `description` — textarea
- `thumbnail_url` — URL input (or file upload → object storage, backlog)
- `category` — dropdown/text (free-form for now)
- `difficulty` — select: beginner / intermediate / advanced
- `tags[]` — multi-tag input
- Status controls: Draft → Publish, Publish → Archive (separate action buttons)

---

#### 4.9.4 Admin: Module Management (`/admin/courses/:id/modules`)

**API**:
- Create: `POST /admin/courses/{course_id}/modules`
- Update: `PUT /admin/modules/{module_id}`
- Status: `PATCH /admin/modules/{module_id}/status`

**Layout**: Sortable list of modules for the selected course.

```
┌────────────────────────────────────────────────────────────────────┐
│  ← System Design / MODULES                       [+ New Module]    │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ ≡  0. Caching Mechanisms      🟢 pub    [Subs] [Edit] [···] │  │
│  │ ≡  1. Load Balancing          🟡 draft  [Subs] [Edit] [···] │  │
│  │ ≡  2. Database Sharding       🟡 draft  [Subs] [Edit] [···] │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  (≡ = drag handle for reordering sort_order)                       │
└────────────────────────────────────────────────────────────────────┘
```

- Drag-to-reorder updates `sort_order`
- "Subs" button → `/admin/modules/:id/submodules`
- Module form: title, slug, description, summary_md (markdown editor or textarea), difficulty, sort_order

---

#### 4.9.5 Admin: Submodule Management (`/admin/modules/:id/submodules`)

**API**:
- Create: `POST /admin/modules/{module_id}/submodules`
- Update: `PUT /admin/submodules/{submodule_id}`
- Status: `PATCH /admin/submodules/{submodule_id}/status`

Similar to module list. Each row links to content version management.

---

#### 4.9.6 Admin: Content Versions (`/admin/submodules/:id/content`)

**API**:
- Create: `POST /admin/submodules/{submodule_id}/content`
- Activate: `PATCH /admin/content-versions/{content_version_id}/activate`

```
┌────────────────────────────────────────────────────────────────────┐
│  ← Read-Through Cache / CONTENT VERSIONS        [+ New Version]   │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ v3  │ ai_pipeline │ 2026-07-04 │ ✅ ACTIVE   │ [View JSON]  │  │
│  │ v2  │ manual      │ 2026-07-03 │   inactive  │ [Activate]   │  │
│  │ v1  │ ai_pipeline │ 2026-07-01 │   inactive  │ [Activate]   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  [+ New Version] form:                                             │
│  - video_url (text input)                                          │
│  - video_duration_secs (number)                                    │
│  - visualization_spec (JSON editor / textarea)                     │
│  - challenge_spec (JSON editor / textarea)                         │
│  - changelog (text)                                                │
│  - [x] Set as active version                                       │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

**Requirements**:
- List all content versions for a submodule, sorted by version number descending
- Active version highlighted with badge
- "Activate" button on inactive versions → `PATCH /admin/content-versions/{id}/activate`
- "View JSON" button → modal showing formatted `visualization_spec` and `challenge_spec`
- New version form:
  - JSON textarea for `visualization_spec` and `challenge_spec` (with basic JSON validation)
  - `set_active` checkbox (default true)
  - On submit: `POST /admin/submodules/{id}/content`

---

#### 4.9.7 Admin: Pipeline (`/admin/pipeline`)

**API**: `POST /admin/pipeline/generate`, `GET /pipeline/jobs/{job_id}`

- Form: job_type dropdown (full_course / single_module / single_submodule), target selectors, topic_input
- Active jobs list with status polling
- Job history table

---

## 5. Shared Components

### 5.1 App Shell / Layout Components

| Component | Description | Used on |
|---|---|---|
| `LearnerNavbar` | Logo, nav links (Dashboard, Courses, Generate), user avatar dropdown | All learner pages |
| `AdminNavbar` | Simplified admin header with role badge | All admin pages |
| `AdminSidebar` | Left nav: Courses, Pipeline | All admin pages |
| `AuthGuard` | Layout wrapper, checks JWT + role, handles redirects | All protected pages |
| `Breadcrumb` | Dynamic breadcrumb from route segments | Course detail, learning view |
| `PageHeader` | Consistent page title + description + actions slot | All pages |

### 5.2 UI Primitives

| Component | Description |
|---|---|
| `Button` | Primary (`.btn-gradient`), secondary (`.glass` border), danger, ghost, loading state |
| `Input` | Text input with label, error state, icon slot |
| `Select` | Dropdown with options |
| `Textarea` | Multi-line input |
| `Badge` | Category, difficulty, status badges with colour variants |
| `Card` | `.glass` or `.glass-strong` card with optional hover effect |
| `Modal` | Centered overlay dialog with backdrop blur |
| `Toast` | Success/error/info notifications (bottom-right stack) |
| `ProgressBar` | Gradient progress bar (reuse landing page style) |
| `Skeleton` | Loading placeholder (animated shimmer) |
| `Tabs` | Horizontal tab bar with active indicator |
| `Accordion` | Expand/collapse sections (for module list) |
| `TagInput` | Multi-value tag input with pills |
| `EmptyState` | Icon + title + description + CTA for empty lists |

### 5.3 Domain Components

| Component | Description |
|---|---|
| `CourseCard` | Reuse from landing page — thumbnail, title, category, stats |
| `ProgressCourseCard` | Course card variant with progress bar and "Continue" CTA |
| `SubmoduleListItem` | Submodule row: status icon, title, estimated time, click handler |
| `StepPanel` | Diagram step sidebar: step list, active step, prev/next |
| `ChallengeToolbox` | Draggable node list sidebar |
| `ChallengeResult` | Score display, pass/fail, attempts, retry/next buttons |
| `CreditCounter` | Generation credits badge with progress bar |
| `JobStatusCard` | Pipeline job polling UI: status, progress bar, result |
| `DiagramCanvas` | React Flow wrapper: renders nodes/edges from visualization_spec |
| `ChallengeCanvas` | React Flow wrapper: editable, drag-drop nodes, edge creation |

---

## 6. State Management

### 6.1 Auth Context (`AuthProvider`)

```typescript
interface AuthState {
  user: User | null;           // from GET /users/me
  accessToken: string | null;  // in-memory only
  isLoading: boolean;          // true during initial token refresh
  isAuthenticated: boolean;
}

// Actions
type AuthAction =
  | { type: 'SET_USER'; payload: { user: User; accessToken: string } }
  | { type: 'LOGOUT' }
  | { type: 'SET_LOADING'; payload: boolean }
  | { type: 'UPDATE_PROFILE'; payload: UserProfile };
```

### 6.2 Progress Context (optional)

Cache progress data per course to avoid refetching on every navigation:

```typescript
interface ProgressCache {
  [courseId: string]: {
    data: CourseProgress;
    fetchedAt: number;  // stale after 60s
  }
}
```

### 6.3 Local State (per page)

Most pages use local `useState`/`useReducer`. No global state needed beyond auth and optional progress cache.

---

## 7. Data Types (TypeScript)

These types mirror the API response shapes. Define in a shared `types/` directory.

```typescript
// --- Auth ---
interface AuthTokens {
  access_token: string;
  refresh_token: string;
}

interface User {
  id: string;           // UUID
  email: string;
  display_name: string;
  role: 'learner' | 'admin' | 'content_creator';
  profile: UserProfile | null;  // null = onboarding not done
}

interface UserProfile {
  tech_preferences: string[];
  learning_goals: string;
  experience_level: 'beginner' | 'intermediate' | 'advanced';
  preferred_topics: string[];
  onboarding_completed: boolean;
}

// --- Courses ---
interface CourseSummary {
  id: string;
  title: string;
  slug: string;
  description: string;
  thumbnail_url: string | null;
  category: string;
  difficulty: 'beginner' | 'intermediate' | 'advanced';
  tags: string[];
  module_count: number;
  created_at: string;   // ISO 8601
}

interface CourseDetail extends Omit<CourseSummary, 'module_count'> {
  modules: Module[];
}

interface Module {
  id: string;
  title: string;
  slug: string;
  summary_md: string;
  sort_order: number;
  submodules: SubmoduleSummary[];
}

interface SubmoduleSummary {
  id: string;
  title: string;
  slug: string;
  estimated_minutes: number;
  sort_order: number;
}

// --- Submodule Content ---
interface SubmoduleDetail {
  id: string;
  title: string;
  slug: string;
  summary_md: string;
  estimated_minutes: number;
  module: { id: string; title: string; slug: string };
  course: { id: string; title: string; slug: string };
  content: ContentVersion | null;  // null = no active content
}

interface ContentVersion {
  content_version_id: string;
  version_number: number;
  video_url: string | null;
  video_duration_secs: number;
  visualization_spec: VisualizationSpec | null;
  challenge_spec: ChallengeSpec | null;
}

// --- Progress ---
interface CourseProgress {
  course_id: string;
  total_submodules: number;
  completed_submodules: number;
  completion_pct: number;
  submodules: SubmoduleProgress[];
}

interface SubmoduleProgress {
  submodule_id: string;
  submodule_title: string;
  video_watch_pct: number;
  diagram_completed: boolean;
  best_challenge_score: number;
  challenge_attempts: number;
  is_completed: boolean;
  total_time_spent_secs: number;
}

interface ProgressSyncPayload {
  video_watch_pct?: number;
  last_video_position?: number;
  diagram_completed?: boolean;
  time_spent_delta_secs?: number;
}

// --- Challenge ---
interface ChallengeSubmission {
  time_taken_secs: number;
  submitted_answer: {
    nodes: Array<{ id: string; type: string; position: { x: number; y: number }; data: { label: string } }>;
    edges: Array<{ id: string; source: string; target: string }>;
  };
}

interface ChallengeResult {
  attempt_id: string;
  score: number;
  is_passed: boolean;
  new_best_score: number;
  total_attempts: number;
}

// --- Pipeline ---
interface GenerateRequest {
  course_id: string;
  module_id: string;
  topic_input: string;
}

interface GenerateResponse {
  job_id: string;
  remaining_credits: number;
}

interface JobStatus {
  job_id: string;
  status: 'queued' | 'processing' | 'completed' | 'failed';
  progress_pct: number;
  error_message: string | null;
  result: {
    submodule_id: string;
    submodule_slug: string;
    content_version_id: string;
  } | null;
}

// --- Visualization Spec (from Appendix A) ---
interface VisualizationSpec {
  metadata: {
    title: string;
    description: string;
    category: 'algorithm' | 'data-structure' | 'system-design' | 'concept';
  };
  nodes: VisNode[];
  edges: VisEdge[];
  steps?: VisStep[];
}

interface VisNode {
  id: string;
  type: 'custom' | 'annotation' | 'group';
  position: { x: number; y: number };
  data: {
    label: string;
    description?: string;
    icon?: string;
    style?: {
      backgroundColor?: string;
      borderColor?: string;
      textColor?: string;
      width?: number;
      height?: number;
    };
  };
  parentId?: string;
  extent?: 'parent';
}

interface VisEdge {
  id: string;
  source: string;
  target: string;
  label?: string;
  type?: 'default' | 'smoothstep' | 'step' | 'straight';
  animated?: boolean;
  style?: { strokeColor?: string; strokeWidth?: number };
  markerEnd?: { type: 'arrow' | 'arrowclosed' };
}

interface VisStep {
  id: string;
  title: string;
  description: string;
  highlightNodes: string[];
  highlightEdges: string[];
}

// --- Challenge Spec (from Appendix B) ---
interface ChallengeSpec {
  metadata: {
    title: string;
    description: string;
    difficulty: 'beginner' | 'intermediate' | 'advanced';
  };
  given_nodes: ChallengeNode[];
  draggable_nodes: ChallengeNode[];
  solution_edges: Array<{ id: string; source: string; target: string; label?: string }>;
  solution_nodes: string[];
  rules: {
    passing_score: number;
    max_attempts: number | null;
    time_limit_secs: number | null;
    hints_enabled: boolean;
  };
  hints?: string[];
}

interface ChallengeNode {
  id: string;
  type: 'custom';
  position?: { x: number; y: number };  // present for given_nodes, absent for draggable
  data: {
    label: string;
    description?: string;
    icon?: string;
    style?: {
      borderColor?: string;
      backgroundColor?: string;
      textColor?: string;
      width?: number;
    };
  };
}

// --- API Error ---
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Array<{ field: string; message: string }>;
  };
}
```

---

## 8. API-to-Page Mapping (Quick Reference)

| Page | On Mount | User Actions | API Calls |
|---|---|---|---|
| Auth | — | Login, Register | `POST /auth/login`, `POST /auth/register` |
| Onboarding | `GET /users/me` | Complete wizard | `PUT /users/me/profile` |
| Dashboard | `GET /courses`, `GET /progress/courses/{id}` ×N | Click course | — |
| Course Catalog | `GET /courses` | Filter, click course | — (client-side filter) |
| Course Detail | `GET /courses/{slug}`, `GET /progress/courses/{id}` | Click submodule | — |
| Learning View | `GET /submodules/{slug}` | Watch video, navigate steps, submit challenge | `PUT /progress/submodules/{id}`, `POST /progress/submodules/{id}/challenge` |
| Generate | `GET /courses`, `GET /users/me` | Submit topic | `POST /pipeline/generate`, `GET /pipeline/jobs/{id}` |
| Settings | `GET /users/me` | Save profile, logout | `PUT /users/me/profile`, `POST /auth/logout` |
| Admin: Courses | `GET /admin/courses` | CRUD | `POST/PUT/PATCH /admin/courses/*` |
| Admin: Modules | `GET /courses/{slug}` | CRUD | `POST/PUT/PATCH /admin/modules/*` |
| Admin: Submodules | `GET /courses/{id}/submodules` | CRUD | `POST/PUT/PATCH /admin/submodules/*` |
| Admin: Content | — | Create version, activate | `POST /admin/submodules/{id}/content`, `PATCH /admin/content-versions/{id}/activate` |
| Admin: Pipeline | — | Trigger generation | `POST /admin/pipeline/generate`, `GET /pipeline/jobs/{id}` |

---

## 9. Progress Sync Protocol

The frontend is responsible for periodically syncing user progress to the backend. This is critical for tracking and completion.

### When to Sync

| Trigger | Fields sent |
|---|---|
| Video `timeupdate` (every 30s) | `video_watch_pct`, `last_video_position`, `time_spent_delta_secs` |
| Video `pause` or `ended` | Same as above |
| Tab `visibilitychange` (hidden) | Same as above |
| Diagram last step reached | `diagram_completed: true` |
| Tab switch (Video → Diagram) | Accumulated `time_spent_delta_secs` |
| Page `beforeunload` | Best-effort final sync via `navigator.sendBeacon` |

### Debouncing Strategy

```
User interaction → buffer payload → debounce 2s → fire PUT /progress/submodules/{id}
                                                    ↑
                                              If debounce timer >30s since last fire, force fire
```

Use `useRef` to track `lastSyncTime` and `pendingPayload`. On unmount or visibility change, flush immediately.

### Field Semantics Reminder

| Field | Semantic | Frontend responsibility |
|---|---|---|
| `video_watch_pct` | Absolute (overwrite) | Track `maxWatchedPosition`, compute `(max / duration) * 100` |
| `last_video_position` | Absolute (overwrite) | Current `video.currentTime` in seconds |
| `diagram_completed` | Absolute (overwrite) | Set `true` when user reaches last step |
| `time_spent_delta_secs` | Additive (increment) | Track seconds since last successful sync |

---

## 10. API Client Layer

Create a thin fetch wrapper in `lib/api.ts`:

```typescript
// Pseudocode — actual implementation left to FE team

const API_BASE = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000/api/v1';

async function apiFetch<T>(
  path: string,
  options?: RequestInit & { auth?: boolean }
): Promise<T> {
  const headers: HeadersInit = {
    'Content-Type': 'application/json',
    ...options?.headers,
  };

  if (options?.auth !== false) {
    const token = getAccessToken();  // from AuthContext
    if (token) headers['Authorization'] = `Bearer ${token}`;
  }

  const res = await fetch(`${API_BASE}${path}`, { ...options, headers });

  if (res.status === 401 && options?.auth !== false) {
    // Attempt token refresh, retry once
    const refreshed = await refreshTokens();
    if (refreshed) return apiFetch(path, options);
    throw new AuthError('Session expired');
  }

  if (!res.ok) {
    const body = await res.json();
    throw new ApiError(res.status, body.error);
  }

  return res.json();
}

// Convenience methods
export const api = {
  get: <T>(path: string) => apiFetch<T>(path, { method: 'GET' }),
  post: <T>(path: string, body: unknown) => apiFetch<T>(path, { method: 'POST', body: JSON.stringify(body) }),
  put: <T>(path: string, body: unknown) => apiFetch<T>(path, { method: 'PUT', body: JSON.stringify(body) }),
  patch: <T>(path: string, body?: unknown) => apiFetch<T>(path, { method: 'PATCH', body: body ? JSON.stringify(body) : undefined }),
};
```

### Environment Variables

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

---

## 11. Error Handling

### API Error Display

All API errors follow `{ error: { code, message, details[] } }`. The frontend should:

1. **Field-level errors** (`details[]` present): Show inline under the relevant form field.
2. **General errors** (`message` only): Show as toast notification.
3. **401 (expired)**: Auto-refresh token. If refresh fails, redirect to `/auth` with toast "Session expired".
4. **403 (forbidden)**: Toast "You don't have permission to do that" + redirect to `/dashboard`.
5. **404**: Show a styled 404 page with "Go home" link.
6. **429 (rate limited)**: Show "Credits exhausted" in generate page.
7. **500**: Toast "Something went wrong. Please try again." + log error details to console.

### Network Errors

- Show a toast: "Network error. Check your connection."
- For progress sync failures: silently retry on next sync cycle (don't block UX).

---

## 12. Responsive Breakpoints

Follow Tailwind's default breakpoints. Key layout changes:

| Breakpoint | Learner pages | Admin pages |
|---|---|---|
| `< 640px` (mobile) | Single column, stacked tabs, hamburger nav | Not optimised (admin is desktop-first) |
| `640-1024px` (tablet) | Two-column grids, side panel collapses | Sidebar collapses to icons |
| `> 1024px` (desktop) | Full layout, side-by-side diagram+steps | Full sidebar + content |

### Learning View Specifics

- **Mobile**: Tabs stack vertically. Diagram canvas gets 100vw width. Step panel moves below canvas.
- **Desktop**: Diagram uses side-by-side layout (step panel left, canvas right).
- **Challenge toolbox**: On mobile, becomes a bottom sheet / horizontal scrollable strip.

---

## 13. Suggested File Structure

```
app/
├── (auth)/
│   └── auth/
│       └── page.tsx                  # Login/Register
├── (onboarding)/
│   └── onboarding/
│       └── page.tsx                  # Onboarding wizard
├── (app)/                            # Learner layout group
│   ├── layout.tsx                    # LearnerNavbar + AuthGuard
│   ├── dashboard/
│   │   └── page.tsx
│   ├── courses/
│   │   ├── page.tsx                  # Catalog
│   │   └── [courseSlug]/
│   │       ├── page.tsx              # Course detail
│   │       └── [moduleSlug]/
│   │           └── [submoduleSlug]/
│   │               └── page.tsx      # Learning view
│   ├── generate/
│   │   └── page.tsx
│   └── settings/
│       └── page.tsx
├── (admin)/                          # Admin layout group
│   ├── layout.tsx                    # AdminNavbar + AdminSidebar + RoleGuard
│   └── admin/
│       ├── page.tsx                  # Admin dashboard
│       ├── courses/
│       │   ├── page.tsx              # Course list
│       │   ├── new/
│       │   │   └── page.tsx          # Create course
│       │   └── [courseId]/
│       │       ├── edit/
│       │       │   └── page.tsx      # Edit course
│       │       └── modules/
│       │           └── page.tsx      # Module list
│       ├── modules/
│       │   └── [moduleId]/
│       │       └── submodules/
│       │           └── page.tsx      # Submodule list
│       ├── submodules/
│       │   └── [submoduleId]/
│       │       └── content/
│       │           └── page.tsx      # Content versions
│       └── pipeline/
│           └── page.tsx              # Pipeline management
├── components/
│   ├── ui/                           # Primitives (Button, Input, Modal, etc.)
│   ├── layout/                       # Navbar, Sidebar, Breadcrumb, etc.
│   ├── course/                       # CourseCard, SubmoduleListItem, etc.
│   ├── diagram/                      # DiagramCanvas, CustomNode, StepPanel
│   ├── challenge/                    # ChallengeCanvas, Toolbox, ResultCard
│   └── admin/                        # Admin-specific components
├── lib/
│   ├── api.ts                        # API client wrapper
│   ├── types.ts                      # All TypeScript interfaces
│   ├── constants.ts                  # Route paths, config values
│   ├── utils.ts                      # cn(), formatDuration(), etc.
│   └── hooks/
│       ├── useAuth.ts                # Auth context hook
│       ├── useProgressSync.ts        # Progress sync logic
│       └── usePolling.ts             # Pipeline job polling hook
├── contexts/
│   └── AuthContext.tsx               # Auth provider + reducer
├── globals.css                       # Design system (existing)
├── layout.tsx                        # Root layout (existing)
└── page.tsx                          # Landing page (existing)
```

---

## 14. Implementation Priority

### Phase 1 — Scaffolding (can start NOW, no backend needed)

- [ ] Project structure: route groups, layouts, shared components
- [ ] Design system: extract UI primitives from landing page components
- [ ] Auth flow with mock tokens (`// TODO: Replace with API`)
- [ ] Onboarding wizard (mock submit)
- [ ] Dashboard with hardcoded course data
- [ ] Course catalog with hardcoded data
- [ ] Course detail page with hardcoded modules/submodules
- [ ] API client layer (`lib/api.ts`) with types
- [ ] Basic React Flow setup: render a test `VisualizationSpec` JSON

### Phase 2 — API Integration (when backend endpoints are live)

- [ ] Replace auth mocks with real `POST /auth/login`, `/register`, `/refresh`, `/logout`
- [ ] Replace hardcoded data with real `GET /courses`, `GET /courses/{slug}`
- [ ] `GET /submodules/{slug}` integration
- [ ] Progress sync implementation (`PUT /progress/submodules/{id}`)
- [ ] `GET /progress/courses/{id}` for dashboard + course detail

### Phase 3 — Interactive Features

- [ ] Diagram tab: full React Flow rendering from `visualization_spec`
- [ ] Step-by-step mode with highlighting
- [ ] Challenge tab: drag-drop canvas from `challenge_spec`
- [ ] Challenge submit + results display
- [ ] On-demand generation page with polling

### Phase 4 — Admin Panel

- [ ] Admin layout + role guard
- [ ] Course CRUD
- [ ] Module/Submodule CRUD
- [ ] Content version management
- [ ] Pipeline management

### Backlog (pending AI pipeline finalisation)

- [ ] Video player integration (when real videos are available)
- [ ] Video-diagram synchronisation (timeline sync)
- [ ] Light mode theme
- [ ] Responsive polish for mobile
- [ ] Real thumbnail images for courses
- [ ] SSE/WebSocket for pipeline status (replace polling)

---

## 15. Open Items & Cross-Team Dependencies

### Backend TODOs (from frontend perspective)

| # | Item | Details |
|---|---|---|
| 1 | **`GET /admin/courses`** | Admin needs to see all courses including drafts/archived. Current `GET /courses` only returns published. |
| 2 | **`generation_credits_remaining` on user profile** | Add to `GET /users/me` response so frontend can show credit counter without calling generate. |
| 3 | **Seed data ASAP** | Frontend needs at least 2 courses with modules, submodules, and content versions to develop against. |
| 4 | **CORS for `localhost:3000`** | Ensure backend allows frontend dev server origin. |

### AI Team Dependencies

| # | Item | Details |
|---|---|---|
| 1 | **Fixture `visualization_spec` JSONs** | Need 2-3 complete examples to develop the React Flow rendering. Can use playground fixtures as starting point. |
| 2 | **Fixture `challenge_spec` JSONs** | Need at least 1 complete example to build the challenge mode. |
| 3 | **Video file format/codec** | Confirm MP4/H.264 for browser compatibility. |

---
