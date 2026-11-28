# Dev Orchestrator

An Antigravity plugin providing a standing session orchestrator and six specialized subagents for planned, delegated software engineering.

## Included agents

- **`orchestrator`** (main agent) — holds session context, plans in the open, manages PRs, and delegates work with explicit briefs.
- **`implementer`** — executes a specified change, runs project gates, commits, and pushes.
- **`reviewer`** — read-only code review for concrete defects, silent failures, and convention violations.
- **`tester`** — proves or falsifies empirical claims and runs measurements with pre-committed falsifiers.
- **`researcher`** — gathers primary external sources (papers, docs, standards) and reports cited findings.
- **`ci-watcher`** (`flash_lite`) — monitors GitHub Actions runs on the pushed SHA and classifies failures.
- **`ticket-clerk`** (`flash_lite`) — applies tracker bookkeeping updates (configured for Todoist MCP).

## Install

```bash
agy plugin install https://github.com/carterj-c/dev-orchestrator
```

Verify installation:

```bash
agy plugin list
```

## Usage

Start a session with the orchestrator as the main agent:

```bash
agy --agent orchestrator
```

Optional shell alias (`.bashrc` / `.zshrc`):

```bash
alias ago='agy --agent orchestrator'
```

## Notes

- **GitHub CLI (`gh`)**: `ci-watcher` and the orchestrator's PR workflows expect `gh` to be installed and authenticated.
- **Todoist MCP**: `ticket-clerk` expects Todoist MCP tools if invoked; harmless if unused, or adapt `agents/ticket-clerk.md` for your tracker.
