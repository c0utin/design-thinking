# DDR template

Copy into `.design-thinking/decisions/NNN-<slug>.md`. The WHY section is the load-bearing artifact — everything above it exists to feed it, everything below it protects it from rotting.

```markdown
# DDR-NNN: <the winning option, stated concretely — "Top tab bar, no hamburger">

Status: accepted            <!-- accepted | superseded-by DDR-NNN -->
Date: YYYY-MM-DD
Mode: new | audit           <!-- audit = reconstructed from an existing UI -->
Question: <the user's original question, verbatim>
Framing: <problem statement> / HMW <how-might-we question confirmed in Phase 2>

## Context
<3-6 bullets of the facts that mattered, each anchored: context.md section, or evidence class E1-E5.>
- Mobile-first; >70% of sessions on phones (E1, context.md#users)
- Four primary sections, no plans beyond five (E5 — team assumption)

## Options considered
| # | Option | One line: how it answers the HMW |
|---|--------|----------------------------------|
| 1 | <winner> | … |
| 2 | <rejected> | … |
| 3 | Status quo | … |

## Simulation results
<Numbered outcomes S1..Sn. Per option x persona x journey: where it flowed, where it failed. Keep failures honest — they are the citations for "Rejected because".>
- S1: <persona> / <journey> / <option>: <outcome>

## Decision
<One paragraph. What we are doing, stated so an implementer could act on it without reading the rest.>

## WHY
<The artifact. Numbered claims; every claim cites H# (heuristic), S# (simulation), P# (principle), or E# (evidence). A claim with no citation does not belong here.>
1. <claim> (S2, H6)
2. <claim> (P1)
3. <claim> (E1)

## Rejected because
<One honest line per losing option — the steelman's best point and why it still lost.>
- Option 2: <strongest case for it>; lost because <citation>.

## Assumptions & revisit triggers
- Assumes: <what must stay true>
- Revisit if: <observable event — "sections > 5", "tablet traffic > 25%">

## Consistency
- Conforms to: P#, P#
- Relates to: DDR-NNN <how>
- Conflicts: none | supersedes DDR-NNN because <reason>

## Implementation notes
- <components/screens to build or change>
- Cheap real test: <what to observe post-ship — the simulations were rehearsals, not proof>
```
