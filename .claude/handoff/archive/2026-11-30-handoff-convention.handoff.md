---
status: done
created: 2026-11-30
completed: 2026-11-30
---
# Align handoffs with the global convention

## Goal
Bring `.claude/handoff/` in line with "Handoffs and plans" in `~/.claude/CLAUDE.md`, and keep
plan-mode files out of the public repo.

## Constraints
- Convention: `YYYY-MM-DD-<slug>.handoff.md`, frontmatter `status: active|done|superseded`,
  `created:`, `completed:`; finished ones move to `.claude/handoff/archive/`.
- `00-original-brief.md`, `01-research-digest.md`, `02-execution-plan.md` may be project docs,
  not handoffs. Decide per file: convert to a handoff, or move it out of `.claude/handoff/`
  (e.g. `docs/` or `PLAN.md`). Ask me if unclear.
- Set `status` from git history, not the file's own prose (git wins).
- Use `git mv` so history follows. Don't delete anything.
- This repo is public: `.claude/plans/` must be gitignored (plansDirectory now writes there).

## Done when
- Every `.md` at the top level of `.claude/handoff/` matches the naming and has frontmatter;
  done ones are in `archive/`.
- `.gitignore` ignores `.claude/plans/`.
- This handoff is set to `done` and archived.
