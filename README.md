# ai

Personal, minimal, high-leverage AI engineering setup for a **solo two-model orchestration workflow**:

- **AGY (Frontier / Orchestrator):** explores without bias, designs architecture, reviews diffs, and orchestrates.
- **Executors (`dsh` / OpenCode):** implement, debug, run TDD loops, run parallel research swarms, and operate local CLI tools.

Single source of truth for skills, global orchestration rules, and engineering research. Zero bloat, zero duplicated skills, CLI-first.

## Repository Layout

```text
ai/
├── README.md                  # System map and setup
├── AGENTS.md                  # Repo-only protocol: audit new articles/tools against this setup
├── GEMINI.md -> AGENTS.md     # Symlink so AGY & OpenCode share the same repo-local protocol
├── install.sh                 # Idempotent symlink installer (AGY vs OpenCode separation)
├── rules/
│   ├── global-GEMINI.md       # Machine-global orchestrator rules (~/.gemini/config/GEMINI.md)
│   └── global-AGENTS.md       # Machine-global executor rules (~/.config/opencode/AGENTS.md)
├── docs/
│   └── playbook.md            # Core engineering research & workflow principles
├── skills/                    # Single source of truth for active skills
│   ├── ci/                    # Solo CI/CD (<2 min), pre-push hooks, linters, Harness Engineering
│   ├── debug/                 # Reproducible feedback-loop debugging + empirical proof
│   ├── review/                # Pre-push / pre-release local diff audit (replaces solo PRs)
│   ├── tdd/                   # Strict Red-Green-Refactor for implementation
│   ├── report/                # 60-second self-contained HTML reports (standalone + T3 artifact)
│   ├── deepswarm/             # Parallel deep-research swarm + lossless frontier synthesis
│   └── ardia/                 # Ardia browser CLI automation
└── skills-archive/            # Inactive versioned skills (0 boot tokens; easy to re-enable)
    ├── deploy/                # Vercel deploy + *.gotors.dev subdomains
    ├── landing/               # High-craft product landing pages
    └── screenfast/            # Headless ScreenFast video editing CLI
```

## Skill Allocation (Selective Symlinks)

`install.sh` symlinks only the skills each harness actually needs, keeping context windows clean:

| Skill | Natural trigger | AGY (Orchestrator) | Executors (`dsh` / OpenCode) |
| :--- | :--- | :---: | :---: |
| `ci` | "audit CI", "add hooks/CI", "fix slow CI" | Yes | Yes |
| `debug` | "debug this", "diagnose this bug/regression" | Yes | Yes |
| `review` | "review before push/release" | **Yes** | No |
| `deepswarm` | "run a deepswarm / research swarm" | **Yes** | No *(loaded by path on demand)* |
| `tdd` | "implement with TDD" | No | **Yes** |
| `report` | "make a report of these benchmarks" | Yes | Yes |
| `ardia` | "open/read this in Ardia" | Yes | Yes |

- **AGY** sees **6 skills** (`~/.gemini/config/skills/`).
- **Executors (`dsh` / OpenCode)** see **5 skills** (`~/.dsh/skills/` and `~/.config/opencode/skills/`).
- Inactive repo skills live in `skills-archive/`; private local-only skills stay in `~/.config/opencode/skills-archive/` outside this public repo.

## Install / Sync

```bash
git clone https://github.com/diegraldev/ai.git ~/ai
cd ~/ai && ./install.sh
```

## Evolving This Setup

When you find a promising new article, post, paper, or tool:
1. Open an agent inside `~/ai`.
2. Paste the link or content.
3. `AGENTS.md` automatically puts the agent into **Setup Auditor Mode**: it evaluates the idea against `docs/playbook.md`, applies the Inverse Trust Pyramid filter, and outputs a strict **Adopt / Adapt / Reject** verdict before changing anything.
