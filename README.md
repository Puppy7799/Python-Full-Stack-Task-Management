# Taskflow

A small, full-stack task manager built with FastAPI, SQLAlchemy, SQLite, and a responsive HTML/CSS/JavaScript interface.

## Run locally

Requirements: Python 3.10 or newer.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:TASK_APP_SECRET = "replace-this-with-a-long-random-secret"
python -m uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The SQLite database is created as `task_manager.db` on first startup. Interactive API documentation is at `/docs`.

## Requirements and features

- Register and sign in with an email and password.
- Create, search, update, filter, complete, and delete personal tasks.
- Assign a priority and optional due date; see a live task summary.
- Keep each user's task records private from other accounts.
- Use the interface on desktop or mobile.

## Architecture

The browser UI is served by FastAPI from `static/`. Its JavaScript uses `fetch` to call JSON endpoints under `/api`; the same-origin setup avoids a separate CORS configuration. FastAPI validates request and response data with Pydantic schemas, resolves the signed-in user from a bearer token, and passes a SQLAlchemy session into each route. SQLAlchemy maps `User` and `Task` Python classes to SQLite tables.

### Database design

- `users`: unique, indexed email; display name; salted password hash; creation timestamp.
- `tasks`: owner foreign key; title and description; status and priority; optional due date; creation and update timestamps. The owner foreign key is indexed, as is task status.
- One user has many tasks. Every task read, update, or delete is scoped by the authenticated user's ID.

### Authentication and security notes

Passwords are stored as salted PBKDF2-HMAC-SHA256 hashes, never as plaintext. Login issues an HMAC-signed JWT with a 12-hour expiration. The UI keeps it in `sessionStorage` and sends it in the `Authorization: Bearer` header. Task ownership is checked on every task operation; input lengths and enum values are validated at the API boundary.

This is a learning project, not a production security configuration. Set a unique, high-entropy `TASK_APP_SECRET` before running outside local development; use HTTPS, rate limiting, database migrations, secret management, and a production-grade database when deploying. For stronger browser token protection in a production app, consider secure, HttpOnly, SameSite cookies and a CSRF strategy.

## API overview

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account and return a bearer token |
| `POST` | `/api/auth/login` | Verify credentials and return a bearer token |
| `GET` | `/api/auth/me` | Return the signed-in user's profile |
| `GET` | `/api/tasks?status=todo` | List the signed-in user's tasks; status filter is optional |
| `POST` | `/api/tasks` | Create a task |
| `PATCH` | `/api/tasks/{task_id}` | Update task fields |
| `DELETE` | `/api/tasks/{task_id}` | Delete a task |

Task statuses are `todo`, `in_progress`, and `done`; priorities are `low`, `medium`, and `high`. Task routes require a bearer token.

## Tests

```powershell
python -m unittest discover -s tests -v
```

The API tests use an isolated in-memory SQLite database and cover authentication, duplicate account handling, password hashing, task lifecycle, and per-user access isolation.

## Project layout

```text
app/
  database.py   SQLAlchemy engine and session dependency
  main.py       FastAPI routes and application setup
  models.py     User and task ORM models
  schemas.py    API validation and response schemas
  security.py   Password hashing and token helpers
static/
  index.html    Login, dashboard, and task dialog
  styles.css   Responsive application styles
  app.js       Browser state and API interactions
tests/
  test_api.py  Focused API integration tests
```
