---
name: design-thinking
description: Design-thinking pipeline for UX/UI decisions. Use when the user asks "should I use X or Y" (nav bar, tabs, modal, sidebar, wizard…), asks why a UI pattern fits their product, wants an existing interface decision audited, or wants consistent, evidence-backed design reasoning across a project. Runs Context → Frame → Diverge → Simulate → Crit → Decide and produces Decision Records where the WHY is the core artifact, kept consistent via a per-project decision ledger.
---

# Design Thinking — UX/UI Decision Pipeline

Turn interface questions ("nav bar or not?") into Design Decision Records (DDRs) whose core artifact is the WHY: evidence-linked reasoning, rejected alternatives, assumptions, and revisit triggers — consistent across the entire project.

## Core Principles

1. **The WHY is the deliverable.** The chosen option matters less than reasoning that survives contact with the next decision. Every claim in a WHY cites a source: a heuristic (`H#` from [decision-criteria.md](decision-criteria.md)), a simulation outcome (`S#`), a project principle (`P#` from the ledger), or an evidence class (`E#`). Taste is not a citation.
2. **First-diamond discipline.** Never jump from question to answer. Context and framing come before any option is named. The question the user asks is rarely the problem: "nav bar or not?" is really "how do users reach N sections with minimal orientation cost?".
3. **Diverge before converging.** Minimum 3 genuinely different options, always including the status quo ("do nothing"). No evaluation while listing — judgment deferred, volume first.
4. **Simulate before deciding.** Walk named personas through concrete journeys for every surviving option. When structure is contested, show, don't tell: grayscale wireframe previews so the user reacts to structure, not styling.
5. **Crit is a gate, not a step.** A decision that cannot survive structured critique does not get recorded. A weak WHY loops the pipeline back — that iteration is the feature, not a failure.
6. **Consistency beats novelty.** Every run reads the ledger first. A conflict with a prior decision is surfaced explicitly: conform, or supersede the old DDR with reasons. Never silently diverge.
7. **Progressive disclosure.** Read reference docs only at the phase that needs them (table at the bottom). Read the ledger every run; read `frameworks.md` roughly once per project.
8. **Design doing.** A decision is not done until it names what to implement. Every DDR ends with implementation notes.

## The Weak-WHY Blacklist

These justifications auto-fail the Crit gate unless upgraded with a citation:

- "it's standard" / "best practice"
- "feels cleaner" / "looks more modern"
- "modern apps do this" / "competitor X does it" (alone — as `E4` analogy it may support, never carry, a claim)
- "users expect it" (without evidence about *these* users)
- "I/we prefer it"

## The Ledger — `.design-thinking/`

Per-project persistent state, created in the user's project root:

```
.design-thinking/
├── context.md          # product, users, evidence, constraints — from templates/context-brief.md
├── principles.md       # numbered project principles P1..Pn — from templates/principles.md
├── decisions/
│   ├── 001-<slug>.md   # DDRs — from templates/decision-record.md
│   └── 002-<slug>.md
└── previews/           # transient wireframe HTML; delete after the decision is recorded
```

**Every pipeline run begins by reading `context.md`, `principles.md`, and skimming all DDR titles + Status lines.** If the ledger does not exist, bootstrap it (Mode D) before anything else.

---

## Phase 0: Detect Mode

- **Mode A: New decision** — "Should I use X?", "X or Y?", "How should users do Z?" → Phase 1.
- **Mode B: Audit an existing decision** — "Why do we have this nav bar?", "Is this modal right?" → reconstruct the implicit decision: read the relevant UI code/screens, infer the current option, then run Phases 1–5 on it as the incumbent. Record a DDR either ratifying it (Status: accepted) or recommending change (new DDR supersedes the reconstructed one).
- **Mode C: Consistency review** — "Review our design decisions." Read every DDR + principles, build a conflict/drift table (decisions that violate principles, pairs that contradict, stale revisit triggers that have fired), report with recommended supersessions. No new decision is made.
- **Mode D: Bootstrap** — no `.design-thinking/` exists, or user says "set up design thinking". Run the Phase 1 interview, write `context.md` and an initial (possibly empty) `principles.md`, create `decisions/`. Then continue with the user's actual question if they had one.

---

## Phase 1: Context (Empathize / Discover)

Goal: enough grounded understanding to frame the problem. Never discuss options in this phase.

