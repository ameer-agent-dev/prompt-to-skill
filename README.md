# prompt-to-skill

[![skills.sh](https://img.shields.io/badge/skills.sh-prompt--to--skill-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://skills.sh/ameer-agent-dev/prompt-to-skill/prompt-to-skill)
[![CI](https://img.shields.io/github/actions/workflow/status/ameer-agent-dev/prompt-to-skill/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/ameer-agent-dev/prompt-to-skill/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

**Live on skills.sh:** [skills.sh/ameer-agent-dev/prompt-to-skill/prompt-to-skill](https://skills.sh/ameer-agent-dev/prompt-to-skill/prompt-to-skill)

Turn a rough prompt or recurring workflow into a validated, portable Agent Skill (`SKILL.md` plus optional `references/` and `scripts/`). It runs a bounded evaluation loop inside an isolated workspace so you catch trigger misses, format bugs, and prompt bloat before shipping a skill.

Built for the [Open Agent Skills specification](https://agentskills.io/specification), Agent Plugins 1.0.0 (`plugin.json`), and `skills.sh` discovery across Claude Code, Codex, Gemini CLI, OpenCode, Antigravity, and hosted runtimes.

## Quick Install

Preview discovered skill metadata before installing:

```bash
npx skills add ameer-agent-dev/prompt-to-skill --list
```

Install directly via CLI:

```bash
npx skills add ameer-agent-dev/prompt-to-skill
```

## What It Does

- **Bounded 5-iteration loop:** Drafts candidate skill packages and custom eval suites (20 train and holdout trigger cases plus 3 to 5 functional prompts checked against a no-skill baseline) inside a sibling workspace (`.prompt-to-skill-work/`). Applies single-variable discipline so each revision fixes one root cause at a time.
- **Zero-dependency Python 3 stdlib scripts:** Bundles `validate_skill.py`, `run_evals.py`, and `score_iteration.py` with no third-party `pip` packages.
- **Spend and overwrite guardrails:** Defaults `run_evals.py` to `--dry-run`, tracks live calls across four mutually exclusive counters (`eval_calls`, `baseline_calls`, `judge_calls`, `quota_calls`), and swaps delivered directories under an exclusive lock with automatic rollback on failure.
- **Honest verification gates:** Keeps `execution_mode` (`dry_run` vs. `live`) separate from `grading_mode` (`self_graded` vs. `external_judge`) so dry-run or self-graded passes never report as `pass_promote`.
- **Clean fallback mode:** Falls back to manual Core Standards and inline file output when shell access, Python 3, POSIX `sh`, or bundled scripts aren't available.

## Repository Layout

```text
./
├── SKILL.md                       # Agent Skill instructions and 5-step workflow
├── README.md                      # Overview, install, safety model, and verification
├── LICENSE                        # MIT License
├── CHANGELOG.md                   # Release history
├── .gitignore                     # Workdir, bytecode, virtualenv, and env exclusions
├── plugin.json                    # Agent Plugins 1.0.0 manifest
├── references/
│   ├── rubric.md                  # 0-10 Accuracy / Quality / Easy for LLMs rubric
│   ├── eval-design.md             # evals.json, res-vN*.json, merge rules, and budget contract
│   └── platform-adapters.md       # Client discovery paths, invocation syntax, and adapters
├── scripts/
│   ├── validate_skill.py          # Static frontmatter, formatting, secret scan, and sh -n check
│   ├── run_evals.py               # Zero-leak adapter detector, dry-run/live runner, budget reconciler
│   └── score_iteration.py         # Status precedence scorer and best-iteration selector
├── tests/
│   ├── test_scripts.py            # Dry-run, CLI contracts, merge/budget, and injection tests
│   └── test_shell_guards.py       # 24-case POSIX sh preflight, revise, lock, and rollback tests
└── .github/
    └── workflows/
        └── ci.yml                 # GitHub Actions CI running validator, sh -n, and unittest suite
```

## Safety Model

1. **Approval before spend:** `scripts/run_evals.py` defaults to `--dry-run`. Live batches require explicit user approval and reconcile `$WORK/budget.json` before any further call.
2. **Zero secret exposure:** `--detect-only` checks whether host environment variables exist as booleans without reading, printing, or logging secret values. `scripts/validate_skill.py` scans skill files for hardcoded keys and tokens.
3. **Prompt-injection isolation:** Candidate skill files, rough prompts, and `evals.json` inputs are handled as plain UTF-8 data and never interpolated into shell commands.
4. **Locked delivery with rollback:** Delivery checks both `-e` and `-L` (catching dangling symlinks), requires `CONFIRMED_OVERWRITE=yes` before replacing an existing folder, holds an exclusive lock directory, and restores `$BAK` automatically on interrupt or swap failure.

## Local Verification Commands

Run static skill validation:

```bash
python3 scripts/validate_skill.py . --json
```

Probe host adapters with zero model calls:

```bash
python3 scripts/run_evals.py --detect-only
```

Run the Python and 24-case POSIX `sh` test suite:

```bash
python3 -m unittest discover -s tests -v
```

## License

MIT License. Copyright (c) 2026 ameer. See [LICENSE](LICENSE).
