# Roadmap

A living list. Checked items are live.

## Look and content
- [x] Look and feel of The OM Project (rice paper, ink stone, small system type, earth palette)
- [x] Introduction: nine chapters, each a scene; scrolling the panel moves the figure
- [ ] Author's content revisions (in progress)

## Atlas — the perforator hypothesis
- [x] Figure from MakeHuman (CC0): age 1–90, female↔male, runtime subdivision
- [x] Perforator ladder: roots → 374 major → ~3,600 medium → ~100,000 small; trees along the skin
- [x] Knot simulation: vessel tone / collar gel / nerve; breath-gated release; conducted dilation up the tree; age settle
- [x] Consistency pass with the field guide's model: the hold is the wall's tone (the collar is the stiffness sleeve only); a knot lets go as the press lifts; a release frees the children it holds, down the tree, never up
- [x] Tools: press (exhale-gated), roll, hydrodissect, stress brush; scenarios (back ache, desk neck, headache, anxious, cold, sauna)
- [x] Stars and light climbing the trees on release
- [ ] The fascia over days (later): peeling, hollowing and re-knitting, drawn from reports
- [ ] Attachment lines of the fascia (zygoma, mandible, hyoid, clavicle, axilla, inguinal ligament, iliac crest, …)
- [ ] Named fasciae (galea, SMAS, platysma, thoracolumbar fascia, fascia lata)
- [ ] The tissue block: one perforator up close — artery, venae comitantes, nerve, lymphatic, collar, septa
- [ ] Posture with age (kyphosis, forward head) with part-aware deformation
- [ ] Move ladder generation into a Web Worker; mobile quality tiers
- [ ] Exclude cavities (inside the mouth, eye sockets, nostrils, ear canals) from perforator sampling — ray-test each vertex outward
- [ ] Tame additive glare where stalks are seen edge-on at silhouettes and section edges
- [x] Fascial layers, stalks and collars; region-specific depths; section cuts
- [x] Layered anatomy by default (exploded): skin · superficial fat · superficial fascia · gliding plane · deep fascia · muscle
- [x] Perforators at true depths (major through deep fascia, small through superficial fascia); knots at the collar
- [x] Dissection window (off by default; double-click to open one)
- [x] Knots drawn the same in every theory (terracotta); perforators neutral, by size, brightness and a ring
- [x] Hover details in a fixed box; theory menu with short names
- [x] Knots with age: each site's onset read off a held-fraction curve (almost none in infancy, ~⅕ at 35, ~⅔ by the late 50s, → 9 in 10), stress zones first, trees coherent; knots grow with years held; small knots drawn as a warm tint, medium and major as embers
- [x] Deep channels layer: septa, raphes, neurovascular sheaths (22 structures)
- [x] Release: double-click or hold presses (small knots go at once, larger take more); over ~1 s the knots around glide in to fill the space, in waves, each into a less crowded spot nearer the gap (the area evens out; released knots do not return); click selects; shift-click places the window; reset button
- [x] Introduction: a magnified plate of one perforator letting go (chapter 02), linked to its place; the fourteen channels over the deep planes (chapter 07)
- [ ] Release in the introduction, with the breath (a subtle, complex pattern, not simply the out-breath)
- [ ] Stress: a control under which knots re-form (and breath under which they ease) — the dynamic return, shown deliberately rather than on a timer

## Hypotheses in the atlas
- [x] Vascular latch (Johnson): latched arterioles inside muscle (same zones/age curve as perforator knots)
- [x] True-scale cross-section showing where each hypothesis puts the knot (atlas + Hypotheses page)
- [x] Integrated trigger point: knots in taut bands of the muscles Travell and Simons mapped (45 muscle regions, both sides)
- [x] Fascial densification: soft patches in the gliding plane, gathered in the stress zones
- [x] Peripheral nerve: sensitised nerves where they pierce the fascia, beside every medium and major perforator
- [x] Perception: places felt on the skin with nothing beneath, coming and going
- [ ] Referred-pain zones for trigger points; entrapment sites named for nerves

