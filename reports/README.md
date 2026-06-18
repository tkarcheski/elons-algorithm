# reports/ — local scratch only (do NOT commit real audits)

> **⚠️ This skill repo is PUBLIC.** Anything committed under `reports/` here is
> published to the world. An Elon-algorithm report is, by design, a deep internal
> disclosure (every requirement with a *named owner*; every file, table, config
> knob, and process step of the audited subsystem). **Never commit a real audit
> into this directory.**

This directory is **gitignored** (see the repo-root `.gitignore`): every file in
it is ignored except this README and `.gitkeep`. It exists only so the skill has
a local place to scribble if needed.

## Where real reports go

The skill writes each audit **into the consuming (parent) project**, not here.
Default location:

```
<parent-project-root>/ai/audits/YYYY-MM-DD-<short-target-slug>.md
```

That keeps the disclosure under the parent project's own privacy policy
(private repo / its own `.gitignore`). See [`../SKILL.md`](../SKILL.md) →
"Write the report".

## Template

```markdown
# Elon's Algorithm audit — <target>

**Date:** YYYY-MM-DD
**Target:** <what is under review>
**Boundary:** <in scope / out of scope>
**Goal context (owner):** <named owner's stated purpose>

## Step 1 — Make the requirements less dumb

| # | Requirement (as built) | Named owner | Justification (alleged) | Verdict |
|---|---|---|---|---|
| R1 | ... | *person, not a dept* | ... | keep / soften / **dumb — drop** |

## Step 2 — Delete the part or process step

| Part / step | What breaks if deleted | Can we delete? | Add-back? |
|---|---|---|---|
| ... | concrete consequence | yes / no / try it | none / partial |

## Step 3 — Simplify / optimize  (survivors of Step 2 only)

## Step 4 — Accelerate cycle time

## Step 5 — Automate (last)

## Summary

- **Verdict:** what to delete / keep / simplify / accelerate / automate.
- **Deletion accounting:** proposed vs. expected add-back (the ~10% check).
- **Open questions / owners to chase:** unnamed requirements, unjustified parts.
```