1. Read the ledger. If `context.md` already answers a question below, **do not re-ask it**.
2. If the project's code/screens are available, observe before asking: what sections exist, what flows matter, current navigation and disclosure patterns. Observed behavior outranks stated preference.
3. Ask the remaining questions **batched in one message** (use the environment's structured-question UI when available):
   - **Product** — what is it, platform(s) (mobile web / native / desktop / responsive), lifecycle stage.
   - **Users** — who are the 1–3 primary user types, and what job are they hiring the product for? Behavioral descriptions, not demographics.
   - **Evidence** — what do you actually *know*? (analytics, interviews, support tickets, usability tests, nothing). Classify per `E1–E5` in [decision-criteria.md](decision-criteria.md). "Nothing" is an acceptable, recordable answer.
   - **Constraints** — tech stack, brand rules, accessibility bar, timeline, team size.
4. Write or update `context.md` from [templates/context-brief.md](templates/context-brief.md). Methods for deeper research (empathy maps, journey mapping, interview technique) are in [methods.md](methods.md) — reach for them when evidence is thin and the decision is high-stakes.

## Phase 2: Frame (Define)

Goal: replace the asked question with the real problem.

1. Write a problem statement: **[user type] needs to [job] but [obstacle], which matters because [consequence]**.
2. Reframe as one or more **How-Might-We** questions. HMW rules and framing traps are in [methods.md](methods.md).
3. Check the framing against `principles.md` — does an existing principle already decide this? If yes, short-circuit: cite it, confirm with the user, record a lightweight DDR.
4. **Confirm the framing with the user before diverging** (one question: "Is this the real problem?" with the problem statement + HMW). This is the cheapest gate in the pipeline; a wrong frame invalidates everything downstream.

## Phase 3: Diverge (Ideate)

Goal: a genuinely different option set, judgment deferred.

1. Read [ui-patterns.md](ui-patterns.md) for the relevant decision family (navigation, disclosure, forms, density, onboarding…).
2. List **3–5 options**: the obvious candidates, at least one non-obvious candidate, and always the status quo / "do nothing".
3. One line each: name + how it answers the HMW. **No pros/cons yet** — evaluation contaminates divergence.
4. Prune only exact duplicates and options that violate a hard constraint from `context.md` (note the pruning reason — it becomes a "Rejected because" line).

## Phase 4: Simulate (Prototype / Test)

Goal: cheap, honest contact between each option and the users' reality.

1. Pick 2–3 personas from `context.md` and 1–2 critical journeys (include one unhappy path: first visit, error recovery, or interruption).
2. For each option × persona × journey, run a written walkthrough using [templates/simulation.md](templates/simulation.md): first-person narration, step by step, recording friction, hesitation, and failure points. Number outcomes `S1..Sn` — the WHY will cite them.
3. Score each option against the rubric in [decision-criteria.md](decision-criteria.md): desirability / feasibility / viability, heuristics touched, accessibility, consistency with the ledger.
4. **Optional wireframes** (recommended whenever options differ structurally, e.g. tab bar vs sidebar): generate one self-contained HTML file per option in `.design-thinking/previews/`. Start from [wireframe-example.html](wireframe-example.html) — an openable two-option comparison with [wireframe-base.css](wireframe-base.css) already inlined — and swap in your options. Grayscale only, placeholder bars for text, annotation labels encouraged (put the WHY in them, citing `S#`/`H#`). No brand colors, no real typography, no visual polish — the user must react to structure, not styling. Open the previews for the user side by side.

## Phase 5: Crit Gate

Goal: attack the leading answer before recording it. This phase exists because design thinking's most credible criticism is that it lacks crit.

Run all four checks on the leading option:

1. **Evidence check** — every draft-WHY claim carries a citation (`H#`/`S#`/`P#`/`E#`). Any blacklisted justification without an upgrade fails.
2. **Steelman each rejected option** — write the strongest honest case for it. If a steelman beats the leader, the leader is wrong; converge again.
3. **Consistency check** — scan DDR titles and principles for conflict. Conflict → present both paths to the user: conform, or supersede with reasons.
4. **Assumption surfacing** — list what must be true for this decision to hold, and what observable event should trigger a revisit ("revisit if sections > 5", "revisit if mobile traffic > 40%").

**Gate result:** weak WHY or unanswered steelman → loop to Phase 2 (framing was wrong) or Phase 3 (option set was thin). Announce the loop and what changed; iteration is expected, silent patching is not. Passing → Phase 6.

## Phase 6: Decide & Record

1. Write the DDR from [templates/decision-record.md](templates/decision-record.md) to `.design-thinking/decisions/NNN-<slug>.md` (next sequential number, kebab-case slug).
2. If a durable rule emerged ("primary actions always visible without scroll"), add it to `principles.md` as the next `P#`, citing the DDR that established it.
3. If this decision supersedes an earlier DDR, set the old one's `Status: superseded-by DDR-NNN` — never delete it; the old WHY documents what changed.
4. End with **implementation notes**: concrete components/screens to build or change, and what a cheap real-world test would look like (the DDR's simulations are rehearsals, not proof).
5. Delete `.design-thinking/previews/` if it exists.
6. Summarize to the user: the decision, the three strongest WHY lines, the revisit triggers, and where the DDR lives.

---

## Supporting Files

| File | Purpose | When to read |
| --- | --- | --- |
| [frameworks.md](frameworks.md) | The canonical models (d.school, Double Diamond, IBM Loop, NN/g), the shared deep structure, and the criticisms this pipeline answers | Once per project, or when the user asks "why this process" |
| [methods.md](methods.md) | Empathy maps, personas, journey maps, HMW rules, brainstorm rules, interview technique | Phases 1–3, when evidence is thin or framing is hard |
| [decision-criteria.md](decision-criteria.md) | Scoring rubric: desirability/feasibility/viability, heuristics `H1–H10`, accessibility, evidence classes `E1–E5`, citation format | Phases 4–5, every decision |
| [ui-patterns.md](ui-patterns.md) | Pattern catalog with wins-when / fails-when tradeoffs per decision family | Phase 3 (divergence fuel), Phase 4 (grounding) |
| [templates/context-brief.md](templates/context-brief.md) | Structure for `.design-thinking/context.md` | Phase 1, Mode D |
| [templates/principles.md](templates/principles.md) | Structure for `.design-thinking/principles.md` | Mode D, Phase 6 |
| [templates/simulation.md](templates/simulation.md) | Persona × journey walkthrough sheet | Phase 4 |
| [templates/decision-record.md](templates/decision-record.md) | The WHY-first DDR template | Phase 6 |
| [wireframe-base.css](wireframe-base.css) | Grayscale low-fi wireframe kit — inline in full into every preview | Phase 4 previews |
| [wireframe-example.html](wireframe-example.html) | Openable two-option wireframe with the CSS inlined — copy as the Phase 4 starting point | Phase 4 previews |