## Maps
- [x] Channels (12 + Du/Ren) and all 361 acupoints (WHO 2008), placed by proportional cun on landmarks; hover card with names, place and nearest anatomy; solo a channel; the anatomy quiets when a map is on (compare chips bring a layer back)
- [x] Sinew channels and their knots (結), after Ling Shu 13: broad bands, knots as diamonds, courses simplified
- [x] Trigger-point map (45 muscle regions, with referred pain) — to compare with the acupoints
- [x] Maps one at a time: a list by tradition, each map's own chips, shared compare chips
- [x] Tender points (1990): the eighteen of the fibromyalgia criteria, placed by definition
- [x] Phones: split screen (figure above, panel scrolling below); tap inspects, double-tap releases, drag turns; nav fits one line
- [x] First-visit hint for release; sharing image regenerated in the current look
- [x] Inner maps, drawn inside the figure and bound to the skeleton (`maps/InnerMap.ts`, `data/subtle.ts`): the microcosmic orbit and three dantian; cakras, nāḍīs and granthis (with where the texts differ); tsa lung — three channels, four wheels as umbrellas, channel-knots, kati. The Traditions page links each section to its map (`/atlas/?map=…`)
- [ ] Dermatomes; myofascial lines
- [ ] Mucalinda's hood and the uṣṇīṣa (iconography layer)

## Site
- [x] Introduction (first version), Hypotheses, Traditions, Library, About
- [ ] Scroll-driven scenes on the introduction (sticky figure changes with each chapter)
- [ ] Knot census chart: burden by age against cutaneous microvascular decline
- [x] Sitemap (`/knots/sitemap.xml`); Research and Simulation in the top bar and indexed
- [ ] Social image per page

