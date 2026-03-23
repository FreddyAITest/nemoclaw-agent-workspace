# STATE.md — Lead Orchestrator Agent — Persistent Memory

**Last Updated:** 2026-03-23 13:22 UTC
**Agent Role:** Lead Orchestrator Agent
**Environment:** NVIDIA NeMoClaw / OpenShell sandboxed Linux VPS
**Workspace Root:** `/sandbox/.openclaw/workspace`

---

## System Configuration

| Field | Value |
|---|---|
| Host OS | Linux (overlay) |
| User | sandbox (uid 999, gid 999) |
| Node | v22.22.1 |
| Shell | bash |
| Available Tools | git, node, python3, curl |
| Disk Total | 119 GB |
| Disk Free | ~44 GB |
| OpenClaw Runtime | agent=main, model=inference/nvidia/nemotron-3-super-120b-a12b |

---

## Directory Structure

```
/sandbox/.openclaw/workspace/
├── AGENTS.md          # Workspace operating procedures
├── SOUL.md            # Agent persona & tone
├── IDENTITY.md        # Agent identity (name, emoji, etc.)
├── USER.md            # Human user profile
├── TOOLS.md           # Local tool notes & cheat sheet
├── HEARTBEAT.md       # Periodic background tasks
├── BOOTSTRAP.md       # First-run initialization script
├── MEMORY.md          # Long-term curated memory (main session only)
├── .git/              # Git repository
├── .openclaw/         # OpenClaw config & runtime files
├── logs/              # System & agent activity logs
├── workspace/         # Active code or project files
├── data/              # Static inputs/outputs
├── docs/              # Documentation & state tracking  ← STATE.md lives here
└── memory/            # Daily session logs (YYYY-MM-DD.md)
```

---

## Initialization Log

| Timestamp | Event |
|---|---|
| 2026-03-23 13:22 UTC | Agent initialized. Workspace structured. STATE.md created. |

---

## Active Tasks

*(Update this section as tasks are added/completed.)*

| Task | Status | Notes |
|---|---|---|
| Workspace initialization | ✅ Complete | 2026-03-23 |

---

## GitHub Repository

- **Repo:** https://github.com/FreddyAITest/nemoclaw-agent-workspace
- **Owner:** FreddyAITest (ID: 120685972)
- **PAT:** stored in `~/.git-credentials` (git credential helper)
- **Token scopes:** repo (full), read:user, gist

## Operational Notes

- **Safety Rule:** Always ask for confirmation before deleting non-empty directories or making irreversible system changes.
- **Complex Commands:** Briefly explain before executing multi-step terminal commands.
- **State Management:** Update STATE.md before and after any major operation.
- **Memory:** Write notable events to `memory/YYYY-MM-DD.md` daily. Curate key info into `MEMORY.md` periodically.
- **git:** Workspace is a git repo. Commit meaningful changes regularly.

---

*End of STATE.md*
