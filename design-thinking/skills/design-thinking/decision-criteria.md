# Decision Criteria — Scoring, Evidence, Citations

Normative reference for Phases 4–5 (Simulate, Crit). Every decision reads this file. IDs defined here (`E1–E5`, `H1–H10`) are canonical for the whole skill; other docs reference them by number.

## 1. Evidence classes E1–E5

Every fact in a WHY, context brief, or simulation is classified. E1 is strongest, E5 weakest.

| Class | Definition | Qualifies / typical sources |
| --- | --- | --- |
| E1 | Observed behavior or analytics of **these** users | Session recordings, funnels, usability-test observations, support logs showing what users *did* |
| E2 | User statements | Interviews, support tickets, reviews, survey answers — what users *said* (weaker than E1: stated ≠ actual) |
| E3 | Published research / established heuristics | Peer-reviewed findings, NN/g research, `H1–H10` below, WCAG |
| E4 | Analogy to comparable products | "Product X solves this the same way, and its users/context match ours" — the match must be argued, not assumed |
| E5 | Team assumption | Anything believed without external evidence. Valid to record, weakest to cite |

**E4/E5-only rule:** a WHY resting entirely on E4/E5 must say so explicitly in the DDR ("assumption-led decision") and gets tighter revisit triggers — a near-term observable ("revisit at first week of real analytics") instead of a distant threshold.

## 2. Heuristics H1–H10 (Nielsen — E3-class evidence)

Canonical order and names. Cite as `H#`. Each gloss is the question to ask of an option.

| ID | Heuristic | Decision question |
| --- | --- | --- |
| H1 | Visibility of system status | Does the user always know where they are and what state things are in? |
| H2 | Match between system and the real world | Do labels, metaphors, and ordering follow the user's world, not the team's data model? |
| H3 | User control and freedom | Is there an obvious emergency exit — undo, back, cancel — from every state? |
| H4 | Consistency and standards | Does it behave like the rest of this product and like the platform users already know? |
| H5 | Error prevention | Does the design make the slip impossible or confirmable before it happens? |
| H6 | Recognition rather than recall | Are options, actions, and context visible instead of memorized across screens? |
| H7 | Flexibility and efficiency of use | Can experienced users accelerate (shortcuts, defaults, recents) without hurting novices? |
| H8 | Aesthetic and minimalist design | Does every element compete for attention only if it earns it? |
| H9 | Help users recognize, diagnose, and recover from errors | Do error states say what happened, in plain language, with a way forward? |
| H10 | Help and documentation | When help is needed, is it findable, contextual, and task-shaped? |

A bare `H#` citation supports only **generic** claims ("the current section must stay visible (H1)"). Product-specific claims ("*our* users need tabs") need `S#` or `E1/E2` alongside — see §5.

## 3. Accessibility floor — gate, not a tradeoff

Non-scored. An option failing the floor is **vetoed regardless of score**. If an option can be amended to pass, amend its definition *before* scoring; otherwise it is out.

- **Keyboard reachability** — every action reachable and operable without a pointer.
- **Focus order** — tab order follows visual/logical reading order; no focus traps; visible focus indicator.
- **Contrast** — text and meaningful UI meet the contrast bar in `context.md` (default WCAG 2.1 AA).
- **Touch-target size** — interactive targets ≥ ~44×44px equivalent on touch platforms; no adjacent-target overlap.
- **Screen-reader landmark sanity** — structure exposes sane landmarks/headings; nav, main, and dialogs announced as what they are.

## 4. Scoring rubric

Score each surviving option on four dimensions. **Qualitative only** — never numbers, never weighted sums. "7/10" implies a measurement that never happened; an anchor sentence states what was actually observed.

| Dimension | Driving question | Anchored to |
| --- | --- | --- |
| Desirability | Do simulations show users reaching goals with low friction? | `S#` outcomes ([templates/simulation.md](templates/simulation.md)) |
| Feasibility | Buildable within the constraints in `context.md` (tech, team, timeline)? | Constraints section of `context.md` |
| Viability | Does it serve the product's stage and goals (prototype vs mature, growth vs retention)? | Product section of `context.md` |
| Consistency | Conforms to `P#` principles and prior DDRs? | `principles.md`, DDR ledger |

