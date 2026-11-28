# REVIEW.md

This file is the review guide for our coding workers and human reviewers: what to flag, at what severity, and what to skip. Claude's managed Code Review and Approvals are not installed (the owner's plan is Max, not Team or Enterprise), so nothing here is enforced by a GitHub check. The local `/code-review` command does not read this file; it reads `CLAUDE.md`. Put rules you want in both places in `CLAUDE.md`.

## What matters most here
shop-floor is a kitbag profile: instructions, commands, rules and skills that other people install into their own agents with `kitbag apply`. Almost everything is Markdown and shell, so a wrong sentence is a bug.

Flag these as Important:
- **Instructions run on other people's machines.** A change to `instructions.md`, `skills/**` or `rules/**` alters the behaviour of every install. Flag any instruction that is ambiguous, contradicts another file, or tells an agent to do something destructive or external (push, post, delete, spend) without a stated limit.
- **Shell scripts** (`file-followup.sh`, `labels.sh`, `launch-worker.sh`, `post-edit-check.sh`): quoting, `set -e` behaviour, and any command that touches a path outside the project. Each needs a matching case in `tests/`.
- **README claims.** The README states numbers and behaviour. Anything not backed by the repo or the linked article is a finding.
- **Secrets.** None in the profile. `kitbag.toml` carries no tokens. The profile has no MCP servers or permission rules by design; adding either is a finding.
- **`needs-me`** (small Rust helper): `cargo clippy -D warnings` clean, and no network access.
- **Consistency.** Command names and label names must match across `commands/`, `skills/` and `rules/`.

## Calibration
- Typos and wording nits: Nit, at most 3 per review. The README's lower-case house style is intentional; do not flag it.

## Skip
`needs-me/Cargo.lock`.
