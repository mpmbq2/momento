# Momento

A reconstructive memory and planning system for coding agents running in [opencode](https://github.com/sst/opencode).

## Philosophy

Memory is not a recording — it's a **trail of breadcrumbs**. Agents navigate a hierarchy of markdown documents from abstract summaries down to specific details, reconstructing only the context they need for the current task.

## How It Works


memory/INDEX.md → L0: Global memory map (~100 tokens)
└── domain/INDEX.md → L1: Domain summary (~200-500 tokens)
└── OVERVIEW.md → L2/L3: Topic summary (~300-800 tokens)
└── leaf.md → L4: Full detail (~500-2000 tokens)

The agent always starts at L0 and only descends when it needs more detail. Most tasks resolve at L2.

## Commands

| Command | Purpose |
|---------|---------|
| `/remember <task>` | Reconstruct memory context for a task |
| `/consolidate` | Write session learnings into memory after work |
| `/plan <goal>` | Create or update a task plan |
| `/review-plan` | Review the current active plan |
| `/memory-init <project>` | Scaffold memory for a new project |
| `/memory-status` | Check memory health and staleness |

## Setup

1. Clone this repo (or copy the structure into your project root)
2. Open the project in opencode
3. Start working — the `AGENTS.md` instructs the agent to use the memory system automatically

## Structure
memory/
├── INDEX.md # Global memory map
├── projects/ # Per-project context, decisions, sessions
├── patterns/ # Learned debugging & refactoring strategies
├── preferences/ # User coding style and tooling choices
└── plans/ # Active and archived task plans
templates/ # Templates the agent copies for new entries
.opencode/commands/ # Slash commands for memory operations
AGENTS.md # Core agent instructions

## License

MIT
