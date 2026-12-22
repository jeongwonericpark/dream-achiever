# Dream Achiever — Backend

The backend for an app that helps you record today on the way to your future goals. Built with FastAPI.

## Core Features

- ✅ Create and manage future goals (Goal CRUD)
- ✅ Record today's emotions and behaviors (DailyRecord CRUD)
- ✅ Past vs. present comparison analysis (period comparison + automatic insights)
- ✅ Time-series data for goal achievement visualization
- ✅ Gemini API friend chatbot — automatically injects the last 7 days of records as context
- ✅ Growth summary (recording streak, most frequent behaviors, etc.)

## Stack

- **FastAPI** — async + automatic OpenAPI docs
- **SQLAlchemy 2.0** — ORM
- **SQLite** (dev) / Postgres (recommended for prod)
- **JWT** — `python-jose` + bcrypt
- **Gemini** — `google-generativeai` (model: `gemini-1.5-flash`)

## Getting Started

```bash
# 1. Virtual environment + dependencies
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Set environment variables
cp .env.example .env
# Fill in GEMINI_API_KEY and SECRET_KEY in .env

# 3. (Optional) Generate seed data
python seed.py
# Test account: test@example.com / test1234

# 4. Run the dev server
python run.py
# or: uvicorn app.main:app --reload
```

- API docs: http://localhost:8000/docs (Swagger)
- ReDoc: http://localhost:8000/redoc

## Project Structure

```
dream_achiever/
├── app/
│   ├── main.py              # FastAPI entry point
│   ├── config.py            # Configuration
│   ├── database.py          # SQLAlchemy engine/session
│   ├── models/              # ORM models (User, Goal, DailyRecord)
│   ├── schemas/             # Pydantic schemas (request/response)
│   ├── core/
│   │   ├── security.py      # JWT, bcrypt
│   │   └── gemini.py        # Gemini API integration
│   ├── services/
│   │   └── analysis_service.py   # Analysis/visualization business logic
│   └── api/
│       ├── deps.py          # get_current_user
│       └── v1/              # routers (auth, goals, records, analysis, chat)
├── run.py                   # Dev server entry point
├── seed.py                  # Dummy data generator
├── requirements.txt
└── .env.example
```

## API Endpoint Summary (Flutter cheat sheet)

All protected endpoints require the `Authorization: Bearer <token>` header.

### 🔐 Auth
| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/api/v1/auth/register` | `{email, nickname, password}` | Sign up + return token |
| POST | `/api/v1/auth/login` | form: `username`(=email), `password` | OAuth2 standard form |
| GET | `/api/v1/auth/me` | — | My info |

### 🎯 Goals
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/goals` | Create a goal (title, description, category, target_date) |
| GET | `/api/v1/goals?status=active` | List my goals |
| GET | `/api/v1/goals/{id}` | Get one goal |
| PATCH | `/api/v1/goals/{id}` | Partial update (marking as completed via status change also happens here) |
| DELETE | `/api/v1/goals/{id}` | Delete |

### 📝 Daily Records
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/records` | Today's record (record_date, mood_score 1–10, emotion_tags[], behaviors[], related_goal_ids[], achievement_score 0–100) |
| GET | `/api/v1/records?start_date=&end_date=&limit=30` | Query by date range |
| GET | `/api/v1/records/by-date/{YYYY-MM-DD}` | Get a specific date |
| PATCH | `/api/v1/records/{id}` | Update |
| DELETE | `/api/v1/records/{id}` | Delete |

> A unique constraint prevents creating two records on the same date. To write again on the same day, use PATCH.

### 📊 Analysis (for graphs)
| Method | Path | Key response |
|---|---|---|
| GET | `/api/v1/analysis/goals/{id}/progress` | `timeline[]` time series → line chart |
| GET | `/api/v1/analysis/emotions/timeline?days=30` | Emotion time series + top 10 tags |
| GET | `/api/v1/analysis/comparison?period_days=7` | Current N days vs. previous N days + automatic insights |
| GET | `/api/v1/analysis/growth` | Cumulative stats + streak |

### 💬 Chat (Gemini)
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/chat/message` | `{message, include_recent_context}` → friend-persona reply |
| GET | `/api/v1/chat/analyze` | Last 7 days analysis (summary, insights, suggestions) |

## Example Data Flow

1. User signs up → receives a token
2. Registers a future goal (`POST /goals`)
3. Records today with `POST /records` each day (put related goal IDs in `related_goal_ids`)
4. Graphs in Flutter:
   - Progress on a specific goal → `/analysis/goals/{id}/progress`
   - Emotion trend → `/analysis/emotions/timeline`
   - "How was last week compared to the week before?" → `/analysis/comparison`
5. When they want comfort → `/chat/message` (recent records + goals are automatically injected as context)

## Production Checklist

- [ ] Replace `SECRET_KEY` with a sufficiently long random string (`openssl rand -hex 32`)
- [ ] Switch `DATABASE_URL` to Postgres
- [ ] Restrict `CORS_ORIGINS` to your actual domain (no `["*"]`)
- [ ] Remove `Base.metadata.create_all` and move to Alembic migrations
- [ ] HTTPS termination (nginx/CloudFront in front)
- [ ] Add retry/timeout handling for failed Gemini calls
- [ ] Add logging (structlog, etc.)
