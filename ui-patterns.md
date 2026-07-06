# UI Pattern Catalog

Tradeoffs by decision family. Read in **Phase 3** as divergence fuel (pull 3–5 genuinely different candidates, including one non-obvious) and in **Phase 4** as grounding (every "Fails when" is a friction prediction to test in a walkthrough).

Rules of use:

- Patterns are stated as **conditions, not recommendations**. The ledger's context plus the simulation pick the pattern — never this catalog alone, never fashion (see the [anti-fashion note](#anti-fashion-note)).
- `H#` = Nielsen's 10 heuristics in canonical order, defined normatively in [decision-criteria.md](decision-criteria.md). `E#` = evidence classes from the same file. Evidence notes here are labeled honestly: **E3** where published research backs the claim, **E4** where it is convention/analogy.
- Citing an evidence note in a WHY means citing its class: "hidden nav costs discoverability (E3)".
- Every "X vs Y" question is answered by matching conditions against `.design-thinking/context.md`, then simulating the survivors — not by reading a verdict off this page.

---

## 1. Navigation

"Nav bar or not?" reframes (Phase 2) to: *how do users reach N sections with minimal orientation cost?* The deciding inputs — section count, platform, session length, skill floor — are all recorded in `context.md`. Start with the [rule-of-thumb table](#rule-of-thumb--first-candidates-not-verdicts), then read the candidates.

### Top nav bar
All primary sections persistently visible in a horizontal bar.
**Wins when**
- 2–5 sections with short, distinct labels; desktop or responsive web where horizontal space is cheap.
- Orientation matters more than immersion: users should always see where they are and what else exists.
**Fails when**
- Sections exceed ~5: labels truncate, overflow menus quietly reintroduce hidden nav.
- Mobile portrait: competes with content for scarce vertical space and sits far from the thumb.
**Heuristics:** serves H6 (destinations always recognizable, never recalled), H1 (current section markable); risks H8 when padded with secondary links.
**Evidence note:** E3 — visible navigation consistently outperforms hidden navigation on discoverability and task success (NN/g hidden-nav studies). E4 — dominant desktop-web convention, so it also inherits H4 familiarity for free.

### Bottom tab bar (mobile)
3–5 top destinations fixed in thumb reach.
**Wins when**
- Mobile app or mobile-first web with ≤5 primary sections of comparable use frequency.
- Users switch sections often in short sessions; every destination is one tap from anywhere.
**Fails when**
- More than 5 sections — a "More" tab is a buried hamburger with worse ergonomics.
- Deep single-task flows (checkout, editors) where a stray tab tap mid-task loses state.
- Tablet/landscape: stretched targets, wasted width.
**Heuristics:** serves H6, H7 (thumb-reach efficiency), H4 (platform convention); risks H8 if stuffed with low-value destinations.
**Evidence note:** E4 — canonical iOS (HIG) and Android (Material) convention; deviating costs H4 by itself. E3 — the visible-over-hidden finding applies as with top nav.

### Hamburger / nav drawer
Navigation hidden behind an icon; slides in on demand.
**Wins when**
- Many secondary destinations that must exist but are rarely used (settings, legal, account).
- Content immersion is the product (reader, map, camera) and chrome must vanish.
**Fails when**
- It holds *primary* navigation: users cannot want what they cannot see; hidden nav shifts H6 recognition to recall.
- Novice or infrequent users who never build a memory of what is inside the drawer.
**Heuristics:** serves H8 (minimal chrome); risks H6 (recall over recognition) and H1 (no persistent "where am I").
**Evidence note:** E3 — NN/g measured hidden navigation against visible and partially visible nav: less content discovered, fewer feature visits, longer task times. The most research-settled tradeoff in this catalog — "hamburger for primary nav" is a claim that needs strong counter-evidence, not a default.

### Sidebar (desktop/expert)
Vertical rail or panel, often nested, often collapsible.
**Wins when**
- More than ~5 sections or a hierarchical IA — vertical stacking scales where a top bar truncates.
- Desktop tools with long sessions and returning users (dashboards, admin, IDE-like products).
**Fails when**
- Small screens: it steals a full column from content.
- Simple products: three links in a sidebar signal complexity that isn't there.
**Heuristics:** serves H6 and H7 (dense, scannable, supports nesting plus collapse for experts); risks H8 on shallow IAs.
**Evidence note:** E4 — the reigning convention for desktop SaaS and admin tools; E3 — inherits the visible-nav advantage over hidden alternatives.

### Hub-and-spoke
Central home fans out to isolated task areas; users return to the hub to switch.
**Wins when**
- Tasks are independent, self-contained, and infrequent (settings apps, kiosks, "do one thing and leave" banking).
- Small screens: no persistent chrome, so each spoke gets the full viewport.
**Fails when**
- Users move between sections mid-task — pogo-sticking through the hub taxes every switch.
- Deep spokes with no global orientation: "where am I" disappears without breadcrumbs.
**Heuristics:** serves H8 (zero persistent chrome); risks H7 (every cross-section move ≥2 taps) and H1.
**Evidence note:** E4 — classic mobile pattern (phone settings, early iOS). It works exactly when the task-independence assumption holds — always simulate one cross-section journey to test it.

### Command palette
Keyboard-summoned fuzzy search over commands and destinations (Ctrl/Cmd-K).
**Wins when**
- Expert, keyboard-resident users in long sessions; a command space too large for any flat menu.
- Layered *over* visible nav as an accelerator — the H7 ideal: fast for experts, invisible to novices.
**Fails when**
- It is the *only* navigation: recall-based and undiscoverable; novices have nothing to recognize.
- Touch-primary platforms without a hardware keyboard.
**Heuristics:** serves H7 (accelerator for experts); fuzzy matching softens exact-recall demands, but risks H6 and H10 for novices if unaccompanied by visible nav.
**Evidence note:** E4 — convention migrated from code editors (Sublime, VS Code) to general SaaS (Slack, Linear, GitHub); expert efficiency follows from H7 (E3 as heuristic). Adoption outside expert tools is unproven — treat "our users will use it" as E5 until observed.

### Sequential flow, no persistent nav
Linear steps with single exits; navigation chrome removed (checkout, signup, wizard — see [Multi-step wizard](#multi-step-wizard) for the form-level view).
**Wins when**
- One committed task with a clear end, where every departure is a defect rather than a choice.
- Steps must complete in order for correctness or legal reasons.
**Fails when**
- Users need mid-flow reference info (shipping costs, plan details): no-nav either traps them or forces abandon-and-lose-state.
- Applied to browsing contexts — users feel caged.
**Heuristics:** serves H5, H8, and H1 (a progress indicator is system status); risks H3 unless a state-preserving exit exists.
**Evidence note:** E3 — removing distracting navigation during checkout is standard, usability-test-backed e-commerce guidance (Baymard-style checkout research). Pair with an explicit save-and-exit; the H3 cost is otherwise real.

### Bottom sheet nav
Navigation surfaces in a sheet sliding from the bottom edge on demand.
**Wins when**
- Mobile one-handed use: destinations arrive in thumb reach instead of the unreachable top-left drawer icon.
- Occasional switching that hasn't earned a persistent tab bar.
**Fails when**
- It carries primary, frequent navigation — still hidden nav, same discoverability cost as the hamburger.
- It collides with system gestures (home swipe) or with sheets already used for content.
**Heuristics:** serves H7 (reachability); risks H6 (hidden) and H4 (gesture conflicts break platform expectations).
**Evidence note:** E4 — newer mobile convention (Material bottom sheets); E3 — inherits the hidden-nav findings. The reachability advantage is ergonomic reasoning: verify with a device-in-hand simulation, not on a desktop preview.

### Rule of thumb — first candidates, not verdicts
Keyed to inputs the ledger records (`context.md`: Structure snapshot → sections; Product → platform; Users → frequency/context, skill floor). Seeds the Phase 3 list; only simulation decides.

| Input | Value | Start with | Watch out for |
|---|---|---|---|
| Primary sections | ≤3 | Question persistent nav at all — hub-and-spoke or sequential may suffice; else top nav / tabs | Chrome for chrome's sake (H8) |
| | 4–5 | Bottom tab bar (mobile), top nav bar (desktop) | Tabs at ceiling: the next section forces a redesign — record a revisit trigger |
| | >5 | Fix the IA first (regroup to ≤5); then sidebar (desktop), tabs + drawer split by frequency (mobile) | "More" dumping grounds; hamburger as primary nav (E3) |
| Platform | Mobile touch | Bottom tab bar; bottom sheet for secondary | Top-edge targets; drawer as primary |
| | Desktop | Top nav (shallow IA) or sidebar (deep IA); command palette as accelerator | Desktop hamburger — fashion, not necessity |
| | Responsive | Decide per breakpoint from one IA | Auto-collapsing everything into a hamburger at the first breakpoint |
| Session length | Short, frequent | Persistent visible nav — users re-orient on every visit (H6) | Any recall-dependent nav |
| | Long, immersive | Collapsible sidebar or auto-hiding chrome, plus palette | Making collapsed the default for novices |
| Skill floor | Novice / mixed | Visible, labeled, conventional (H4, H6) | Gesture-only or icon-only nav |
| | Expert | Same visible baseline **plus** accelerators (H7: palette, shortcuts) | Replacing the baseline instead of layering on it |

---

## 2. Disclosure & overlays

One axis decides most of this family: **interruption cost (H3) vs context preservation (H6)**. A modal maximizes both — it holds context hostage to guarantee attention. Prefer the least-modal pattern that still gets the decision made.

### Modal dialog
Blocks the page until dismissed.
**Wins when**
- The system genuinely cannot proceed without an answer (conflict, credential, unsaved-work fork).
- The decision is short and self-contained: one question, two buttons.
**Fails when**
- The user may need the page underneath to answer (comparing, copying values) — the modal hides exactly the needed context.
- Used routinely: repeated modals train reflex-dismissal, which then defeats the one modal that mattered.
**Heuristics:** serves H1 (forces status awareness); risks H3 (traps the user), H6, and H5 via habituation.
**Evidence note:** E3 — habituation to interrupting dialogs is well documented: users dismiss without reading. Reserve modality for genuinely blocking states.

### Non-modal inline expansion
Accordion / expand-in-place.
**Wins when**
- Detail-on-demand while surrounding context and scroll position stay meaningful.
- Scannable lists where users open a few of many items (FAQ, order rows, settings groups).
**Fails when**
- Expanded content is large: it swallows the list and the user loses their place.
- Real editing happens inside: no focus, and a stray collapse discards work.
**Heuristics:** serves H6 (context retained), H3 (nothing blocked), H8; risks H3 on accidental collapse of in-progress input.
**Evidence note:** E3 — progressive disclosure is Nielsen-canon: show the core, defer detail; lowers novice burden without capping depth.

### Drawer / side panel
Non-modal panel alongside content.
**Wins when**
- Detail or edit view used *with* the list still visible — master-detail (inbox, tickets, inspectors).
- Repeated open-inspect-close loops where a page navigation per item would double the work.
**Fails when**
- Small screens: the panel becomes a de facto full page — a real page with working Back is more honest.
- Content needs full width (wide tables, editors).
**Heuristics:** serves H6 (both contexts visible), H7 (fast loops), H3; risks H4 when the panel acts like a page but breaks Back/URL expectations.
**Evidence note:** E4 — established desktop convention (mail clients, issue trackers). The common defect is unaddressable panel state — simulate "share a link to this" and "press Back".

### Bottom sheet (disclosure)
Partial- or full-height sheet from the bottom edge, mobile.
**Wins when**
- Contextual actions or detail on mobile without leaving the parent view; thumb-reachable dismissal.
- Variable-height content: share targets, filters, pickers.
**Fails when**
- Multi-step work happens inside: scroll-within-scroll plus accidental swipe-dismiss losing input.
- Transplanted to desktop, where drawer or popover is the native idiom.
**Heuristics:** serves H6 (parent visible above), H7 (reach); risks H5 (swipe-to-dismiss data loss — preserve state or confirm) and H4 off-platform.
**Evidence note:** E4 — native mobile convention (iOS sheets, Material bottom sheets); mostly convention plus ergonomics rather than published research, so verify in simulation.

### Separate page
Full navigation, dedicated URL.
**Wins when**
- The content is a destination: linkable, bookmarkable, Back-button-able — the web's native model.
- The task needs full attention and full viewport; anything longer than a glance.
**Fails when**
- Quick-glance detail inside a scanning loop: a round-trip page load taxes every item.
- Return state is lost: list position and filters not restored on Back.
**Heuristics:** serves H4 (deep links, Back, share all behave) and H8; risks H7 and H6 in rapid compare loops.
**Evidence note:** E4 — the default of the web and the honest baseline every overlay must beat. When torn between overlay and page, simulate the Back press first.

---

## 3. Forms & input

Forms are where H5 (error prevention) and H9 (error recovery) earn their keep; every pattern trades completion friction against error cost.

### Single long form
All fields on one page.
**Wins when**
- The form is short (≲8–10 fields) and the domain familiar; users scan the full scope before committing.
- Expert or repeat users fill it fast and resent pagination.
**Fails when**
- Length intimidates: perceived effort drives abandonment before the first keystroke.
- Logic branches: irrelevant fields are shown to everyone.
**Heuristics:** serves H6 (whole scope visible) and H7; risks H9 (all errors surface at once at submit).
**Evidence note:** E4 — for genuinely short forms a wizard has nothing to save. The length threshold is team judgment (E5) until funnel data (E1) exists.

### Multi-step wizard
Fields chunked into ordered steps with progress.
**Wins when**
- The task is long, branching, or unfamiliar: each step is small enough to complete confidently, and branching hides irrelevant steps.
- Mobile: one thing per screen matches the viewport.
**Fails when**
- Experts run it repeatedly — pacing built for novices becomes a recurring tax.
- Users must preview or edit across steps and there is no review step or free back-navigation.
**Heuristics:** serves H5, H1 (progress indicator), H8; risks H7 and H3 (locked sequence).
**Evidence note:** E3 — chunking complex tasks reduces errors and cognitive load (established HCI finding). Provide review-before-submit and free back-navigation or the H3 cost dominates.

### Inline validation, validated late
Per-field validation on field exit; after a first error, revalidate on keystroke ("reward early, punish late").
**Wins when**
- Long forms where a submit-time error dump would force re-hunting every field.
- Strict-format fields (email, IBAN, dates) where early feedback stops cascading errors.
**Fails when**
- Validation fires mid-typing: flagging half-typed input as wrong punishes the user for an error that doesn't exist yet.
- Cross-field rules are validated per-field — they can only be judged at submit.
**Heuristics:** serves H9 (error shown at its source, in context), H5, H1; risks H9 inverted plus H8 noise when premature.
**Evidence note:** E3 — inline-validation studies (Wroblewski-reported research): validating after field completion improved success rates, speed, and satisfaction vs submit-only; validating incomplete input measurably frustrated users.

### Progressive profiling
Ask the minimum now; collect the rest across later sessions.
**Wins when**
- Value can be delivered before full data exists, and each later ask has an obvious in-context reason.
- Acquisition funnels where every extra signup field costs conversions.
**Fails when**
- The task legally or functionally needs all data up front (KYC, shipping).
- Later asks arrive context-free mid-task — reads as a shakedown and burns trust.
**Heuristics:** serves H8 (minimal first contact), H5 (fewer fields, fewer errors); risks H1/trust when later asks are unexplained.
**Evidence note:** E4 — established growth/UX convention; the cost-per-field intuition is directionally right but product-specific — replace it with your own funnel data (E1) as soon as it exists.

### Smart defaults
Pre-fill the most likely value; the user confirms or edits.
**Wins when**
- A dominant majority answer exists: country from locale, current month, last-used settings.
- Expert flows where defaults + Enter is the fast path.
**Fails when**
- A wrong default is silently accepted — users do not audit pre-filled fields; dangerous for consequential choices (and pre-checked consent is a legal problem, not a pattern).
- No majority value exists: the default just anchors errors.
**Heuristics:** serves H6 (confirming beats producing) and H7; risks H5 via silently wrong values.
**Evidence note:** E3 — default stickiness is among the most robust behavioral-research findings; that power is exactly why the error/ethics side must be simulated, not waved at.

### Destructive action: confirmation vs undo
**Wins when (undo)**
- Almost always, where technically feasible: the action executes immediately and a recovery window absorbs the rare mistake.
- High-frequency semi-destructive actions (archive, delete row) where confirmations would fire constantly.
**Fails when (undo) — confirmation is earned**
- Effects are truly irreversible or external (money sent, email delivered, hardware wiped): undo cannot be honest, so use friction proportional to consequence (typed confirmation, delay).
- The undo affordance is invisible or too brief — then it is a trapdoor with extra steps.
**Heuristics:** undo serves H3 (the emergency exit) and H7; confirmation serves H5 but decays — repeated confirmations habituate into reflex clicks, making H5 self-defeating.
**Evidence note:** E3 — confirmation habituation is well documented, and "prefer undo over confirmation where feasible" is established usability guidance (H3/H5 canon). E4 — Gmail's undo-send as the convention-setting example.

---

## 4. Content density & layout

The axis: **scan-and-compare** (density wins) vs **recognize-and-pick** (imagery and whitespace win). "Cleaner" is a Weak-WHY word; scan time in a simulation is the citation.

### Dense table
Rows × columns, maximum information per screen.
**Wins when**
- Users compare many records on shared attributes, sort, filter, and act in bulk (ops, finance, admin).
- Expert daily-driver screens where scrolling is the enemy.
**Fails when**
- Choice is driven by imagery or one dominant attribute — columns add nothing.
- Mobile portrait: columns cannot survive; horizontal scroll kills scanning.
**Heuristics:** serves H7 and H6 (aligned columns make comparison recognition-based); risks H8 only when unused columns accumulate.
**Evidence note:** E4 — density preference tracks user expertise and visit frequency; "denser = worse" is fashion, not a finding. Simulate scan time for the real task.

### Card grid
One record per card, imagery-forward.
**Wins when**
- Choice is visual recognition: products, media, people — the picture *is* the data.
- Records are heterogeneous and share no comparable columns.
**Fails when**
- Users compare attributes across many items — cards force serial memory (recall across cards, H6 inverted).
- Dozens of uniform records: the whitespace tax multiplies scrolling.
**Heuristics:** serves H6 (visual recognition) and H8; risks H7 and comparison-H6.
**Evidence note:** E4 — commerce/media convention. Card-vs-table is decided by the comparison question above, never by which "looks more modern" (blacklisted).

### Progressive detail disclosure
Summary first; full detail on demand (expansion, panel, or page — pick the mechanism from [family 2](#2-disclosure--overlays)).
**Wins when**
- Mixed audience: novices see the core, experts drill down — H8 and H7 at once.
- Complex records where most visits need a small fraction of fields.
**Fails when**
- The "detail" is needed for the primary decision — hiding it adds a click to every single task.
- Scent is poor: users cannot predict what hides behind the expander.
**Heuristics:** serves H8 and H6; risks H7 when the wrong fields were demoted — expander-use analytics (E1) is the check.
**Evidence note:** E3 — progressive disclosure is Nielsen-canon, studied since 1980s help systems: improves novice success without capping expert depth.

### Responsive reflow vs separate mobile IA
One IA reflowing across breakpoints, or a distinct mobile structure.
**Wins when (reflow)**
- Users do the same jobs on all devices; one URL space, one mental model.
- Content-led products: docs, articles, commerce browsing.
**Fails when (reflow) — separate mobile IA is earned**
- Mobile jobs genuinely differ (field/desk split: technicians log on phones, managers analyze on desktops) — a reflowed desktop IA buries the mobile job three taps deep.
- A dense desktop tool whose "responsive" mode is unusable theater.
**Heuristics:** reflow serves H4 and H6 (one model everywhere); a forced reflow risks H7/H8 for the minority-device job.
**Evidence note:** E4 — responsive-by-default is the web convention. Diverge IAs only on observed device-split evidence (E1), and record it as a revisit trigger — separate IAs double the cost of every future decision.

---

## 5. Onboarding & empty states

First-run attention is a one-shot resource. The real choice is *when* teaching happens: before use (tour), during use (hints), or as use (empty state).

### Guided tour
Sequential overlay walkthrough on first run.
**Wins when**
- The interaction model is genuinely novel and convention-violating — it would not be discovered (rare; be honest about whether yours qualifies).
- Compliance or training contexts where exposure must be provable.
**Fails when**
- The default case: users skip tours or click through blind; information delivered before the need exists is not retained.
- It front-loads recall: five tips at minute zero are five things forgotten by minute two.
**Heuristics:** nominally serves H10; risks H6 (recall burden) and H3 (blocks the eager user's first task).
**Evidence note:** E3 — usability testing repeatedly shows tours skipped and content unretained (NN/g on onboarding tutorials). If a tour is *required* for basic use, the design has an H6 problem the tour is bandaging.

### Contextual hints (just-in-time)
Single tips shown the moment a feature first becomes relevant.
**Wins when**
- The teaching moment coincides with need: one hint, one feature, right when reached.
- Progressively revealing advanced features to established users (H7 discovery).
**Fails when**
- Hints arrive in blizzards — several at once recreate a tour, worse.
- Targeting is sloppy: hints re-shown to users who already did the thing.
**Heuristics:** serves H10 and H6 (teaching at the point of need is recognition, not recall); risks H8/annoyance on bad triggering.
**Evidence note:** E3 — just-in-time instruction outperforms front-loaded instruction for retention (established instructional/HCI finding). Trigger accuracy decides it — simulate the *second* session, not just the first.

### Blank slate with CTA (empty state as first-run teacher)
The empty screen explains what will live here and offers the single next action.
**Wins when**
- Always available as the floor: every new user necessarily sees it — no targeting problem, no dismissal, no interruption.
- Doing the first action teaches better than reading about it ("create your first project").
**Fails when**
- Setup needs multiple steps before any value — one CTA cannot carry it (use a checklist variant).
- Left generic ("No items yet"): squanders the only screen every new user is guaranteed to read.
**Heuristics:** serves H6 (example content is recognition), H10, H1 (state explained, not blank); no structural risks — the cheap default.
**Evidence note:** E4 — convention consolidated across SaaS, grounded in H6/H10 reasoning rather than dedicated studies. Start here; add hints only for what the empty state cannot teach.

---

## 6. Wayfinding within content

Family 1 gets users to a section; this family gets them to an *item*. Search, browse, and filter are complements, not rivals — the decision is which is primary for which intent: **known-item** (user can name it) vs **exploratory** (user will recognize it).

### Search
Query box → results.
**Wins when**
- Known-item intent over a large corpus: naming the thing beats descending a hierarchy.
- Vocabulary is too diverse for any browsable taxonomy to hold everything.
**Fails when**
- Users cannot name the thing — a blank box is pure recall.
- The implementation is weak: typos, synonyms, and zero-result dead ends punish trust fast.
**Heuristics:** serves H7; risks H6 (recall) and H9 (a zero-result page needs recovery: suggestions, spelling correction, browse links).
**Evidence note:** E3 — users overestimate their search skill, and site search underperforms navigation for non-known-item tasks (NN/g). Search complements browse; it replaces browse only in known-item-heavy corpora.

### Browse (category hierarchy)
Descend a taxonomy by clicking.
**Wins when**
- Exploratory intent: users recognize the target when shown options — recognition all the way down.
- Early-relationship users: browsing teaches the corpus structure as a side effect.
**Fails when**
- Items fit multiple categories or none — misfiled means invisible.
- The hierarchy is deep: each level is a scent bet, and four levels of coin-flips end badly.
**Heuristics:** serves H6, H2 (category labels in the users' vocabulary), H1 (position in hierarchy visible); risks H7 for repeat known-item users.
**Evidence note:** E3 — recognition-over-recall is heuristics canon; taxonomy quality is cheaply testable before shipping (card sorting, tree testing).

### Filter / facet
Constrain a result set by attributes.
**Wins when**
- Large homogeneous sets with comparable attributes (commerce, listings): narrowing beats formulating queries.
- Combined intent: browse to a category, filter within it — the standard e-commerce pair.
**Fails when**
- Result sets are small: filter combos returning zero results teach distrust.
- Facets metastasize: thirty checkboxes are a query language in disguise.
**Heuristics:** serves H6 (options visible) and H7; risks H5/H9 on zero-result combinations — show result counts before applying.
**Evidence note:** E3 — faceted filtering is extensively covered in e-commerce usability research; showing counts and disabling empty facets are the test-backed mitigations.

### Breadcrumbs
Root-to-here path trail.
**Wins when**
- Hierarchies are deep, especially with external entry (search-engine landings deep in the tree): instant "where am I" plus one-click up-levels.
- Nearly always affordable: one line, ignored by those who don't need it.
**Fails when**
- The IA is flat — nothing to crumb.
- The journey is non-hierarchical and a synthesized path lies about the structure (H2 violation).
**Heuristics:** serves H1, H6, H3 (up-level escape); it is an orientation aid, never a substitute for primary nav.
**Evidence note:** E3 — NN/g: breadcrumbs show consistent small benefits and no measured harm — one of the few near-free patterns.

### Back behavior
What browser/OS Back does at every state — a compliance bar, not a stylistic choice.
**Wins when (honoring platform back semantics)**
- Always: Back is the user's most-used safety mechanism; matching platform expectation is the entire job.
- Overlays and wizard steps register history states, so Back closes or steps back exactly as users predict.
**Fails when (broken)**
- Back exits the app, loses form state, or resurrects a dismissed modal — each incident teaches fear of the safest button.
- SPA routing forgets scroll position and filters on return.
**Heuristics:** serves H4 and H3; breaking it is among the most damaging H4 violations available, with H9 fallout (no recovery from the "error" of pressing Back).
**Evidence note:** E3/E4 — platform convention backed by decades of user training; broken Back is a chronic top defect in usability transcripts. Simulate at least one Back press in every Phase 4 journey.

---

## Anti-fashion note

Patterns cycle. The hamburger icon dates to the Xerox Star (1981), was reborn as mobile-era fashion, spread to desktops where it hid nav that had room to be visible, then receded when measurement caught up — most famously, teams that had adopted it for primary mobile nav (Facebook among them) moved back to visible tab bars after testing. **The pattern never changed; fashion moved first and evidence corrected it.**

What this means for the pipeline:

- Fashion has no evidence class. "Modern apps do this" is on the Weak-WHY blacklist; as `E4` analogy it may *support* a claim, never carry one.
- Every entry above states **conditions**. Conditions are read from `context.md`, tested in Phase 4 simulation, and cited in the WHY. The inference runs one way: **context + simulation → pattern**. A draft that runs pattern → justification is Phase 5 loop material.
- When this catalog and your simulation disagree, the simulation wins — it is grounded in *these* users (`S#` beats generic `E3`/`E4`). Note the disagreement in the DDR; it is exactly the kind of evidence the ledger exists to accumulate.
- Expect this catalog to age the same way. A revisit trigger on a pattern-hinged DDR ("revisit if the convention shifts on our platform") is not paranoia; it is how the hamburger's adopters should have written theirs.
