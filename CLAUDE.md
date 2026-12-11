# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

The only project is `Stantech_Backend_Task_v3/stage2_starter/`: a take-home backend exercise (see its `README.md` for the full brief: three support tickets plus an open-ended production-code review). Deliverables are the modified `app.py`, optional tests, the unedited AI transcript, and a short note on what was fixed / found / deliberately left alone. There is no git repo, test suite, linter, or build step.

## Commands (run from `Stantech_Backend_Task_v3/stage2_starter/`)

```powershell
pip install -r requirements.txt
python app.py        # DROPS and reseeds crm.db every start, then serves on :8000 (docs at /docs)
```

Because `python app.py` wipes the DB, any data created through the API is lost on restart. To exercise the app without reseeding, import it (`uvicorn app:app`) after one initial seed.

## Architecture

Everything lives in the single file `app.py`: FastAPI + SQLAlchemy (sync) + SQLite, a multi-tenant CRM "agent tools" API used by human reps and by an autonomous AI sales agent.

- **Tenancy**: every request needs the `X-Tenant-Id` header (`tenant_id` dependency); writes also need `X-User-Id`, validated by `current_user` against that tenant. Tenant isolation is enforced by hand-adding `tenant_id` filters in each query, not centrally, so every new query must include it (not all existing ones do; check `list_notes`).
- **Time**: follow-ups are submitted as tenant-local wall-clock time (`due_local`) but stored as naive UTC in `due_at_utc`; `to_local` converts back for output. Tenant timezone is on `Tenant.timezone`.
- **Agent client behaviour** (drives design constraints): it retries timed-out calls verbatim (writes must be idempotent, e.g. `POST /messages` with `Idempotency-Key`), polls `GET /followups/due` every minute, and runs several workers in parallel (races on `claim_lead`).
- **Product rules in code comments are intentional and must be kept** (e.g. only a lead's owner, or an agent user, may add notes to an owned lead).
- `seed()` creates 2 tenants (Acme = 1 with users 1-3, Zenith = 2 with users 4-6; users 3 and 6 are agents), 60 leads (ids 1-42 Acme, 43-60 Zenith), notes, follow-ups, and a CONFIDENTIAL Zenith note on lead 50, which is useful for cross-tenant leak checks.
