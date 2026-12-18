# SecOS Defender

SecOS Defender is a local endpoint-defense lab. The Go agent reads sample events and software inventory from JSON files. A FastAPI backend applies YAML detection rules and correlates installed package versions with a bundled advisory feed. The React console shows the alerts, findings, and hosts that the API stores.

The demo does not inspect the host it runs on. Its response queue supports approval, polling, expiry, and result reporting, but the [fixture agent](agent/internal/runner/runner.go) simulates completion. A completed isolation request does **not** mean a machine was isolated.

## Run the fixture demo

Start each command from the repository root. You need Python, Go 1.23 or later, and Node.js/npm if you want the console. The backend uses a local SQLite file by default; no PostgreSQL server or third-party feed is needed for these steps.

**1. Start the API.** Create and activate a virtual environment, then install the pinned backend dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r server/requirements.txt
python -m uvicorn --app-dir server app.main:app --host 127.0.0.1 --port 8000
```

Open [Health](http://127.0.0.1:8000/api/v1/health) and look for `"status":"healthy"`.

**2. Feed the sample host.** In another terminal, build inside the Go module but run the binary from the repository root. The [sample config](agent/config.sample.json) resolves the fixture and queue paths relative to the current directory.

```bash
go -C agent build -o ../bin/secos-agent ./cmd/secos-agent
./bin/secos-agent -config agent/config.sample.json
```

On Windows, use `../bin/secos-agent.exe` as the build output and run `.\bin\secos-agent.exe -config agent/config.sample.json`.

Open [Overview](http://127.0.0.1:8000/api/v1/overview). With the bundled Linux fixture and an empty database, the first collection produces one host (`lin-ubuntu-01`), two alerts, four findings, and two vulnerability records. These are sample results, not findings about your computer. Stop the agent with Ctrl+C.

**3. Open the console (optional).** In a third terminal:

```bash
npm --prefix console ci
npm --prefix console run dev -- --host 127.0.0.1
```

Open [the analyst console](http://127.0.0.1:5173) to inspect the same data. For route schemas and request examples, use the API's [OpenAPI documentation](http://127.0.0.1:8000/docs).

### PostgreSQL and the expiry worker

[Docker Compose](docker-compose.yml) starts PostgreSQL, the API, the worker, and the console: `docker compose up --build`. The fixture agent is not a Compose service; start it separately as in step 2. The [worker](server/app/worker.py) expires stale pending or approved actions. The API-only SQLite quickstart does not start that loop. For either setup, keep the demo on a development machine, not a public server.

## What the tests cover

| Behavior | Evidence | What it does not establish |
| --- | --- | --- |
| A sample event produces an alert and a finding; submitting the same event twice does not create a second alert. | [API tests](tests/test_api.py), [detection rules](rules/default) | Live collection from Windows or Linux |
| A package matches a bundled advisory; a later inventory report with a fixed version resolves it. | [Inventory tests](tests/test_vulnerabilities.py), [seed data](server/app/data/vulnerability_feed.json) | Coverage or freshness of a live vulnerability feed |
| An action can be approved, polled, and marked complete. The worker also expires a stale action with a timezone-naive SQLite timestamp. | [Action tests](tests/test_actions.py), [agent result handling](agent/internal/runner/runner.go) | Operating-system changes or live host isolation |

Run the backend suite in the virtual environment from step 1. The [test harness](tests/conftest.py) uses a separate SQLite database, not the demo database:

```bash
python -m pytest -q
```

To check the TypeScript/Vite production build after installing the console dependencies:

```bash
npm --prefix console run build
```

## Code map

- [Agent](agent): JSON fixture collection, a file-backed event queue, heartbeat, and action polling.
- [Server](server/app): [API routes](server/app/api/routes.py), [detection and correlation services](server/app/services), and the expiry worker.
- [Rules](rules/default): Sigma-style YAML detection rules. [Fixtures](fixtures/demo) contains separate Linux and Windows inputs.
- [Console](console): React/TypeScript views for alerts, findings, exposure, hosts, and the response queue.
- [Legacy modules](src): earlier prototype code; not required for the fixture demo above.

See [CONTRIBUTING.md](CONTRIBUTING.md) for development notes, [SECURITY.md](SECURITY.md) for private reports, and [LICENSE](LICENSE) for the MIT license.
