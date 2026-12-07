# sidequests

An agent skill ([`SKILL.md`](./SKILL.md)) that encourages coding agents to use idle wait time—while a hook, PR/MR monitor, long-running script, subagent watch, or timer is waiting—for small, high-value housekeeping and research work that is not worth a dedicated human prompt.

## What It Does

- **Turns idle waits into useful work**: Guides agents to pick up small improvements during wait windows instead of sitting idle.
- **Protects the main task with two safety tiers**:
  - **Tier 1 (read-only, zero-diff)**: Safe during any wait, including open PR reviews and active CI. Includes task-focused web research, repository reconnaissance, diff audits, and drafting in notes.
  - **Tier 2 (scoped local polish)**: Safe during active development when no other agent or CI run owns the files. Includes comment cleanup, `README.md` and doc updates, and small local housekeeping.
- **Interruptible by design**: Agents work in short, atomic slices, yield so hook wakes and notifications arrive promptly, immediately drop sidequests (reverting incomplete edits if needed) when main work resumes, and continue later.
- **Persistent tracking**: Uses a lightweight `Sidequests` workspace note (or `$TMPDIR/sidequests.md` outside workspace-note environments) to track `In Progress`, `Queue`, `Findings`, `Done`, and `Parked / Abandoned` items.

## Installation

Clone this repository directly into your agent harness's skills directory, or copy `SKILL.md` into a `sidequests/` folder.

### User-level (all projects)

```bash
# Shared Agent Skills / Intent
git clone https://github.com/spullara/sidequests.git ~/.agents/skills/sidequests

# Claude Code
git clone https://github.com/spullara/sidequests.git ~/.claude/skills/sidequests

# Antigravity global config
git clone https://github.com/spullara/sidequests.git ~/.gemini/config/skills/sidequests
```

### Project-level (checked into a repository)

Copy `SKILL.md` into your project's skills folder so the whole team gets it:

```bash
# Agent Skills / Antigravity / Intent
mkdir -p .agents/skills/sidequests
curl -fsSL https://raw.githubusercontent.com/spullara/sidequests/main/SKILL.md -o .agents/skills/sidequests/SKILL.md

# Claude Code
mkdir -p .claude/skills/sidequests
curl -fsSL https://raw.githubusercontent.com/spullara/sidequests/main/SKILL.md -o .claude/skills/sidequests/SKILL.md
```

Once installed, agents discover `sidequests` automatically from the YAML frontmatter in `SKILL.md` and load it when entering a wait or when you ask them to work on sidequests.

## Repository Contents

- [`SKILL.md`](./SKILL.md) — Skill frontmatter, safety tiers, interruptible execution loop, `Sidequests` note template, and examples.
