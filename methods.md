# Methods — the Phases 1–3 Toolbox

Read during **Phase 1 (Context)**, **Phase 2 (Frame)**, and **Phase 3 (Diverge)** when evidence is thin or framing is hard. Every method here exists to raise the evidence class (`E5` → `E2`/`E1`) behind a WHY claim or to sharpen the frame before divergence. Heuristics `H1–H10` and evidence classes `E1–E5` are defined normatively in [decision-criteria.md](decision-criteria.md).

## Triage: which method, when

| Situation | Reach for |
| --- | --- |
| Code/screens/analytics exist but nobody has looked | Observation before interrogation |
| Evidence thin + decision high-stakes | User interviews |
| Interview/observation notes exist but no synthesis | Affinity/theming, then Empathy map |
| "Users" is one undifferentiated blob | Personas |
| Nobody can name the critical journeys | Journey maps |
| The asked question smells like a solution | Problem statement + POV, then HMW |
| Option set converging on one obvious answer | Divergence rules |
| No user access at all | Thin-evidence protocol (bottom of this file) |

---

## Phase 1: Context methods

### Observation before interrogation

Rule: code, screens, and analytics first; questions second. Observed behavior (`E1`) outranks stated preference (`E2`) — Bank of America's team watched people handling money and found a rounding-up behavior customers could not articulate in any interview; it became Keep the Change. Airbnb's founders flew to New York to see hosts' listings in person instead of coding from behind a screen — replacing the photos doubled weekly revenue.

- **When.** Phase 1, step 2 — always, before asking the user anything, whenever the project's code, screens, or analytics are reachable.
- **How.**
  1. Enumerate what actually exists: routes/screens, top-level sections, entry points. Record counts, not impressions.
  2. Trace the current flows for the decision at hand: how does a user reach X today? Count taps, screens, dead ends.
  3. Pull whatever behavioral data exists (analytics, logs, support-ticket themes). Note what users *do*, especially where it contradicts what anyone *says* they do.
  4. Write down surprises verbatim — a behavior nobody designed for is the strongest framing input you will get.
- **Output.** Facts into `context.md#structure-snapshot` (sections, flows) and `context.md#evidence-inventory` as `E1`; contradictions between observed and stated behavior become framing input for Phase 2.

### User interviews

- **When.** Phase 1, when evidence is thin (`E5`-only inventory) **and** the decision is high-stakes (hard to reverse, touches a primary journey). Skip for cheap reversible decisions — the interview costs more than being wrong.
- **How.**
  1. Sample extremes and mainstreams: 1–2 typical users plus 1–2 outliers (heaviest user, someone who churned). Extremes expose needs mainstreams mute.
  2. Interview in context — where they actually use the product — not in the abstract.
  3. Ask open questions about the last time they did the job ("walk me through the last time you…"), never about preferences or futures ("would you use…?" answers are worthless).
  4. Never lead: no option names, no "wouldn't it be easier if". If they propose a solution, ask what problem it solves for them.
  5. Capture quotes verbatim; a paraphrase is already an interpretation.
- **Output.** Verbatim statements into `context.md#evidence-inventory` as `E2`; raw notes feed affinity/theming and the empathy map.

### Empathy map

Dave Gray's four-quadrant canvas: **Says / Thinks / Does / Feels**, one per user type.

- **When.** Phase 1, after interviews or observation, when raw notes exist but the user description in `context.md` is still vague or contested.
- **How.**
  1. Draw four quadrants for one user type; place every note in one: Says (verbatim quotes, `E2`), Does (observed behavior, `E1`), Thinks (inferred beliefs), Feels (inferred emotional states).
  2. Mark Thinks/Feels entries as inferences — they are `E5` until a quote or behavior backs them.
  3. Look for Says/Does contradictions ("says wants power features, does uses defaults") — these are insights; flag them.
  4. Compress into 2–3 sentences of behavioral description per user type.
- **Output.** Behavioral user descriptions into `context.md#users`; contradictions carried into Phase 2 as framing input.

### Personas

Behavioral, not demographic: what they do and hire the product for, never age/location/job-title fiction. 1–3 maximum — more means none get simulated.

