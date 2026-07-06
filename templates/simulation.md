# Simulation sheet template

One sheet per option × persona × journey (Phase 4). Keep it first-person and concrete — the value is in the friction you are forced to notice, not the verdict. Number every outcome `S#` continuing across sheets; the DDR's WHY cites them.

```markdown
## S<N>: <option> / <persona U#> / <journey>

Entry point: <where the persona starts and what they want>
Mindset: <hurried | exploring | recovering from an error | first visit>

### Walkthrough
<First-person, step by step. Narrate what the persona sees, assumes, and does.
Flag every friction point inline with ⚠ and every hard failure with ✗.>
1. I land on <screen>. I'm looking for <goal>. I see <…>.
2. ⚠ I hesitate: <why>.
3. ✗ I fail: <what breaks and what I do instead — give up, back out, misuse another feature>.

### Outcome
- Result: reached goal | reached goal with friction | failed
- Cost: <taps/clicks, seconds of orientation, backtracks>
- Heuristics touched: <H# violated or served>

### Verdict line (cite as S<N>)
<One sentence a WHY can cite: "U1 found all four sections within one tap but lost the current-section signal (H1)."">
```

Rules:
- Include at least one unhappy path per decision (first visit, interruption, error recovery). Happy-path-only simulation is how weak options survive.
- Narrate assumptions the persona makes that the UI never confirms — those are the H1 (visibility of status) failures that stated-preference questions never surface.
- Do not average scores across personas. A hard failure for a primary persona is a veto, not a data point to dilute.