## Simulation — the field guide
Plan: `sim/PLAN.md` (28 Sep 2026): each theory, run from its own physiology through the same scenes, shows how its knots would
feel, respond and move, and what an instrument would record; where they part, a measurement decides. The pages' design:
`docs/SIMULATION.md`. The exam phase (26–28 Sep: every theory scored against the author's reports) is retired, and its plan
kept in `sim/archive/`; what it built (the models, the parameters and their sources, the checks, the instrument readings) carries over.
- [x] Built before the turn: the vessel switch from measured numbers (12 sourced, 10 guessed), the checks (hyaluronan cannot hold;
  warming cannot release within a breath; the latch economises), the tree, how a knot sets, trigger points, perception and the
  motor switch as models; the PubMed library tooling; the vessel bench
- [x] G0: the plan; the exam, the matrix and the author's words off the site; the Research page made lean
- [x] G1 (first version, 28 Sep): the engine (patch, scenes, senses, a runner per theory, traits) for T1, T3, T6, T7; the field guide on `/simulation/`; the vessel bench moved to `/simulation/vessel/`
- [x] Subtle breaths with attention as a scene; conducted dilation in the vessel tree (a child's release does not free its parent; a
  parent's frees most of its children); what a breath would have to do, per theory
- [x] The Hypotheses and Simulation pages merged (28 Sep): each theory's account beside what its model shows, with its switch; the
  instrument at the top; `/simulation/` redirects
- [x] The vascular latch (T2) as a model: Johnson's loop, a held prediction kept by the clamp that cuts it off from awareness
- [x] G2 (28 Sep): Research rebuilt around where the seven theories part (generated from the guide), the measurement ladder for all seven, the physics checks (acidity, warmth, the sympathetic delay, pressing a nerve), and the perforators up close
- [x] Densification (T4) and nerves (T5) as models (28 Sep): all seven theories in the guide
- [x] The perforator's sleeve (stiffness), two scenes (rolling the knot, warmth), and the reports set against the models (28 Sep)
- [ ] G3, the rest: the motor switch with the vessel it squeezes; the latch's own rate constants (Hai and Murphy)
- [ ] G4: the atlas driven by the models, theory by theory
- [ ] G5: the fascia as a second system (its own phase and safety review)
- [x] G6, drafted (28 Sep): a preprint (`/research/preprint/`), a one-page pilot protocol (`/research/pilot/`), both with PDFs, and the groups who could help, on the Research page (the groups taken down on 14 Nov, for now: the list is in git history, `dd1bf1a`)
- [x] Perforators and acupoints (2 Nov): are perforators in the same place in everyone, and do the WHO points sit on them? Research `#points` (since 14 Nov on Traditions, `#points`), from `sim/exploratory/2026-11-02-acupoints-perforators.py` (→ `src/data/sim/acupoints.json`); Traditions, the introduction's chapter 07 and the timeline corrected (Heine's 80% is reported, not established)
- [x] Position paper (2 Nov): the perforator hypothesis argued from established physiology alone (`/research/perforator-hypothesis/`, PDF via `scripts/pdf.ts`), with the fascia, the acupoints, the dangers and the predictions; written by AI under the author's direction and reviewed by a second model; linked from Research, About and the Library. Published on Zenodo the same day (doi 10.5281/zenodo.23901649, superseding the September preprint 10.5281/zenodo.22709006), with Scholar tags on the page; the companion preprint has no DOI yet
- [x] Experiments that might help (14 Nov): on the Research page (`#experiments`), fourteen sketches on two questions, what a knot is and what runaway release is, equally weighted and listed in the order they build on one another; the draft call on ResearchHub (`docs/RESEARCHHUB.md`) repeats them and points researchers there; the preprint and the pilot retired, their addresses redirecting
- [x] The Research page, the experiments alone (14 Nov): nothing from the models on it, so that researchers meet the experiments first; what physics allows moved to Hypotheses (`#physics`, where the accounts' "the check" now points), how a knot sets and the tree of vessels to `/simulation/vessel/`, perforators and acupoints to Traditions (`#points`; the position paper's `research/#points` lands on the experiment on acupoints, which links there); the tells, what the models suggest, the measurement ladder, what we need and the method left the site; the ResearchHub draft points to Hypotheses for the theories; who could help taken down too, for now; Traditions now comes before Research in the header
- [x] The Research page reorganised (14 Nov): two open questions; what would help most, the judgements asked of researchers (the lowest-hanging fruit, what to address first, what they could do, with a reading of the list welcome on its own); and the experiments grouped by what each needs, in the order they build on one another (first finding knots, then the six that need knots found, runaway release with its characterisation first, and four that stand alone), each with the kind of study it would be (phenomenology, reliability, diagnostic accuracy, epidemiology, histology and the rest); the caution on runaway release now sits where it is first described; the ResearchHub draft asks the same, its letters opening with a reading of the list; and "experiments" became "studies", since several are surveys, interviews or analyses (anchors `#studies` and `#study-N`, the old `#experiments` and `#experiment-N` kept as aliases), the call on ResearchHub now "a call for studies"
- [x] Vasocomputation on the Research page (14 Nov): the open questions name the two vascular accounts, vasocomputation's latch (Johnson 2023) and the perforator view, which grew from it and from the phenomenology of runaway release (the author's correction, also made on Hypotheses and in the introduction's tour; the paper's §1.3 still tells only the vasocomputation line, for its next version); study 12 also measures myosin phosphorylation, to tell the latch from a wall that sets (Hai and Murphy 1988); study 15, vasocomputation's own test, records vasomotion through deep meditative cessations, in the brain and over a knot (until then the perforator view had three studies and the latch none); study 3 adds attention to the ways knots are released; study 9 asks whether runaway release is a syndrome rather than naming it one; the ResearchHub draft credits vasocomputation and cites both papers
- [x] Position paper, draft 3 (3 Nov): no knot needs months to free, only more skill; how a knot forms (a surge, then a stress that lasts); runaway release named as a risk on the paper (§5, §9) and in Moderation (introduction and About), described from the fullest accounts, with its triggers kept vague; water, which some say eases releases, read as counting against the hypothesis in the young (§3.5, Prediction 11), with the danger of drinking too much; the slower phase read in the vessels too (flow-driven remodelling); the hypothesis framed as a case of vasocomputation's idea rather than a rival (abstract, §1.3, §2, §3.3, §4; the hypotheses, research and introduction pages), with the latch kept as the closest alternative hold, and in the wall as what may make a hold cheaper but not longer; the site cites the concept DOI (10.5281/zenodo.23901648). On Zenodo as draft 3, 10.5281/zenodo.23925028 (3 Nov), with ORCID updated.
- [x] Position paper, draft 4 (14–19 Nov): knots are bumps, from very small to about the size of a penny, painless unless pressed hard, and not tender points; the breath that goes with a release is a trained one; the advice of foam-rolling teachers beside Box 1; where the perforators were first proposed (by an AI model, asked to account for two reports of runaway release, §1.3 and the statement of authorship), and runaway release resting on two reports, as one continuous process. Extended on 18 Nov: an instrument that sees a vessel by its flow cannot see one held shut, so the first prediction maps the perforators before the knots are released and again after; a pocket of dammed blood as a second candidate for the bump; what surgeons' scans allow; a lymph-vessel variant, weighed and set aside. And on 19 Nov: a release that is felt, often with a rush of feeling, as the mark of the knots meant (a mark, not something to seek); an area with many knots felt more as a dull block, where a trained breath may be needed to feel its knots as distinct bumps and to release them; and the studies' rule on breathing (the Research page and `docs/RESEARCHHUB.md` in step). On Zenodo as draft 4, 10.5281/zenodo.24376190 (19 Nov), with ORCID updated; the site's PDF is that file.
- [x] Position paper, draft 5 (22 Nov): nothing from the project's own models (their numbers and the figure of the wall's switch are gone, and the paper says the models were an exercise in using AI); the statement that a knot lets go as a hand lifts and not while it presses is withdrawn, and when a knot lets go relative to pressure is an open question; what is not known is said early (the abstract and Section 2); softer on water; medical advice first among the places to find help. On Zenodo as draft 5, 10.5281/zenodo.24454905 (22 Nov); the site's PDF is that file. The same day the site labelled the simulation an exercise in using AI (Hypotheses, About, the single-vessel page) and "What physics allows" became "Rough checks".
- [x] The Research page asks for letters of intent (19–22 Nov): what a letter holds, how letters are weighed and what happens next (`#respond`), with the same ask in the draft call (`docs/RESEARCHHUB.md`), which lists the studies and points to the page. The knots meant are named by their felt release. Thirteen studies since 22 Nov: the first asks people who foam-roll what they feel, whether another hand can feel a knot is a study of its own, the post-mortem study no longer needs knots marked in life, and three studies are gone (a small artery held shut for hours; the breath and the skin of the trunk; whether a knot is a stable thing). On runaway release, the study that describes it (12) is open for letters and may begin with one or two people who might be introduced, with their agreement; examining people in it (13) is limited to those one or two. The two studies that begin with what people report (1 and 12) are named as a likely place to start.
- [x] Pre-launch polish (23 Nov, from a pull request by another agent, merged in part): the Research page opens with a strip of links and lists the studies in a quick-scan table, with two-column cards; the paper's page is wide so its tables have room; chapter dots on the Introduction; five more papers in the Library, and the closest existing work for the study of vasomotion in deep meditation. What the site says of how releases travel now matches the paper: down a tree by pressure from the source, not by a dilation conducted along the wall, which fades over millimetres (Introduction, Hypotheses, Traditions).
- [x] Decided by the author from that pull request (23 Nov): no draft 6, so the paper stays at draft 5, and its next version keeps two of the pull request's ideas (a large bump as a family of shut branches under one parent, and one hedged sentence on a nerve route for the feeling a release can bring); the call stays open to academic institutions only, not to 501(c)(3) non-profit research organisations; and its framing stays in the author's words. The pull request's commit (7e29601) holds the text.
- [x] The call and the Research page no longer say that an invited full proposal is paid for (2 Dec, at the author's word: it may or may not be).
- [x] Publication (2 Dec): a letter says where its writer would expect to publish; a fourth criterion weighs whether the work could yield a significant paper in a peer-reviewed journal, whichever way it comes out; funded work is hoped to report in such a journal where it can (the Research page and the call in step).
- [ ] Perforators and acupoints, next: the same people mapped by thermal camera and Doppler against blinded point marks; or DIEP planning CTAs against the Kidney, Stomach and Spleen lines
- [ ] G6, next: the author's review; pre-registration; approaching a lab (the author's call)
- [ ] Measure or source what decides the most: the wall's length–tension width and thickness; how fast the skin's small arteries
  ease when drive falls; how hard a few latched motor units squeeze a vessel beside them

## Open questions (for the author)
- Pressed, with slow breathing: does a knot let go while the hand still presses, or as it eases off? The theories split on it.
- How should manipulation (pressure, breath) return to the atlas, if at all?
- The simulation: a pilot measurement; a co-author; reports from other practitioners (`sim/PLAN.md` §10–11).
- Papers to get: Hai & Murphy 1988 (the latch's rate constants, for T2).