Scale, per dimension — each score is written as an observable statement, not a grade:

| Score | Anchor |
| --- | --- |
| **strong** | Cited evidence directly supports it: primary personas reached goals with no friction flags; fits constraints/principles without stretch |
| **adequate** | Goal reached with noted friction (⚠ in simulations) or minor, mitigated heuristic violations; no hard failures |
| **weak** | Repeated friction, a failure on a secondary persona/journey, or support resting mostly on E4/E5 |
| **veto** | Hard simulation failure (✗) for a **primary** persona, accessibility-floor failure, or unresolved conflict with a `P#`/prior DDR |

**Persona rules:** a hard simulation failure for a primary persona is a veto — never averaged away by successes elsewhere. Scores are per persona × journey; they never average across personas.

## 5. Citation format

Every claim in a WHY carries ≥1 citation, parenthesized at the end, comma-separated when multiple:

```
1. Users lose the current-section signal under the hamburger (S2, H6)
2. Primary actions stay visible without scroll (P1)
3. >70% of sessions are mobile (E1)
```

- `S#` — simulation outcome. `H#` — heuristic. `P#` — project principle. `E#` — evidence class, pointing at the evidence inventory in `context.md`.
- **Strength order: `S#` beats `E#` beats bare `H#`.** A simulation of these personas outranks general evidence, which outranks a generic heuristic. Prefer the strongest available; combine (`S2, H6`) to show the specific observation *and* the principle it instantiates.
- A bare `H#` supports only generic claims (§2). A `P#` carries the weight of its establishing DDR's evidence — if that DDR was superseded, the citation is stale.
- A claim with no citation does not enter the DDR. Rewrite it, find its evidence, or record it as an E5 assumption with a revisit trigger.

## 6. Weak-WHY blacklist

These justifications auto-fail the Crit gate unless upgraded with a citation:

- "it's standard" / "best practice"
- "feels cleaner" / "looks more modern"
- "modern apps do this" / "competitor X does it" (alone — as `E4` analogy it may support, never carry, a claim)
- "users expect it" (without evidence about *these* users)
- "I/we prefer it"

| Blacklisted phrase | Upgrade path |
| --- | --- |
| "it's standard" / "best practice" | Name the standard: cite the specific `H#` or published source (E3) it comes from. No nameable source → it is E5; label it so |
| "feels cleaner" / "looks more modern" | Translate to a testable claim — fewer elements competing for the primary action (H8), lower orientation cost shown in a walkthrough (`S#`). Untranslatable → drop the claim |
| "modern apps do this" / "competitor X does it" | Downgrade explicitly to E4: name the product, argue why its users and context transfer. May *support* a claim carried by `S#`/`E1`/`E2`, never carry one alone |
| "users expect it" | Cite E1/E2 evidence about **these** users; or downgrade to E4 analogy and say so |
| "I/we prefer it" | No upgrade as taste. Find the evidence for the underlying reason, or record it as an E5 assumption with a revisit trigger |

## 7. Crit checklist (Phase 5)

Run all four on the leading option. Any failure loops the pipeline (see [SKILL.md](SKILL.md) Phase 5); passing all four clears the gate.

- [ ] **Evidence check** — walk every draft-WHY claim.
  *Pass:* each claim carries ≥1 valid citation; no blacklist entry survives without its upgrade path applied.
- [ ] **Steelman each rejected option** — write the strongest honest case for every loser.
  *Pass:* each steelman is answered by a cited reason the leader still wins. Any steelman that beats the leader → fail; converge again.
- [ ] **Consistency scan** — check the leading option against `principles.md` and all DDR titles/Status lines.
  *Pass:* no conflict, or the conflict is surfaced to the user with both paths (conform vs supersede-with-reasons). Silent divergence is a fail.
- [ ] **Assumption surfacing** — list what must be true for the decision to hold.
  *Pass:* every load-bearing assumption is written with an observable revisit trigger ("sections > 5", "mobile traffic > 40%"); E4/E5-only WHYs carry near-term triggers per §1.
