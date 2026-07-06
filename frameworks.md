# Frameworks — Why the Pipeline Is Shaped This Way

Read once per project (or when the user asks "why this process"). This doc explains what the pipeline borrows, from whom, and which known failure modes of design thinking it is built to answer. Phase names used throughout: **Context → Frame → Diverge → Simulate → Crit → Decide** (see [SKILL.md](SKILL.md)).

## 1. One Deep Structure

Every major design-thinking model is the same machine with different labels:

> Alternate **divergent** thinking (explore broadly) and **convergent** thinking (narrow deliberately), first across a **problem space**, then across a **solution space** — iteratively, never as a strict sequence.

Evidence that this is the shared skeleton, not one model's quirk:

- The **Double Diamond** draws it literally: Discover/Define widen then narrow the *problem*; Develop/Deliver widen then narrow the *solution*.
- The **d.school** teaches its five stages as "modes," not sequential steps — teams run them in parallel, out of order, iteratively.
- **IBM's Loop** makes iteration the whole geometry: continuous Observe → Reflect → Make.
- **IDEO's 3-I** (Inspiration → Ideation → Implementation) runs the same diverge/converge rhythm inside each phase.

Where the models actually differ:

| Axis | The spread |
| --- | --- |
| Granularity | 3 phases (IDEO) / 4 (Double Diamond) / 5 (d.school) / 6 (NN/g, HPI Potsdam) |
| Scope | d.school omits implementation; NN/g restores it with an explicit Implement stage |
| Emphasis | IBM: enterprise scale; IDEO.org and Design Council: social/systemic outcomes |

None of these are differences in substance. A 2021 Cambridge/Design Society study found "design thinking does not have a consensually defined construct in the academic literature" — yet every authoritative source converges on the same core: human-centeredness/empathy, iterative experimentation, prototyping, problem (re)framing, multidisciplinary collaboration.

This pipeline is one more relabeling — specialized for UX/UI decision-making, with two deliberate additions the canonical models lack: an explicit **Crit gate** (Phase 5) and a **persistent decision ledger** (`.design-thinking/`).

## 2. Model Map

| Pipeline phase | d.school (5-stage) | Double Diamond (4D) | IBM Loop (EDT) | IDEO (3-I) | NN/g (6-phase) |
| --- | --- | --- | --- | --- | --- |
| **Context** | Empathize | Discover | Observe + Sponsor Users | Inspiration | Empathize (Understand) |
| **Frame** | Define | Define | Reflect + Hills (who/what/wow) | Inspiration → Ideation | Define (Understand) |
| **Diverge** | Ideate | Develop (divergent half) | Make — restless reinvention | Ideation | Ideate (Explore) |
| **Simulate** | Prototype + Test | Develop (convergent half) | Make + Sponsor Users | Ideation | Prototype + Test (Explore/Materialize) |
| **Crit** | — (the gap Jen names; see §4) | first-diamond discipline, second-diamond convergence | Playbacks (stakeholder alignment) | — | Test (partial) |
| **Decide** | — (d.school omits implementation) | Deliver | Playbacks → commit | Implementation | **Implement** (Materialize) |

Notes on the mapping:

- **NN/g's explicit Implement stage is our implementation-notes rule.** NN/g adds Implement precisely because it is the most-forgotten essential step, quoting Don Norman: "we need more design doing." Every DDR therefore ends with implementation notes — a decision is not done until it names what to build, and what a cheap real-world test would look like.
- IBM's three scaling practices map cleanly onto pipeline mechanics:
  - **Sponsor Users** (real users embedded) → evidence classes preferring `E1`/`E2` over assumption.
  - **Hills** (user-outcome statements: who/what/wow) → the Phase 2 problem statement ([user] needs to [job] but [obstacle], which matters because [consequence]).
  - **Playbacks** (alignment sessions with stakeholders) → the Crit gate plus the user-confirmation gates in Phases 2 and 5.
- The Double Diamond's linear appearance can mask needed iteration — hence the pipeline's explicit loop rule: a failed Crit returns to Phase 2 or Phase 3, announced, never silently patched.
- HPI Potsdam's six-phase variant (Understand, Observe, Point of View, Ideate, Prototype, Test) splits empathy in two; our Context phase does both (observe the code/screens first, then interview).

