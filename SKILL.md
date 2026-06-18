---
name: elons-algorithm
description: >-
  Runs Elon Musk's 5-step engineering algorithm as a gated, rigid-order audit of
  a target the user chooses — a feature, module, process, config, or subsystem.
  Challenges every requirement (and demands a named owner for each), tries hard
  to delete each part, and only then simplifies, accelerates, and automates — in
  that exact order. Produces a full markdown report written into the consuming
  (parent) project, not into this public skill repo. The whole point is to stop
  teams optimizing or automating things that should not exist.
when_to_use: >-
  Trigger when the user says "run Elon's algorithm", "apply the 5-step
  algorithm", "make the requirements less dumb", "what can we delete here", "audit
  this for over-engineering", "challenge these requirements", or asks for a
  first-principles / delete-and-simplify pass over a feature, module, pipeline,
  config, process, or subsystem. Also reach for it when a design is accreting
  parts, steps, or requirements that nobody can justify by name.
---

# Elon's Algorithm

A disciplined, **rigid-order** audit based on Elon Musk's 5-step engineering
process. The order is the whole point — the most common and most expensive
mistakes happen when people optimize, accelerate, or automate something that
should have been questioned or deleted first.

> "Possibly the most common error of a smart engineer is to optimize a thing
> that should not exist."

## The five steps (and you MUST run them in this order)

