# Accounts and agent CLIs

[Back to README](../README.md)

## Account and CLI connections (source upgrade)

The Overview first-run panel and Agents page offer official browser sign-in for
Codex, Copilot and GitHub CLI. No login or model prompt is started merely by
opening the panel. The selected CLI opens the system browser; GitHub's one-time
code is shown temporarily and cleared on completion/cancel/expiry. CLI output
and credentials are not stored in AgentForge events or browser storage. Codex
login requires keyring storage; Copilot/GitHub require an explicit acknowledgment
of their own file-storage fallback, and automatic login is blocked if the OS
credential store is unavailable or GitHub environment tokens override OAuth.
Existing sessions can be checked separately. Antigravity currently requires its
official app/CLI sign-in; no unsupported login command is invented.

Google AgentForge identity, broker sessions and per-user profiles remain under
implementation; CLI login does not fulfill Google verification. See the
[approved linking proposal](DESKTOP_ACCOUNT_AGENT_LINKING_PROPOSAL.md) and
[current implementation checkpoint](ACCOUNT_LINKING_PROGRESS.md). The `v0.1.0-alpha.4` installers (macOS Apple silicon and Windows x64) include the
account directory sync, Desktop `AccountPanel`, and task card / sidebar UX updates from
`97b1ee3`.

License Hub + user/license/device admin is published at
[Docker Hub](https://hub.docker.com/r/jtuongdev/agentforge-admin), tag
`0.1.0-admin.1` (`sha256:9bdba684a6fac0003b6467ab8f04d49984564b46b650abadf980d48bf5bc0e52`),
for Linux amd64/arm64, and deployed at
[agentforge-admin-0-1-0-admin-1.onrender.com/admin/](https://agentforge-admin-0-1-0-admin-1.onrender.com/admin/).
Follow the [self-deployment guide](../deploy/license-hub/README.md).

## Environment verified on 2026-11-04

| Tool | Observed | Integration |
|---|---|---|
| JDK / javac | 27.0.1; project targets Java 17 | Maven validation, when Maven is installed |
| Maven | 3.10.0 installed after initial survey; no Maven Wrapper in the repo | `mvn clean verify` |
| Python | 3.14.7 | FastAPI API and orchestration engine |
| Git | 2.39.5 | Isolated worktrees and branches |
| GitHub CLI | 2.97.0; authenticated as `jtuongdang`, `repo`/`workflow` scopes | Push and Draft PR after explicit approval |
| Codex CLI | 0.166.0; logged in with ChatGPT | Headless `codex exec` adapter |
| GitHub Copilot CLI | 1.0.105; installed via npm, authenticated prompt smoke check passed | Headless `copilot --prompt` adapter; one concurrent task |
| Antigravity CLI | 1.5.0; installed using Google's installer; headless prompt auth succeeded | Headless `agy --print` adapter; sandboxed `accept-edits` mode; one concurrent task |

The initially surveyed Java repository had 13 local modifications at survey time. This project does not modify, stage, reset, or clean that working tree. Its worker uses separate Git worktrees from committed refs.

Codex and Antigravity can run tasks after their supported credential check succeeds. Copilot browser login and an explicit paid credential probe are available, but automatic Copilot execution is paused pending scoped-tool/sandbox acceptance; global CLI settings do not establish a safe boundary for a new installation. Antigravity runs with its per-session terminal sandbox and `accept-edits` mode; task-scoped permission rules allow Maven commands but deny Git publishing, MCP, external URLs, and destructive commands. The account reported `auto` mode unavailable, so the adapter does not request it or bypass permissions.
