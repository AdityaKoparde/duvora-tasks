# Duvora

A student task manager. Add assignments, exams and projects, set due dates and
priorities, and see progress for each subject. Accounts and tasks are stored in
Postgres, so the list follows the student to any device.

---

## Stack

- **Frontend:** HTML, CSS, vanilla JavaScript. No build step.
- **Backend:** Flask on Vercel Python functions (`api/index.py`).
- **Database:** Postgres through `DATABASE_URL` (Neon sets this on Vercel).
  Local runs without `DATABASE_URL` use a SQLite file, `api/duvora.db`.

---

## Run locally

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python api/index.py
```

Open http://127.0.0.1:8000. The API and the static page are served together.
To use Postgres locally, set `DATABASE_URL` before you start the server.

---

## Deploy on Vercel

The project (`task-mate`) builds from `main`:

1. Push to `main`.
2. Vercel installs `requirements.txt` and serves `index.html` plus `api/index.py`.
3. `vercel.json` sends every `/api/*` request to the Flask app.
4. `DATABASE_URL` must exist for Production and Preview. The Neon integration
   adds it. Without it, the app falls back to SQLite inside the function, and
   data does not survive between requests.

Set `SECURE=1` to mark the session cookie as HTTPS-only. The app does this by
itself on Vercel.

Check the deployment: `GET /api/health` returns `{"ok": true, "database": "postgres"}`
when the database is connected.

---

## Security

- Passwords: PBKDF2-HMAC-SHA256, 200k iterations, per-user random salt.
- Sessions: random token in an `HttpOnly`, `SameSite=Lax` cookie; only the token
  hash is stored in the database.
- Rate limits on login, password reset and account deletion.
- All task text is escaped before it reaches the page.