1. **Make the requirements less dumb.** Every requirement is guilty until proven
   innocent — *especially* requirements from smart, senior, or well-liked people,
   because those get questioned the least. The only truly fixed requirements are
   the laws of physics; everything else is a recommendation. **Every requirement
   must carry the name of a real person**, never a department ("legal requires
   it", "the platform team said so" — not acceptable). If you can't name who
   owns a requirement, you can't go ask them *why*, and an unchallengeable
   requirement is exactly the kind that's dumb.

2. **Delete the part or the process step.** Try *hard* to delete each thing that
   survived step 1. The bias everywhere is "leave it in, just in case." Fight it.
   **Accounting rule (heuristic floor): if you don't later add back at least
   ~10% of what you deleted, you probably didn't delete enough.** Deleting too
   little is the default failure; deleting too much (and adding a bit back) is
   the target. The ~10% is measured in a single declared unit — see
   [The ~10% add-back rule, defined](#the-10-add-back-rule-defined) for what it
   counts and how, so the ratio is reproducible rather than ad-hoc.

3. **Simplify or optimize** — but only what survived steps 1 and 2. Do not
   optimize a part you should have deleted. This is where smart engineers burn
   the most effort for the least value, because optimizing feels productive.

4. **Accelerate cycle time** — only after 1–3. "You're moving too slowly, go
   faster" — *but* if you're still digging your own grave, don't dig it faster.
   Speeding up an unquestioned, bloated process just bakes the waste in.

5. **Automate** — last. The classic, expensive failure (Tesla's Nevada line) was
   running this list in reverse: automate → accelerate → simplify → delete. They
   had to rip the automation back out. Automating a process you haven't yet
   questioned, deleted, and simplified means automating waste.

### Why the order is non-negotiable

Each step is cheaper and higher-leverage than the one after it. Deleting a part
costs nothing to maintain, test, optimize, or automate. So you spend your
question-and-delete budget *first*, on everything, before you spend a single hour
optimizing or automating what remains. Running the list out of order is the
single error this skill exists to prevent.

## How to run this skill

### Step 0 — Scope the review (ask the user first)

Before any analysis, ask the user what is under review. Do not assume. Use a
short multiple-choice question covering at least:

- **What is the target?** A feature / a module or file / a process or workflow /
  a config or schema / a whole subsystem.
- **Where are its boundaries?** What's explicitly in, and what's out of scope.
- **Why does it exist / what is "done"?** The claimed purpose — you'll test this
  in step 1.

Pin these down in writing before continuing. A fuzzy scope produces a fuzzy
report.

### Build the inventory

For the scoped target, enumerate two lists by reading the actual code/config/docs
(not from memory):

- **Requirements & constraints** — every "must", "should", limit, invariant,
  field, flag, validation, or assumption the target is built to satisfy.
- **Parts & process steps** — every component, function, file, dependency,
  config knob, manual step, or stage in the pipeline.

### Run the gates in order, writing one report section per step

You may **not** write the Step 3, 4, or 5 sections until Steps 1 and 2 are
complete. You may **not** recommend simplifying, accelerating, or automating a
part that Step 2 marked for deletion. If you catch yourself doing either, stop
and go back.

**Step 1 — Requirements.** For each requirement produce a row:

| Requirement | Named owner | Justification | Verdict |
|---|---|---|---|
| ... | *person, not a dept* | why it (allegedly) exists | keep / soften / **dumb — drop** |

If a requirement has no nameable owner, that is itself a finding. Challenge each
one against first principles and the laws-of-physics test. List the dumb ones
loudly.

**Step 2 — Delete.** For each surviving part/step:

| Part / step | What breaks if deleted | Can we delete? | Add-back? |
|---|---|---|---|
| ... | concrete consequence | yes / no / try it | none / partial / replacement |

#### The ~10% add-back rule, defined

The add-back check is the gate that answers *"did you delete enough?"* For it to
be falsifiable — for two honest auditors to compute the **same** ratio on the
same change — the unit and the rules below are mandatory. Do **not** improvise a
new "construct count" per audit; that makes the percentage whatever you want it
to be.

**(a) The counting unit.** Count deletions and add-backs in **one declared unit,
fixed at the start of Step 2: an entry on the Step-2 inventory** (the
"Parts & process steps" list you built above — one component, function, file,
dependency, config knob, manual step, or pipeline stage = **one count of 1**).
The *same* unit is the denominator (things deleted) and the numerator (things
added back). Never mix granularities — do not tally a whole subsystem and a
single config line each as "1," and do not switch to lines, targets, or
"constructs" partway through. If a part is genuinely composite and you want to
count its internals, decompose it into inventory entries *before* Step 2 and
count those entries; declare that choice once and apply it to both sides.

  - **Denominator** = number of inventory entries you mark **delete** (verdict
    "yes") in the table above.
  - **Numerator** = number of inventory entries you **add back** (see (b)).
  - **Ratio** = numerator ÷ denominator. The floor is **~10%**.

**(b) What counts as "add-back."** Add-back is narrow on purpose:

  - **Counts as add-back:** re-introducing a deleted inventory entry, or adding a
    *new* entry that **restores capability you deleted** — i.e. you cut
    something, found you needed part of what it did, and put that capability
    back. This is the "I deleted too much, walk one back" signal the rule exists
    to detect.
  - **Does *not* count as add-back:** a pure **consolidation/replacement that
    loses no capability** — e.g. collapsing seven near-duplicate steps into one
    parameterized step. That is a **Step-3 simplification**, not an add-back; the
    seven still count as deletions, the one parameterized replacement does **not**
    count toward the numerator. (Record it in Step 3.) Likewise, a *brand-new*
    capability that wasn't there before is a feature, not an add-back — leave it
    out of this ratio entirely.

  Rule of thumb: if removing the new thing would lose capability that existed
  *before* your deletions, it's add-back; if removing it would only re-introduce
  duplication or bloat, it's simplification.

**(c) It's a heuristic floor, not a target to hit — and it interacts with the
*kind* of change.** ~10% is a smell test against timid deletion, not a quota:

  - A **purge** (you're removing capability/parts outright) should land **near
    ~10%** add-back. Zero add-back on a real purge is the classic "too timid"
    signal — you almost certainly left something in "just in case."
  - A **reorg / demotion / consolidation** (you're moving or merging things, not
    removing capability) legitimately runs **well above ~10%**, and may approach
    100%, because most of what you "deleted" reappears in a new shape. A high
    ratio here is *expected* and is **not** evidence you were timid.

  So state which kind of change each deletion is, and judge the ratio against
  that. A 90% ratio on a reorg is fine; a 0% ratio on a purge is a red flag.

**Worked micro-example.** Step-2 inventory has 12 entries. You mark 8 for
deletion. Of those 8, two were near-duplicate manual steps and a third was a
redundant config knob — you replace all three with one parameterized step that
loses no capability: that's a **Step-3 consolidation**, contributing **0** to
add-back (the 3 still count as deletions). Separately, after deleting a logging
module you discover you genuinely needed its error-rate counter, so you add that
capability back as one entry: that **is** add-back, **+1**. Ratio = **1 / 8 ≈
13%** — above the ~10% floor, so the deletion isn't timid. (Counting the
parameterized replacement as "add-back" would have inflated this to 4/8 = 50% and
falsely signalled timidity — exactly the ad-hoc inflation this definition
prevents.)

Then track the accounting explicitly: declare the unit, give the denominator
(entries deleted), the numerator (entries added back per (b)), the resulting
ratio, and the change-kind from (c). If the ratio is far below ~10% on a purge,
push harder — you're being timid.

**Step 3 — Simplify/optimize.** Only survivors of Step 2. Concrete simplifications
and optimizations, each tied to a survivor.

**Step 4 — Accelerate.** Cycle-time wins for what remains: feedback loops, build
times, review/approval latency, iteration speed.

**Step 5 — Automate.** Only now. What is stable, simplified, and worth automating
— and explicitly, what is *not* yet ready to automate and why.

### Write the report

> **⚠️ Privacy: this skill repo is PUBLIC.** An Elon-algorithm report is, by
> design, a deep internal disclosure — it enumerates every requirement (and
> *names owners*), every file, table, config knob, and process step of the
> audited subsystem. That is exactly the content you must **not** publish.
> **Never write a real audit into this submodule and commit it.** Anything
> committed under this repo's `reports/` becomes public.

Write the full report **into the consuming (parent) project**, never into this
public submodule. Default to a path at the parent-project root such as:

```
<parent-project-root>/ai/audits/YYYY-MM-DD-<short-target-slug>.md
```

The report is a deliberate, local artifact: place it where the parent project
keeps internal docs and let that project's own `.gitignore` / private-repo
policy decide whether it is tracked. If the parent has no obvious audits
location, ask the operator where to put it rather than defaulting into this repo.

This skill's own `reports/` directory is a **gitignored local scratch space**
(see `reports/README.md`); it holds only the checked-in template, never real
audits. Use the date from the session context, not a guessed one. Structure the
file in the rigid step order with a final summary:

- **Verdict:** what to delete, what survives, what to simplify/accelerate/automate.
- **Deletion accounting:** the ~10% check stated in the declared unit — entries
  deleted (denominator), entries added back (numerator, per the add-back
  definition), the resulting ratio, and whether the change was a purge or a
  reorg/consolidation (so the ratio is judged against the right expectation).
- **Open questions / owners to chase:** the unnamed requirements and unjustified
  parts that need a human to answer "why".

## Red flags — stop if you catch yourself thinking any of these

| Thought | Reality |
|---|---|
| "This requirement is obviously needed." | Especially then. Name its owner and ask why. |
| "Let's keep it in case we need it." | That bias is exactly what Step 2 deletes. |
| "Let me just optimize this part real quick." | Did it survive Step 2? If unsure, you skipped a step. |
| "We should automate this manual step." | Not until it's questioned, deleted-tested, and simplified. |
| "A smart/senior person set this requirement." | Smart people are wrong sometimes too, and get questioned least. |
| "I deleted hardly anything — looks lean already." | On a purge, add-back under ~10% means you didn't delete enough. Count in inventory entries (see the add-back rule), not ad-hoc "constructs." |
| "The legal/platform/security *team* requires it." | A team is not a name. Find the person. |
| "Let me just count 'constructs' to get the add-back %." | Use the declared inventory-entry unit for both numerator and denominator. An ad-hoc per-audit unit makes the ~10% gate unfalsifiable. |
| "This parameterized rewrite replaces 7 steps — that's add-back." | A consolidation that loses no capability is a Step-3 *simplification*, not add-back. Add-back restores capability you actually deleted. |

## Corollaries Musk attaches to the algorithm

- **Technical managers must have hands-on experience.** Don't trust a
  requirement or design from someone who can't do the work themselves.
- **Comradeship is dangerous** to engineering rigor — it makes people reluctant
  to challenge each other's work. Challenge the work, not the person.
- **The team that owns a thing should be slightly *too eager* to delete it.** If
  deletions are never wrong, deletion isn't aggressive enough.
