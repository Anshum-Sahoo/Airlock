# Airlock

Airlock lets an agent work on an isolated copy of invoice data. The dashboard shows tool calls, policy decisions and proposed changes before a reviewer commits or rolls back the session.

## Run the project locally on Windows

Use Python 3.11+, Node.js 20+ and pnpm 9.15.9. Extract the ZIP and open
PowerShell in the Airlock folder.

## Terminal 1 - backend

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r agent/requirements.txt
$env:AIRLOCK_AGENT_TOKEN = 'local-demo-agent'
$env:AIRLOCK_REVIEWER_TOKEN = 'local-demo-reviewer'
$env:CORS_ORIGINS = 'http://127.0.0.1:3000'
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

The backend creates a fresh synthetic invoice database on first start.

## Terminal 2 - agent demo worker

Open a new PowerShell in the Airlock folder.

```powershell
$env:AIRLOCK_API_BASE_URL = 'http://127.0.0.1:8000'
$env:AIRLOCK_AGENT_TOKEN = 'local-demo-agent'
$env:AIRLOCK_WORKER_MODE = 'deterministic'
.\.venv\Scripts\python.exe -m agent.worker
```

## Terminal 3 - dashboard

Open a new PowerShell in the Airlock folder.

```powershell
Set-Location frontend
Copy-Item .env.local.example .env.local
pnpm install --frozen-lockfile
pnpm dev --hostname 127.0.0.1 --port 3000
```

Open http://127.0.0.1:3000/sessions and select **New session**. To review a
run, enter `local-demo-reviewer` under **Settings > Reviewer access**, select
**Set Token**, and open **Session Details**. These example credentials are
for the disposable loopback demo.

## Review workflow

1. Start a run from **Agent Sessions**.
2. Open **Session Details** for the tool history and policy decision.
3. Inspect the proposed edits under **Mutations & Changes**. Deleting 420 of 500 invoices requires approval. A webhook containing a configured secret marker blocks the session.
4. Commit an eligible session to apply its changes, or roll it back to discard them. A blocked session can only be rolled back.

## Verify

Open `http://127.0.0.1:8000/api/health` or run:

```bash
pytest -q
python scripts/validate_contracts.py
```

The API also runs the contract validator against `AIRLOCK_CONTRACTS_DIR` before database initialization on every startup. A failing or inconsistent contract package prevents the application from starting.

Startup initializes the production and metadata databases, validates the contract package, and seeds the production invoice table from `invoice.schema.json` when it is empty. The demo baseline contains 500 rows: 420 overdue and 80 non-overdue. `/api/demo/reset` restores that baseline and clears sessions.

## Security notes

- `.env` contains local secrets and must never be committed.
- Agent and reviewer tokens must be different.
- NVIDIA credentials belong only in the agent process environment, never in `NEXT_PUBLIC_*` variables.
- The agent process must not receive database paths or reviewer credentials.
- CORS is not authentication. Commit, rollback, and reset enforce the configured Origin server-side and require the reviewer bearer token. Agent tools require the separate agent token.
- This is a single-host local demo MVP; follow the limitations in `contracts/API_CONTRACT.md` before using it on shared or production infrastructure.

## Contract change policy

`contracts/` is the frozen Airlock Contracts v1.2.1 package. Do not edit contract files ad hoc during implementation. Propose changes as a versioned contract update and review them with the team first.
