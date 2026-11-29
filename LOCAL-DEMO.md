# Airlock local demo on Windows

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