- **When.** Phase 1 (Mode D bootstrap, or when `context.md#users` is empty/stale). Prerequisite for Phase 4: simulations walk personas, so each must be concrete enough to answer "what does U1 do at this screen?"
- **How.**
  1. Cluster observed/stated behavior (from empathy maps or affinity themes) into 1–3 distinct behavior patterns. Demographics only if they change behavior.
  2. Per persona: name + behavioral handle ("U1: Weekly meal planner"), job to be done, frequency/context of use, skill floor.
  3. Test walkability: narrate the persona through one existing screen. If you cannot predict their next tap, the persona is too thin — add behavior, not backstory.
  4. Tag each attribute with its evidence class; a persona built on `E5` is provisional and says so.
- **Output.** `U1–U3` entries in `context.md#users`; the persona roster [templates/simulation.md](templates/simulation.md) draws from in Phase 4.

### Journey maps

- **When.** Phase 1, when nobody can name the product's critical journeys, or the decision touches a multi-step flow (onboarding, checkout, error recovery).
- **How.**
  1. Pick one persona and one goal; list the steps from trigger to done — as they happen today, not as designed.
  2. Per step record: what the user does, what they think/assume, and pain points (hesitation, backtracking, giving up).
  3. Mark the moments of maximum pain and maximum importance; where they coincide is a critical journey.
  4. Note which pain points are heuristic failures — orientation loss is `H1`, unrecoverable steps are `H5`/`H9` territory — for later citation.
- **Output.** Critical-journeys list into `context.md#structure-snapshot`; pain points feed Phase 2 framing and pick the unhappy paths Phase 4 must simulate.

---

## Phase 1→2 bridge: synthesis

### Affinity/theming

Clustering observations into insights — the step that turns a pile of notes into something a problem statement can stand on.

- **When.** End of Phase 1, whenever research produced more than ~10 discrete observations. Skipping it means framing from the loudest anecdote.
- **How.**
  1. Write each observation as one atomic note (one fact per note, with its `E#` class).
  2. Cluster by affinity — group notes that say the same thing about user behavior, not notes that share surface vocabulary.
  3. Name each cluster with an insight statement: a sentence about users that would be falsifiable ("U1 abandons flows that hide progress"), not a topic label ("navigation").
  4. Rank clusters by evidence weight (count and class of supporting notes); the top clusters are framing input.
- **Output.** Insight statements with `E#` weights — framing input for the problem statement; durable ones update `context.md#users`.

## Phase 2: Frame methods

### Problem statement + POV

- **When.** Phase 2, step 1 — every run. This is the sentence the HMW, the option set, and the DDR's `Framing:` line all trace back to.
- **How.**
  1. Fill the template: **[user type] needs to [job] but [obstacle], which matters because [consequence]**.
  2. User type must be a `context.md#users` persona; the job their job-to-be-done; the obstacle an observed/stated pain (`E1`/`E2` where possible); the consequence why anyone should care.
  3. Ban solutions from every slot — "needs a nav bar" is a solution wearing a needs-costume; the need is reaching sections.
  4. Check each slot's evidence class; an all-`E5` statement is allowed but must be flagged (see thin-evidence protocol).
- **Output.** The problem statement — recorded in the DDR's `Framing:` line and confirmed with the user before diverging.

### How-Might-We