## 3. Key Concepts the Pipeline Depends On

**Frame creation (Kees Dorst).** A frame is "a coherent set of statements about the problem that are useful to think with." Framing — generating new ways to conceptualize a problem — is the core designerly move, and Dorst reframed all of design thinking around it. This is Phase 2: "nav bar or not?" becomes "how do users reach N sections with minimal orientation cost?". The frame is confirmed with the user before any option is named, because a wrong frame invalidates everything downstream.

**Wicked problems (Rittel & Webber 1973).** Complex, ill-defined problems with no definitive solution. UI decisions are mildly wicked: no provably correct answer, only defensibly reasoned ones — which is why the WHY, not the choice, is the deliverable. Corollary from the knowledge base: when a problem is simple and well-defined, a conventional analytical process may serve better than this pipeline; say so instead of ritually running it.

**Desirability / feasibility / viability (IDEO / Tim Brown).** Design thinking integrates "the needs of people, the possibilities of technology, and the requirements for business success." This triad is the top level of the scoring rubric in [decision-criteria.md](decision-criteria.md).

**Stages as modes, not steps (d.school).** The pipeline's phases are checkpoints for a *record*, not a forced march. Looping back is expected; the phases exist so the DDR can prove each mode actually happened.

**Balance of observing and making (IBM).** "Observing and reflecting without making is analysis paralysis; making and reflecting without observing is blind faith." Simulate splits the difference cheaply: written walkthroughs and grayscale wireframes (making), grounded in `context.md` evidence (observing) — before any code exists.

**Observed behavior beats stated preference.** The Bank of America "Keep the Change" team discovered a savings behavior (rounding up when handling money) that customers could not articulate in any interview. Hence the Phase 1 rule: when code/screens are available, observe before asking; `E1` outranks `E2`.

**Judgment deferred, volume first (brainstorming rules).** Defer judgment, go for volume, build on others' ideas. Bank of America generated ~80 product ideas before converging on "Keep the Change." Hence Phase 3 prohibits pros/cons while listing options — evaluation contaminates divergence.

**First-diamond discipline.** The most common failure mode in practice is skipping Discover/Define and jumping to solutions; the first diamond exists precisely to avoid solving the wrong problem. Hence Phases 1–2 are mandatory and options are prohibited from appearing in them.

## 4. Criticisms as Guardrails

Each credible criticism of design thinking maps to a pipeline mechanism built to answer it. These are not rebuttals — the critics are mostly right about design thinking as commonly practiced; the pipeline is designed so they stop being right about *this* practice.

| Criticism | Substance | Pipeline mechanism that answers it |
| --- | --- | --- |
| **Natasha Jen** (Pentagram, "Design Thinking Is Bullshit," 99U 2017) | A cult-like, oversimplified formula ("five colored hexagons") lacking "crit" — the rigorous critique central to real design practice; celebrated solutions often obvious. | **Phase 5 Crit gate**: four mandatory checks (evidence check, steelman every rejected option, consistency check, assumption surfacing). A decision that cannot survive critique is not recorded; a weak WHY loops the pipeline back. |
| **Natasha Iskander** (NYU, HBR 2018) | Design thinking "is, at its core, a strategy to preserve and defend the status-quo" because it "privileges the designer above the people she serves," limiting participation and truly innovative ideas. | **Simulation with real personas** from `context.md` — walkthroughs are narrated first-person as *the user*, not the designer; "I/we prefer it" is blacklisted; the status quo is always an explicit, steelmanned option rather than an unexamined default. |
| **Lucy Kimbell** (2011) | The discourse "remains undertheorized," "based more on anecdotes and claims than theoretically or empirically robust arguments"; over-privileges the designer as agent. | **Evidence classes `E1`–`E5` with E5 honesty**: every claim is classed by strength; a team assumption must be *labeled* `E5`, never dressed up as knowledge. Analogy to other products (`E4`) may support a claim but never carry it. |
| **Empirical gap** (Liedtka 2014: "lack of a systematic assessment of design thinking results"; Razzouk & Shute 2012: "lack of accurate, performance-based measures"; Spee & Basaiawmoit 2016: "absence of statistically robust empirical studies") | No statistically robust body of evidence that design thinking reliably produces better outcomes. | **Ledger + revisit triggers + cheap-real-test rule**: every DDR names the observable event that reopens it ("revisit if sections > 5") and what a cheap real-world test would look like. Simulations are rehearsals, not proof — decisions stay falsifiable instead of settled by process theater. |
| **Superficial application / empathy limits** (cross-source) | Designers standing in for users make empathy performative; the process becomes ritual; Badke-Schaub et al. 2010 warn of dilution into meaninglessness. | **Evidence ordering + Context observation rule**: observed behavior (`E1`) outranks stated preference (`E2`) outranks designer inference; "nothing" is a recordable evidence answer, not a gap to paper over. When user access is impossible, the knowledge base itself recommends a conventional analytical process instead. |

