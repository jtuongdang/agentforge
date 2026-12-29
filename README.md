English | [Tiếng Việt](README.vi.md)

[Safety boundaries](docs/SAFETY.md) · [Accounts and CLIs](docs/CONNECTIONS.md) · [Desktop install](docs/DESKTOP_INSTALL.md) · [Building](docs/BUILDING.md)

# AgentForge

> **Run several coding agents on one repository without letting them collide.** Every task gets its own Git worktree, has to pass your checks, and waits for you before anything is pushed.

[![License: PolyForm Noncommercial](https://img.shields.io/badge/License-PolyForm%20NC%201.0.0-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/jtuongdang/agentforge?include_prereleases)](https://github.com/jtuongdang/agentforge/releases)
![Python](https://img.shields.io/badge/Python-FastAPI-3776ab)
![React](https://img.shields.io/badge/React-TypeScript-3178c6)
![Tauri](https://img.shields.io/badge/Desktop-Tauri-24c8db)
![Status: alpha](https://img.shields.io/badge/Status-alpha-orange)

![Task list with branch, scope and acceptance criteria for each task](docs/screenshots/tasks.webp)

*Sample repository and tasks. The app window is titled DevAgent Orchestrator.*

---

## Overview

AgentForge is a local app that hands coding tasks to agent CLIs such as Codex and Antigravity. You describe the task, which files it may touch and how to tell it is done. AgentForge takes care of the branch, the worktree, the checks and the review queue.

```
You: "Validate phone numbers on signup", only src/signup/**
  → New branch and worktree, cut from the base you chose
  → An agent works there; your own checkout is never touched
  → Changes outside src/signup/** are rejected
  → Your project's checks run
  → You read the diff, then keep it local or approve a draft PR
```

It cannot merge or force-push. Those actions are not implemented.

---

## Features

- **One worktree per task**, so agents work side by side and your uncommitted changes stay out of their way
- **File scopes**: each task lists the files it may change, and anything else is blocked before commit
- **Real checks**: Maven is detected automatically; Node, Python, Go and custom commands can be configured
- **Priorities and dependencies**, with overlapping tasks held back until it is safe to start
- **Two separate approvals**: one to push, one to open a draft PR
- **Fleet limits** for parallel runs, parallel builds and reserved disk space
- **IDE handoff**: export a task package for agents that have no CLI
- **Local by default**: SQLite storage and an API that listens only on your own machine

![Fleet page with run, build and disk limits](docs/screenshots/fleet.webp)

### Agent support

| Agent | Status |
|---|---|
| Codex CLI | Runs tasks after a sign-in check |
| Antigravity CLI | Runs tasks after a sign-in check, in its own sandbox |
| GitHub Copilot CLI | Sign-in works; automatic runs are paused for now |
| Any IDE-only agent | Through an exported handoff package |

---

## Installation

Download the **v0.1.0-alpha.4** prerelease:

| Platform | Installer |
|---|---|
| macOS, Apple silicon | [DMG](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_macos-arm64.dmg) |
| Windows x64 | [EXE](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_windows-x64-setup.exe) or [MSI](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_windows-x64.msi) |

These are internal alpha builds and are not signed or notarized for public distribution. Compare the file with [SHA256SUMS](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/SHA256SUMS) before installing. First launch and backups are covered in [Desktop install](docs/DESKTOP_INSTALL.md).

You also need Git, plus at least one agent CLI that you have signed in to. AI runs require a license or trial tied to your device; your projects stay readable without one.

---

## Usage

1. **Register a repository.** Pick a local Git checkout and its base branch.
2. **Set the check command**, for example `npm test`.
3. **Add an agent** from the Agents page.
4. **Create a task** with an objective, acceptance criteria and the files it may touch.
5. **Review the result**, then complete it locally or approve a draft PR.

A good task is small and has a clear boundary:

```
Title:     Add pagination to the orders list
Objective: Return orders in pages of 50 with a stable sort order.
Files:     src/orders/**
Done when: checks pass, only files in scope change
```

---

## Run from source

You need Python 3, Node.js and Git.

```sh
git clone https://github.com/jtuongdang/agentforge.git
cd agentforge
./scripts/dev.sh
```

The script creates `.venv`, installs the dependencies, and starts the API on `127.0.0.1:8765` and the dashboard on `127.0.0.1:5173`.

> **Known issue:** opened in a browser, the dashboard can report "Local API session could not be established", because the API expects an `Origin` header that browsers leave out of same-origin requests. The packaged desktop app is the supported way to use AgentForge.

Run the tests and the dashboard build:

```sh
.venv/bin/python -m pip install -r backend/requirements-dev.txt
sh scripts/test.sh
```

---

## File structure

```
agentforge/
├── backend/app/          # FastAPI service: scheduler, worktrees, checks, PRs
├── backend/tests/        # Python tests
├── dashboard/            # React dashboard and Tauri desktop shell
├── license-hub/          # License and device service (.NET)
├── deploy/license-hub/   # Self-hosting guide for License Hub
├── scripts/              # Development, packaging and maintenance
└── docs/                 # Safety, install, building and design notes
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Task is blocked before running | No check command fits the project | Set one in the repository settings |
| Change is rejected | It touched files outside the task's scope | Widen the scope, or split the task |
| Draft PR cannot be created | The base branch exists only on your machine | Push the base branch first, or finish the task locally |
| A run shows as failed after a restart | Interrupted runs are not resumed | Check the kept worktree, then run the task again |

## License

[PolyForm Noncommercial 1.0.0](LICENSE) © 2026 J Tuong. Third-party components keep their own licenses, listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