Reframes the problem statement as an optimistic, solvable question. Good HMW rules: **not too broad** (doesn't invite reinventing the product), **not too narrow** (leaves >3 plausible answers), **no embedded solution** (names no pattern, widget, or feature).

- **When.** Phase 2, step 2 — every run, immediately after the problem statement.
- **How.**
  1. Draft: "HMW let [user] [achieve outcome] despite [obstacle]?" straight from the problem statement.
  2. Test breadth: can you list 5+ genuinely different answers? Too narrow. Does it span multiple decisions? Too broad — split it.
  3. Strip solutions: if a UI pattern appears in the HMW, replace it with the outcome that pattern would buy.
  4. Write 2–3 candidate HMWs at different altitudes; pick the one that fits this decision's blast radius.
- **Output.** 1–2 HMW questions — confirmed with the user (Phase 2, step 4), recorded in the DDR's `Framing:` line, and the target every Phase 3 option must answer.

**Worked reframes:**

| Asked | Reframed HMW | What changed |
| --- | --- | --- |
| "Should I use a nav bar?" | "HMW let users reach N sections with minimal orientation cost?" | Solution (nav bar) → outcome (reach + orientation, `H1`); opens tabs, sidebar, hub-and-spoke, status quo |
| "Should onboarding be a wizard?" | "HMW get a first-run user to their first success before patience runs out?" | Pattern → outcome + real constraint; opens empty-state design, defaults, progressive disclosure |
| "Do we need a dashboard?" | "HMW show a returning user what changed since their last visit?" | Artifact → job; opens notifications, diff views, sorted lists — most cheaper than a dashboard |

**Framing traps:**

- **Solution-in-disguise** — the HMW smuggles the answer in ("HMW add a hamburger menu?"). Every Phase 3 "option" becomes a variant of one idea. Strip the pattern, keep the outcome.
- **Scope creep** — the HMW outgrows the decision ("HMW rethink our information architecture?" for a two-section app). Split by altitude; run the pipeline per decision.
- **Premature convergence** — accepting the first plausible frame. Cheapest countermeasure: draft 2–3 HMWs and choose deliberately; the frame you pick determines the option set you'll see (Dorst: framing *is* the design act).

---

## Phase 3: Diverge methods

### Divergence rules

- **When.** Phase 3 — every run. Enforced hardest when one answer already feels obvious; obviousness is exactly what divergence exists to test.
- **How.**
  1. **Defer judgment.** No pros/cons, no feasibility talk, no scoring while listing. Evaluation contaminates divergence; it resumes in Phase 4.
  2. **Volume first.** List past the comfortable 2 — the BofA team generated ~80 ideas before Keep the Change; your 3–5 recorded options should be survivors of a longer raw list.
  3. **Build on ideas ("yes, and").** Mash options up: what does "tab bar" + "progressive disclosure" produce? Hybrids are often the non-obvious candidate.
  4. **Always include the status quo.** "Do nothing" is a real option with real (often winning) economics; it also forces every other option to state its improvement claim.
  5. Prune only exact duplicates and hard-constraint violations from `context.md#constraints-hard` — record each pruning reason; it becomes a DDR "Rejected because" line.
- **Output.** The Phase 3 option list (3–5 named options, one line each on how it answers the HMW) feeding the DDR's "Options considered" table.

---

## Thin-evidence protocol

For when the user has **no research** — no analytics, no interviews, no tickets. Common and workable; only dishonesty about it is fatal. The knowledge base's core warning applies: when user access is impossible, empathy becomes performative — designers standing in for users produce fiction with a research costume.

1. **Record `E5` honestly.** Write "none" in `context.md#evidence-inventory` for `E1`/`E2`. Every claim about users is `E5` (team assumption) and cites itself as such in the WHY. An honest `(E5)` survives crit; a fake `(E2)` poisons the ledger.
2. **Never fake empathy.** No invented quotes, no empathy maps for users nobody met, no personas with fictional research behind them. Personas may still exist but are labeled provisional/`E5` — hypotheses to test, not findings.
3. **Mine what needs no user access.** Published research and heuristics are `E3` and always available — lean on [decision-criteria.md](decision-criteria.md) `H1–H10`. Comparable products are `E4` — usable as support, never as the sole carrier of a claim (per the Weak-WHY blacklist).
4. **Prefer reversible options.** Under `E5`, weight option cost-to-undo heavily: a pattern behind a flag or a low-coupling component beats a structural rewrite, even if the rewrite scores marginally better — the score itself is built on assumptions.
5. **Tighten revisit triggers.** Confident evidence earns loose triggers; `E5` decisions get near-term, observable, cheap-to-check ones ("revisit after first 20 real users", "revisit if support asks about navigation twice"). The DDR's implementation notes must name a cheap real-world test — the first `E1` this project will ever have.
6. **Say it in the summary.** The user hears explicitly: "this decision rests on assumptions (E5); here is the cheapest way to replace them with evidence."
