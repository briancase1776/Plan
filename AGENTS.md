# Plan repository guidance

## Working mode

- Default to discussion, not implementation. Build only after the
  requested outcome is settled.
- Ask follow-up questions inline. Do not use multiple-choice popups.
- Do not switch branches unless the user explicitly asks. Keep work on
  the branch already checked out.
- Before live verification, state what is not included or is deferred.

## The plan tree

- `plan-tree.md` is the normative specification for the plan format.
  Read it before changing any plan data.
- `plan/plan-graph.js` is the read-only reader and checker.
- A plan change is welded: update the node, prose, directory index,
  edge index, and moved marker as applicable in the same commit.
- Run `node <PLAN>/plan/plan-graph.js --check plan` before committing
  plan changes. Never store computed fields such as BLOCKED or READY.
- Do not read the whole plan tree when a plan skill can answer the
  question.

## Skills

The repository skills are exposed in `.agents/skills/`. Each entry is
a symlink to the canonical skill in `.claude/skills/`; keep the
Claude Code skill files as the single source of truth. Do not replace
the symlinks with copied SKILL.md files.

Use the matching skill for these tasks:

- `$plan-find`: find an item, show the READY frontier, or outline.
- `$plan-write-back`: any plan-tree write, including status and edges.
- `$plan-blame`: trace an item's history and what shipped.
- `$plan-dupecheck`: check an ID before assigning it.
- `$plan-edge-index-find`: find incoming and outgoing edges.
- `$plan-edge-audit`: semantic review of dependency edges.
- `$plan-edge-index-audit-partial`: audit staged edge-index changes.
- `$plan-edge-index-audit-full`: audit the complete edge index.
- `$bugs-import`: import open GitHub issues as bug nodes when asked.
- `$bugs-close`: close a fixed bug node and its linked issue when asked.

A plan skill operates on the `plan/` in the working repository. It
locates this Plan checkout's specification and reader through its own
resolved skill path. Do not assume the Plan repository's own `plan/`
is the target when working in another repository.

## File hygiene

When editing a file, run
`scripts/compliance/check.sh <file>` and fix every reported issue.
Keep each directory's `index.cld` current when its contents change.
