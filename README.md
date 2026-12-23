**English** | [Português](README.pt-BR.md)

# Lume

**Learn anything, one record at a time.**

Lume is a study web app (PWA) focused on consistency. Each topic a person is learning becomes an album on the shelf: the record spins while the focus timer runs, the streak counts consecutive days and the record's finish evolves from vinyl to diamond with hours studied. Optionally, Lume builds a learning path with free YouTube videos and AI-generated practice exercises. The interface is in Portuguese.

- **App:** https://lume-foco.vercel.app
- **API:** https://estudo-api-1k65.onrender.com

## Features

| | |
|---|---|
| **Shelf** | Topics organized as albums, on the *Learning* and *Completed* shelves. Cover with a duotone photo or generated automatically. |
| **Focus session** | Full-screen turntable with timer and goal (15, 25, 45, 60 min or custom). Pause, finish and discard on the same screen; the session survives reloading the page or locking the phone. |
| **Consistency** | Day streak with accumulable protections, points per session and a weekly goal of days. |
| **Record levels** | Per topic: Vinyl → Silver (1 h) → Gold (5 h) → Platinum (15 h) → Diamond (40 h). |
| **Learning paths** | The AI splits the topic into parts; each part gets real YouTube videos and exercises generated from the video's content. |
| **Assistant** | Questions answered with streaming during focus or a path, with formula support (KaTeX). |
| **Progress and ranking** | Calendar of days studied, minutes per topic, history and an optional weekly ranking. |
| **Study music** | The user's own audio files, stored only on the device. |

Light and dark themes follow the system, with separate layouts for phone and computer and installation as an app.

## Architecture

| Layer | Technology | Hosting |
|---|---|---|
| Frontend | React 19, Vite, TypeScript, vite-plugin-pwa | Vercel |
| Backend | FastAPI, SQLAlchemy 2, Python 3.12 (uv) | Render |
| Database | PostgreSQL in production; SQLite in development and tests | Neon |
| AI | Google Gemini, with automatic model switching when the quota runs out | — |
| Videos | YouTube Data API v3 (real search results only) | — |

```
backend/app/
  auth.py        authentication by nickname + PIN, with lockout after failed attempts
  topics/        shelf: topics, covers and record levels
  study/         focus sessions, points and goals
  progress/      streak and statistics
  trails/        background generation of learning paths and catalog
  exercises/     practice exercises
  assistant/     question assistant
  ranking/       weekly ranking
  profile/       user profile
  ai/            Gemini and YouTube clients
backend/scripts/ development and data-loading utilities

frontend/src/
  home/ topics/ timer/ trails/ progress/ ranking/ profile/ auth/
  api/           HTTP client with stale-while-revalidate cache
  local/         covers and music stored on the device (IndexedDB)
  vinyl/         record, cover and turntable
  ui/            shared components
  theme/         color tokens and global styles
```

## Development

Requirements: Python 3.12+ with [uv](https://docs.astral.sh/uv/) and Node.js 20+.

**Local mode without keys** (simulated AI and YouTube, SQLite database):

```bash
cd backend && uv sync && uv run python -m scripts.dev_fake   # API at http://localhost:8000
cd frontend && npm install && npm run dev                    # app at http://localhost:5173
```

**With the real services:** copy `backend/.env.example` to `backend/.env`, fill in the variables and run `uv run uvicorn app.main:app --reload`.

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL URL (in development, `sqlite:///./dev.db`) |
| `GEMINI_API_KEY` | Google AI Studio key |
| `GEMINI_MODEL` | Models in order of preference, comma-separated |
| `YOUTUBE_API_KEY` | YouTube Data API v3 key |
| `CORS_ORIGINS` | Allowed origins, comma-separated |
| `NEW_TRAILS_PER_DAY` | Limit of new learning paths per user per day (default: 3) |
| `VITE_API_URL` *(frontend)* | API address |

### Tests

```bash
cd backend && uv run pytest -q
cd frontend && npx vitest run
```

### Scripts

| Command (in `backend/`) | Description |
|---|---|
| `uv run python -m scripts.dev_fake` | Starts the API with simulated AI and YouTube |
| `uv run python -m scripts.seed_catalog` | Generates catalog topics from `scripts/catalog_topics.txt` |
| `uv run python -m scripts.seed_demo_users` | Creates sample users for the ranking |

## Deploy

- **Backend (Render):** Blueprint defined in [`render.yaml`](render.yaml), with environment variables set in the dashboard.
- **Frontend (Vercel):** root in `frontend/`, Vite preset and `VITE_API_URL` pointing to the API.
- Every push to `main` publishes both parts.
- The [`keep-awake.yml`](.github/workflows/keep-awake.yml) workflow queries `/health` periodically to keep Render's free plan from hibernating.

## Privacy and security

- Minimal data collection: only nickname and PIN, no name or email. Cover photos and music stay on the device.
- No personal data is sent to the AI, only the topic text, the question and the video URL.
- Prompt-injection protection: external content is delimited by random markers, topics outside the study purpose are refused and AI answers cannot contain links or executable HTML.
- API keys stay on the server only; the local cache is cleared on sign-out.

## Roadmap

- Password authentication and optional Google sign-in.
- Exercises generated from the user's PDFs and slides.
- Publishing on the Play Store as a TWA.
