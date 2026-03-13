# Monitor Public Demo

A standalone monitoring dashboard demo that runs directly in a browser.

## 1) Quick Start (under 3 minutes)

### Prerequisite
- Python 3 (recommended), or any static file server.

### Start demo with a static server

```bash
cd monitor
python3 -m http.server 8787
```

Open:
- `http://127.0.0.1:8787/agents-dashboard.html`

That’s it. No build step, no dependency install.

### Alternative static server commands (optional)

```bash
# Node.js
npx serve . -l 8787

# VS Code Live Server
# open monitor folder, then "Go Live"
```

## 2) Project layout

- `agents-dashboard.html` — main dashboard page
- `data/tasks.json` — task cards + status feed
- `data/code_changes.json` — code change snapshot feed
- `data/info_flow.json` — timeline/event feed
- `data/task_ledger.json` — optional extended ledger source
- `server.py` — optional local realtime/SSE server for development
- `scripts/` — helper scripts for regenerating demo JSON

## 3) Minimal data contracts

The dashboard can render with the following **minimum** fields.

### `data/tasks.json` (required)

#### Contract
- Root:
  - `generated_at` (string, ISO time recommended)
  - `tasks` (array)
- `tasks[]` item (minimum):
  - `task_id` (string)
  - `title` (string)
  - `owner` (string)
  - `status` (string, e.g. `TODO` / `DOING` / `DONE` / `BLOCKED`)
  - `progress` (number 0-100, nullable)
  - `eta` (string)

#### Minimal example
```json
{
  "generated_at": "2026-03-13T10:20:00Z",
  "tasks": [
    {
      "task_id": "TASK-001",
      "title": "Prepare demo data",
      "owner": "Frontend Engineer",
      "status": "DOING",
      "progress": 70,
      "eta": "Today 18:00"
    }
  ]
}
```

### `data/code_changes.json` (required)

#### Contract
- Root:
  - `generated_at` (string)
  - `snapshots` (object, key = repo identifier/path)
- `snapshots[repo]` (minimum):
  - `repo_path` (string)
  - `branch` (string)
  - `tracked_files_changed` (number)
  - `untracked_files` (number)
  - `files` (array of `{ status, path, untracked }`)
  - `line_stats` (`{ added, deleted }`)

#### Minimal example
```json
{
  "generated_at": "2026-03-13T10:20:00Z",
  "snapshots": {
    "/workspace/demo-app": {
      "repo_path": "/workspace/demo-app",
      "branch": "main",
      "tracked_files_changed": 2,
      "untracked_files": 1,
      "files": [
        { "status": "M", "path": "monitor/README.md", "untracked": false }
      ],
      "line_stats": { "added": 20, "deleted": 5 }
    }
  }
}
```

### `data/info_flow.json` (optional but recommended)

#### Contract
- Root:
  - `generated_at` (string)
  - `events` (array)
- `events[]` item (minimum):
  - `event_id` (string)
  - `time` (string)
  - `type` (string, e.g. `dispatch` / `progress` / `risk`)
  - `level` (string, e.g. `low` / `medium` / `high`)
  - `summary` (string)

#### Minimal example
```json
{
  "generated_at": "2026-03-13T09:30:00Z",
  "events": [
    {
      "event_id": "EVT-0001",
      "time": "2026-03-13T09:24:40Z",
      "type": "dispatch",
      "level": "high",
      "summary": "Dashboard refresh task started"
    }
  ]
}
```

## 4) Public release boundary (GitHub package)

### Safe to publish
- `agents-dashboard.html`
- `README.md`
- `data/tasks.json` (sanitized demo/sample data)
- `data/code_changes.json` (sanitized demo/sample data)
- `data/info_flow.json` (sanitized demo/sample data)
- `data/task_ledger.json` (only if sanitized)
- `server.py` (if it contains no credentials or private endpoints)
- `scripts/` (only generic scripts)

### Do **not** include in public package
- Any real personal names, emails, chat IDs, tokens, secrets
- Private absolute paths (home directories, machine-specific paths)
- Internal runtime metadata, private session logs, private evidence links
- Internal-only screenshots or files that expose non-public systems
- Any config file that includes credentials or internal endpoints

## 5) Pre-publish checklist

Before publishing, verify:
1. Demo starts with static server command in this README.
2. JSON files match the minimal contracts above.
3. No private identifiers or secrets exist in repository files.
4. Example paths and names are generic and reusable.

If all checks pass, the package is ready for public GitHub release.
