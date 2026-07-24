# claude-skills

A personal collection of [Claude Code](https://code.claude.com) skills. Each skill
lives under `.claude/skills/` and is picked up automatically by Claude Code whenever
this repo is open — no separate install step needed.

## Structure

```
.claude/
└── skills/
    ├── omr-coding-standard/
    │   ├── SKILL.md
    │   └── references/
    │       ├── coding-standard.md
    │       └── java-guidance.md
    └── <next-skill>/
        └── SKILL.md
```

Each skill is a folder containing a required `SKILL.md` (YAML frontmatter +
instructions) and, optionally, extra files:

- `references/` — docs/rules Claude reads into context only when the skill triggers
- `scripts/` — executable helpers for deterministic, repetitive steps
- `assets/` — templates, fonts, or other files used in the skill's output

## Current skills

| Skill | Description |
|---|---|
| [`omr-coding-standard`](.claude/skills/omr-coding-standard/SKILL.md) | Enforces the OMR/OpenJ9 C and C++ coding standard when writing, editing, or reviewing C/C++ code, plus a transferable-subset guide for Java code in the same codebase. |

## Usage

Skills in this repo are **project-level** — they only activate when Claude Code is
run from inside this repo, or a repo that includes this one as a submodule / copies
these files in.

Claude triggers a skill automatically when your request matches its description —
you don't need to name it. If you want to force a specific skill, just say so
explicitly, e.g. "review this using the omr-coding-standard skill."

To use these skills in a *different* repo, copy the relevant folder from
`.claude/skills/` into that repo's own `.claude/skills/` directory (or into
`~/.claude/skills/` for a personal, all-projects install).

## Adding a new skill

1. Create a new folder: `.claude/skills/<skill-name>/`
2. Add a `SKILL.md` with frontmatter:
   ```markdown
   ---
   name: skill-name
   description: What it does and when to use it — be specific and a little "pushy" about trigger conditions, since this is the main thing Claude uses to decide when to consult it.
   ---

   # Skill body — instructions, principles, output format, etc.
   ```
3. Drop any reference docs, scripts, or templates the skill needs into
   `references/`, `scripts/`, or `assets/` inside that same folder.
4. Update the table above.
5. Commit and push.

Anthropic's own [skill-creator](https://github.com/anthropics/skills) skill is a
good way to draft, test, and iterate on a new skill before committing it here.
