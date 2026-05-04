# Scaffolding a New aim-opencode Project

> For agents and operators who want to start a new project powered by aim-opencode.

## Quick Start (TL;DR)

```bash
# 1. Clone the OS
git clone https://github.com/d3c12yp7012/aim-opencode.git my-project
cd my-project

# 2. Run the bootstrap (no sudo required)
bash scaffold.sh

# 3. Activate the alias
source ~/.bashrc

# 4. Initialize
my-project init --headless
```

That's it. Your project is ready with LanceDB RAG, 5 skills, 2 agents, and full test suite.

## What Scaffolding Does

`scaffold.sh` handles everything agents normally forget:

| Step | What happens |
|---|---|
| 1. Fresh git | Re-initializes `.git` with a single clean commit (no upstream history) |
| 2. Venv | Creates `venv/` and installs all Python dependencies |
| 3. Alias | Registers `<project-name>` CLI alias in `~/.bashrc` |
| 4. Dirs | Creates `archive/`, `memory-wiki/`, `memory_lance/`, `continuity/` |
| 5. Branch | Ensures you're on `main` (deletes `opencode` upstream branch) |
| 6. Remotes | Removes all git remotes (clean isolation) |

After scaffolding, `my-project init --headless`:
- Seeds `opencode.json` with agent and plugin configs
- Bootstraps the Engram brain (733+ foundation fragments)
- Ingests `aim_os.engram` cartridge into DataJack library
- Sets up hooks via the TypeScript plugin system

## The Alias System

The project name becomes the CLI alias. Examples:

| Project dir | Alias | Command |
|---|---|---|
| `my-project` | `my-project` | `my-project search "query"` |
| `opencode-locomo` | `opencode-locomo` | `opencode-locomo init --headless` |
| `aim-benchmarks` | `aim-benchmarks` | `aim-benchmarks update fork --dry-run` |

The alias maps to `venv/bin/python aim_core/aim_cli.py` behind the scenes.

## Commands Available After Scaffolding

| Command | What it does |
|---|---|
| `<alias> search "query"` | Hybrid LanceDB semantic + FTS search |
| `<alias> search "query" --full` | Show full content of results |
| `<alias> map` | Print knowledge map (index of all indexed documents) |
| `<alias> update fork --dry-run` | Preview upstream OS sync |
| `<alias> update fork` | Sync OS with upstream (if remotes configured) |
| `<alias> pulse` | Generate session handoff document |
| `<alias> crash` | Crash recovery protocol |
| `<alias> init --reinstall` | Full reinstall with backup |
| `<alias> sync-issues` | Sync GitHub issues to local ledger |
| `<alias> wiki process` | Process `memory-wiki/_ingest/` files |
| `<alias> doctor` | Run diagnostic checks |

## OS Updates vs Project Code

After scaffolding, your project has two layers:

1. **OS layer** (aim_core/, .opencode/, hooks/) — shared engine code
2. **Project layer** (your code, data, memory-wiki/) — your application

To update the OS without touching your project code:

```bash
# Add the OS repo as a remote (one-time)
git remote add os https://github.com/d3c12yp7012/aim-opencode.git

# Pull OS updates
git fetch os opencode
git merge os/opencode --strategy-option=theirs -- aim_core/ .opencode/ hooks/

# Run tests to verify nothing broke
pytest tests/ -x -q
```

The conflict zones ([[Architecture#Conflict Zones]]) are documented and tracked.

## Headless Agent Workflow

When an agent needs to scaffold a new project (e.g., for a benchmark):

```bash
git clone https://github.com/d3c12yp7012/aim-opencode.git /path/to/project
cd /path/to/project
bash scaffold.sh
source ~/.bashrc
$(basename $(pwd)) init --headless
```

No interactive prompts. No sudo. Works in tmux sessions and CI.

## Common Issues

| Problem | Fix |
|---|---|
| `command not found: my-project` | Run `source ~/.bashrc` or open new terminal |
| `sudo: a terminal is required` | Use `scaffold.sh` instead of `setup.sh` (no sudo) |
| Missing Python deps | `pip install -r requirements.txt` |
| LanceDB search fails | Run migration: `python -c "from aim_core.lance_backend import VectorBackend; VectorBackend().migrate_from_sqlite()"` |
| Keyring errors | Install keyring CLI backend: `pip install keyrings.alt` and set API keys manually |

Back to [[Home]]
