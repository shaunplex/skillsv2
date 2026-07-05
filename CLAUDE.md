# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repo is

A library of domain-agnostic **agent skills** — compressed operational
memory for coding agents, reused across projects. It is content-only:
markdown skill files plus a couple of helper scripts. There is no build
step, no test suite, no CI, and no application code. It doubles as a
Claude Code plugin (via `.claude-plugin/plugin.json`) and is installable
into any skills-aware harness with `npx skills add`.

The skills implement one composed loop ("software factory"): map unknowns
(`explore-unknowns`) → slice the goal into independently verifiable pieces
(`write-spec`) → build slice by slice with reviews (`implement-spec`,
`refactor-clean`, the visual-review skills) → archive the spec as a
rationale record (`close-spec`). Every skill is also independently
invocable. The README explains this philosophy; read it before making
changes that touch how skills compose.

## Layout

```
.claude-plugin/plugin.json   Claude Code plugin manifest — curated list of skill paths
README.md                    Human-facing catalog: install instructions + a table per category
assets/                      README images only (not skill assets)
skills/<category>/<name>/    One skill per folder
  SKILL.md                   The skill itself (required; frontmatter: name + description only)
  references/                Optional: material loaded on demand via pointers from SKILL.md
  scripts/                   Optional: repeatable fragile operations (e.g. visual-parity-diff.mjs)
```

Current categories: `authoring`, `engineering`, `graphics`, `visual`.
Add a new category folder only when a skill genuinely fits none of these.

## The authoring conventions are themselves skills

This repo is self-describing. The **single source of truth** for how to
write, structure, and prune a skill is
[skills/authoring/write-skills/SKILL.md](skills/authoring/write-skills/SKILL.md);
the way to validate one is
[skills/authoring/eval-skills/SKILL.md](skills/authoring/eval-skills/SKILL.md).
Read `write-skills` in full before creating or editing any skill here —
do not rely on a summary. Non-negotiables it enforces:

- Frontmatter is exactly `name` + `description`. `name` matches the folder
  name, lowercase hyphen-case. The `description` carries the trigger
  conditions — it is the only part loaded before invocation.
- The body is procedure, not essay: short, imperative, one pass to read.
  Push long or conditional material into `references/` behind explicit
  pointers (progressive disclosure).
- No per-skill README, changelog, attribution, or setup notes.
- Examples document the *problem* (the smell, the tell), never a baked-in
  solution; no file paths, line numbers, or current constants that rot.
- Prune against the named failure modes (duplication, sediment, war story,
  no-op, sprawl, implementation index) before committing.

## Workflow: adding or changing a skill

1. Follow `write-skills` for the content; keep folder name and frontmatter
   `name` identical.
2. Cross-link related skills with relative markdown links to their
   `SKILL.md` (see how `explore-unknowns` links `write-spec`).
3. Register the skill:
   - Add a row to the appropriate README table (every skill on disk is
     listed there — one-line description matching the frontmatter's job
     statement).
   - Decide whether to add its path to `.claude-plugin/plugin.json`. The
     manifest is a curated subset, not an auto-generated mirror — some
     skills on disk are deliberately or accidentally unregistered. If you
     add a skill and don't register it, say why; if you notice a drift
     that looks like an oversight, flag it rather than silently "fixing"
     it.
4. Validate by use, per `eval-skills`: run the skill blind in a fresh,
   context-free subagent on a realistic input and judge the artifact.
   There is no other test suite — this is the verification step.

## Conventions for this repo's own docs (including this file)

Follow [skills/engineering/write-docs/SKILL.md](skills/engineering/write-docs/SKILL.md):
docs are principles and pointers, never a mirror of content that will rot.
Do not duplicate skill bodies, the README table, or the manifest contents
here — point at them.

## Git

- Default branch: `main`. Work on feature branches; never push to `main`
  directly.
- Commit messages follow the existing style: imperative summary line,
  e.g. `Add write-tests skill: combined from civsim and chat-app variants`.
- A skill change is usually one commit: the `SKILL.md` (plus any
  `references/`/`scripts/`) together with its README row and manifest
  entry.