## 5. Evidence Honesty

The case *for* design thinking is weaker than its marketing. Keep these caveats attached to any appeal to the method's authority:

- **McKinsey, "The Business Value of Design" (2018).** 300 public companies tracked over five years (>2M pieces of financial data, >100k design actions). Top-quartile McKinsey Design Index scorers showed **32 percentage points higher revenue growth** and **56pp higher TRS growth** vs industry peers. This is **correlation, not proven causation** — well-run companies may both design well and grow well. Its most actionable finding is narrower and operational: "almost 60% of companies in our survey said they used prototypes only for internal-production testing, late in the development process"; the most successful firms shared early prototypes with outside users.
- **Guaman-Quintanilla et al. 2023.** Field experiment, **910 university students**, three time points, self/peer/facilitator ratings; repeated-measures ANOVA showed significant gains in problem-solving and creativity (Cohen's d ~0.6–1.3 by rater). The strongest study available — and it **lacked a control group**.
- **The ~70–90% "failure rates"** often cited to sell design thinking apply to innovation and digital transformation broadly, and come from consultancy **grey literature**, not design-thinking-specific peer review.
- **Case-study numbers vary by source.** The canonical wins (Bank of America ~2.5M sign-ups, GE Adventure Series sedation drop from ~80% to under 10%, Airbnb's photo-driven revenue doubling) are directionally well-attested, but exact figures differ across secondary tellings. Cite them as `E4` analogy, never as proof about *your* users.

The lesson shapes the whole skill: treat the pipeline as a **discipline for reasoning, not a guaranteed formula**. That is why every WHY claim carries a citation (`H#`/`S#`/`P#`/`E#`) instead of an appeal to the method's reputation — the process earns trust per-decision, not by faith.

## 6. Lineage in 10 Lines

1. **1962** — Design Methods Movement (London Conference on Systematic and Intuitive Methods; Archer, Jones, Rittel): design becomes an object of systematic study.
2. **1969** — Herbert Simon, *The Sciences of the Artificial*: design as a "way of thinking" concerned with "how things ought to be"; his seven-stage model is the ancestor process.
3. **1973** — Rittel & Webber name **wicked problems**: complex, ill-defined, no definitive solution.
4. **1982** — Nigel Cross, "Designerly Ways of Knowing"; the Stanford lineage (McKim's visual thinking, Faste's "needfinding") incubates the practice through the '70s–'80s.
5. **1991** — **IDEO** founded (David Kelley Design + Mike Nuttall's Matrix Product Design + Bill Moggridge's ID Two); **1999** ABC Nightline's "The Deep Dive" shopping-cart segment takes it public.
6. **1992** — Richard Buchanan, "Wicked Problems in Design Thinking": design as an integrative liberal art, applicable far beyond artifacts.
7. **2004** — UK Design Council publishes the **Double Diamond** (popularized 2005; adapted from Banathy's 1996 divergence-convergence model).
8. **2005** — Stanford **d.school** founded (Kelley, Roth, Winograd; $35M gift from Hasso Plattner): the 5-stage model spreads to non-designers.
9. **2008** — Tim Brown's HBR article "Design Thinking" (+ *Change by Design* 2009, Roger Martin's *The Design of Business* 2009): business mainstreaming.
10. **2010s** — **IBM Enterprise Design Thinking** (the Loop, Hills, Playbacks, Sponsor Users) scales it to the enterprise; the 2017–18 backlash (Jen, Iskander) supplies the guardrails in §4.
