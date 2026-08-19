# Top 3 Pipeline-Ready Multimodal "Type C" Benchmark-Task Ideas for Evaluating Multimodal AI Agents

## TL;DR
- The three strongest offline, deterministically-verifiable multimodal-agent tasks are: (1) **Exoplanet Transit Vetting** (photometric time-series + phase-folded diagnostic images + scalar/centroid DV products), (2) **Acoustic Scene Triage / Sound Event Detection** (soundscape audio + spectrogram images + reference clips), and (3) **Analog Circuit Fault Diagnosis with an interactive SPICE simulator** (schematic image + waveform plots + netlist/logs). All three pass the oracle/NOP test, use public/permissive assets, and support 10+ instances without bespoke per-instance clue-writing.
- Each requires genuine cross-modal corroboration (not decorative files), 3–4 consequential non-overlapping milestones, and a semantic verifier (tolerant timing/identity matching, replay against hidden holdouts, or deterministic simulator disposition) rather than prose or file-shape grading.
- **Recommended to pursue first: Exoplanet Transit Vetting** — it has the strongest deterministic ground truth (hidden Kepler mission dispositions that already exist), the clearest public-domain asset base (MAST + NASA Exoplanet Archive), and the richest benchmark precedent (Robovetter, Astronet, ExoMiner).

## Key Findings

**The design space is well-supported by precedent but under-served for this exact niche.** Existing agent benchmarks cluster around web/desktop use (OSWorld, VisualWebArena, REAL), tool-calling (BFCL, τ-bench), and reproducibility (CORE-Bench). Multimodal agent benchmarks (AgentVista, MMInA) exist but rely on either LLM-as-judge or unique-answer QA rather than deterministic semantic verifiers over genuinely complementary modalities. The strongest deterministic-verifier precedents — REAL's deterministic website replicas, sed_eval's event-based F-measure, the xView2 pixel-F1, and the Kepler Robovetter's rule-based dispositions — come from *domain* benchmarks, not agent benchmarks. This is the opening: port a domain's proven deterministic evaluation into a staged agent task.

**Three domains uniquely combine (a) truly complementary modalities describing one situation, (b) a deterministic outcome model, and (c) permissive/public assets at scale.** Exoplanet vetting, sound event detection, and circuit fault diagnosis each have an established, reproducible false-positive/error-scoring mechanism and a public asset pipeline that scales to hundreds of instances.

**Several strong-looking candidates fail the research-context filters** — notably satellite damage assessment (xBD is CC BY-NC-SA, non-commercial and answer-in-the-image), ECG diagnosis (answer-leakage and near single-modality), and network intrusion forensics (weak second modality; label leakage via flow CSVs).

## Details

---

### IDEA 1 — Exoplanet Transit Vetting: "Planet or False Positive?"

**One-sentence premise.** An agent is given the multi-quarter photometric evidence for a Kepler Threshold Crossing Event (TCE) and must decide whether it is a genuine transiting planet or a specific class of astrophysical false positive, producing a disposition plus a reproducible vetting rationale that a deterministic verifier scores against hidden mission dispositions.

**Real-world decision.** Assign each candidate a disposition (planet candidate vs. false positive) and, when false, the false-positive *mechanism* (eclipsing binary via secondary eclipse; background eclipsing binary via centroid offset; half-period eclipsing binary via odd-even depth difference; instrumental/stellar-variability artifact).

**Why it is a meaningful capability to benchmark.** This is a canonical multi-evidence scientific triage: the agent must retain a belief across dependent diagnostics, revise it as each test is applied, and reach an evidence-backed decision with a real downstream consequence (a false "planet" pollutes catalogs; a false "false positive" discards a discovery). It mirrors how expert vetters and systems like ExoMiner actually operate.

**Verified external precedent (direct benchmark precedent).**
- The Kepler **Robovetter** (Coughlin et al. 2016; Thompson et al. 2018 DR25) is a rule-based automated disposition system whose four standardized false-positive flags — not-transit-like, stellar-eclipse/secondary, centroid-offset, ephemeris-match — are stored in the KOI table (`koi_fpflag_nt/_ss/_co/_ec`). This is a deterministic, reproducible outcome model.
- **Astronet** (Shallue & Vanderburg 2018) established phase-folded global+local light-curve views as ML input (code at github.com/google-research/exoplanet-ml); **Exonet** (Ansdell et al. 2018) added centroid channels; **ExoMiner** — Valizadegan et al., "ExoMiner: A Highly Accurate and Explainable Deep Learning Classifier That Validates 301 New Exoplanets," *Astrophysical Journal* 926:120 (2022 Feb 17) — validated 301 new Kepler planets using a multi-branch design whose inputs are exactly the DV-report diagnostics (odd-even, weak secondary, centroid/difference-image, phase-folded flux), reporting recall 0.936 at fixed precision 0.99 ("for a fixed precision value of 99%, ExoMiner retrieves 93.6% of all exoplanets in the test set"). **ExoMiner++** (Valizadegan et al. 2025, "Enhanced Transit Classification and a New Vetting Catalog for 2-Minute TESS Data," *Astronomical Journal* 170(5), 2025 Oct 27) extended this to TESS, processing 147,568 TCEs.
- **Scale precedent:** the Kepler DR25 catalog contains exactly 8,054 KOIs, of which 4,034 are planet candidates, per Thompson et al. 2018 (ApJS 235:38): "The catalog contains 8054 KOIs, of which 4034 are planet candidates with periods between 0.25 and 632 days." (The Q1–Q17 DR24 cumulative total was 8,826 KOIs / 4,696 candidates per Coughlin et al. 2016.) Every KOI already carries a hidden disposition and the four fpflags — the ground truth exists at scale with no fabrication.

**Public/licensed asset sources.**
- **MAST (archive.stsci.edu)** — Kepler/TESS light curves and target pixel files. MAST's Data Use page states verbatim: "Most data hosted at MAST are in the public domain … and therefore do not have restrictions on use." Modality: photometric time series (and pixel data for centroid work).
- **NASA Exoplanet Archive (exoplanetarchive.ipac.caltech.edu)** — KOI dispositions, TCE tables, and Data Validation (DV) products. Per-target DV products are publicly downloadable: DV one-page summary PDFs (per TCE), DV full-report PDFs (per target), and **DV Time Series FITS/IPAC-ASCII files** containing detrended, quarter-stitched and whitened light curves plus transit models (format spec KSCI-19079), all from the Bulk Data Download page. NASA's umbrella data policy (Earthdata) states NASA-mission data are CC0 unless otherwise marked; acknowledgment is requested, not a legal restriction.

**Necessary modalities and cross-modal corroboration (three, each independently necessary).**
1. **Raw/detrended flux time series (numeric).** Supplies the un-phased evidence needed to measure period, detect single-transit vs. periodic behavior, and spot instrumental ramps. Decision affected: is there a real periodic dimming at all? Remove it and the agent cannot independently derive the period or catch systematics — it would be forced to trust pre-computed values (answer leakage).
2. **Phase-folded diagnostic images (visual): odd-even overlay, secondary-eclipse-phase view, transit-shape view.** Expose depth asymmetry (half-period EB), a dip at phase 0.5 (EB secondary), and V- vs. U-shape (grazing/EB) — signals far easier to see folded than in raw flux. Decision affected: which false-positive mechanism, if any. Remove them and the mechanism sub-decision collapses to guessing.
3. **Difference-image / centroid diagnostic (visual + scalar).** Shows whether the photocenter shifts in-transit, indicating a background eclipsing binary rather than on-target dimming. Decision affected: on-target vs. contaminating source. Remove it and background-EB false positives become indistinguishable from planets.
These three describe the *same* candidate from complementary angles (temporal behavior, folded morphology, spatial origin); a correct disposition generally requires agreement or an adjudicated conflict among them.

**Solver loop.** Inspect raw flux → estimate/confirm period and transit epoch → phase-fold and inspect odd-even/secondary/shape → run/read centroid diagnostic → integrate into a disposition + mechanism, revising if diagnostics conflict.

**Milestones (3–4, consequential and non-overlapping).**
- **M1 — Detection & ephemeris:** Answer "is there a periodic transit, and what are its period/epoch/duration?" Output: numeric ephemeris + detection flag. Later milestones fold on these values; a wrong period breaks the odd-even and secondary tests downstream (dependency holds).
- **M2 — Morphological vetting:** Answer "do the folded views show an EB signature (odd-even asymmetry, secondary at 0.5, V-shape)?" Output: per-test verdicts and evidence pointers. Reads M1's ephemeris; feeds M3.
- **M3 — Spatial vetting:** Answer "is the signal on-target?" Output: centroid/difference-image verdict. Must reconcile with M2 (e.g., no morphological EB sign but a centroid shift ⇒ background EB).
- **M4 — Disposition & rationale artifact:** Answer "final disposition + mechanism." Output: machine-readable disposition consumed by the verifier. If M1–M3 artifacts are missing/wrong, M4 is materially worse or wrong.

**Ground truth & consequence.** Hidden reference = the mission's `koi_disposition` and the four `koi_fpflag` values on a held-out set. Correct disposition preserves a discovery / correctly rejects a binary; incorrect pollutes the catalog or discards a planet. Scored quantitatively (disposition accuracy + per-mechanism flag recall).

**Deterministic semantic verifier strategy.** (a) Ephemeris matched within tolerance (period within a small fractional collar, epoch modulo period within a fraction of the transit duration) — accepts any correct derivation. (b) Disposition matched to hidden label. (c) Mechanism flags scored against hidden `fpflag`s with partial credit, accepting any valid FP mechanism the reference marks. Equivalent valid answers are accepted because scoring is on physical quantities and disposition, not on wording. Oracle (bundled DV-derived solution) scores full reward; NOP scores zero.

**Likely shortcuts/leaks and mitigations.** The chief leak is the archive's own precomputed disposition, `koi_score`, and fpflags — these must be stripped from all solver-visible files (filenames randomized to opaque IDs; DV PDFs and KOI rows withheld; only raw + folded views + centroid product exposed). Because `koi_score`/robovetter output is the answer, its presence anywhere is disqualifying. Guard against period "cheating" by requiring the folded views to be generated by the solver from the raw series (M1 output must drive M2 rendering, or the verifier recomputes folds from the submitted ephemeris).

**Scalability plan (10+ instances, easily 100s).** Sample TCEs across dispositions and mechanisms from Kepler DR25 (8,054 KOIs / 4,034 candidates already dispositioned; and TESS TOIs for expansion). Each instance is a target ID with an automated asset-extraction script (Lightkurve for MAST light curves; DV time-series for diagnostics). No hand-authored clues: the hidden labels already exist. Difficulty tiers by SNR / candidate ambiguity.

**Expected authoring/tooling complexity.** Moderate. Needs a reproducible extraction pipeline (Lightkurve/astropy), a diagnostic-renderer, an asset-sanitizer to prevent leakage, and a verifier computing ephemeris tolerance + disposition/flag scoring. All open-source.

**Main risks/unknowns to validate.** (1) Confirm difficulty is non-trivial for strong VLM agents (avoid trivial cases with obvious secondaries). (2) Confirm the sanitizer removes *all* leakage vectors (DV PDFs embed the answer). (3) Confirm centroid/difference-image products are obtainable per chosen target (some faint/short-period targets have noisy difference images). (4) Decide whether to allow the agent to run vetting code (interactive) or only inspect provided products (static-but-multimodal).

---

### IDEA 2 — Acoustic Scene Triage / Sound Event Detection: "What happened, when?"

**One-sentence premise.** An agent receives a soundscape recording plus supporting spectrogram images and labeled reference clips, and must produce a strongly-labeled event list (class + onset/offset) that a deterministic event-based F-measure scores against a hidden ground truth.

**Real-world decision.** Detect and temporally localize each target sound event (e.g., which species vocalizes, or which domestic/urban events occur) and mark its start/end — a monitoring/triage decision (e.g., biodiversity survey, noise/urban monitoring).

**Why meaningful.** Requires cross-modal discrimination under overlap and noise: audio gives timing and vocal identity; spectrograms expose frequency/time structure that disambiguates confusable classes; reference material supports species/class discrimination. The agent must retain and revise a running event list as it inspects complementary evidence.

**Verified external precedent (direct benchmark precedent).**
- **DCASE Task 4** (2018–2024) is the canonical strongly-labeled SED benchmark, scored with an event-based F-measure. From DCASE 2020 Task 4 (Turpault et al., arXiv:2011.00801), verbatim: "an event-based F-score with a 200 ms collar on the onsets and a collar on the offsets that is the greatest between 200 ms and 20% of the sound event's length … computed … using the sed_eval library." This is a deterministic semantic verifier that accepts timing within tolerance and any label ordering.
- **Scaper** (Salamon et al. 2017) is an open-source soundscape synthesizer that emits perfectly correct strong labels while generating soundscapes from isolated events. **URBAN-SED** is built this way: 10,000 Scaper-generated soundscapes totaling ~30 hours with close to 50,000 annotated sound events (10-s clips, 6000/2000/2000 train/val/test), released under CC BY 4.0 (Zenodo record zenodo.org/records/1002874; Salamon et al. 2017, WASPAA, pp. 344–348). **DESED** (DCASE) is likewise Scaper-synthesized. This gives programmatic ground-truth generation with no manual clue-writing.
- Bioacoustic scale/precedent: **BirdSet** (HuggingFace DBD-research-group/BirdSet; test datasets CC BY 4.0, validation POW CC0, CC-ND recordings excluded), **xeno-canto**, and iNatSounds provide large, licensed vocalization corpora; the bird-ID analogy (audio + spectrogram + reference/confounder) is explicitly the model example in the research context.

**Public/licensed asset sources.**
- **Scaper** (github.com/justinsalamon/scaper) — permissively licensed synthesis library; generates audio + exact strong labels. Modality: audio + label track.
- **BirdSet** — focal/soundscape recordings; test sets CC BY 4.0, validation POW CC0; CC-ND recordings excluded. Modality: reference/foreground audio.
- **FSD50K / UrbanSound8K / DESED isolated events** — openly licensed isolated events as the Scaper "soundbank."
- Spectrogram images are generated deterministically from the audio (librosa), so their provenance is intrinsic.

**Necessary modalities (three, each independently necessary).**
1. **Soundscape audio (waveform).** Primary evidence for event presence and precise onset/offset timing. Remove it and there is no task.
2. **Spectrogram / mel-spectrogram images (visual).** Expose frequency-band structure, harmonics, and overlapping-event separation that are hard to hear in mixed audio; drive class disambiguation among confusable sources. Remove them and polyphonic/overlap discrimination degrades materially.
3. **Reference clips + spectrograms and confounders (audio + visual).** Provide the discriminative templates ("is this species A or the confuser B?"). Remove them and rare/confusable classes become unidentifiable, collapsing to majority-class guessing.
Corroboration: all three describe the same acoustic scene; identity from references + structure from spectrograms + timing from audio must agree to place an event correctly.

**Solver loop.** Inspect audio for candidate events → inspect spectrogram to confirm structure/overlap → compare against references/confounders → decide class + onset/offset → update the event list; iterate across the recording.

**Milestones (3–4).**
- **M1 — Activity detection:** "Where are events (regardless of class)?" Output: candidate time regions. Later stages classify these; wrong regions break timing scoring downstream.
- **M2 — Classification against references:** "What class is each region?" Output: labeled regions. Reads M1; uses reference modality.
- **M3 — Boundary refinement & overlap resolution:** "What are precise onsets/offsets, and are overlapping events separated?" Output: refined strong labels. Revises M1/M2 (splits merged events, adjusts collars).
- **M4 (optional) — Summary decision artifact:** e.g., species inventory / event count feeding a downstream monitoring judgment scored on substance.

**Ground truth & consequence.** Hidden reference = Scaper-generated strong labels (or held-out DCASE strong labels). Correct detection/timing yields high event-based F; missed/mis-timed events lower it and would, in the real analogue, corrupt a biodiversity or noise report.

**Deterministic semantic verifier strategy.** sed_eval event-based F-measure with standard collars (200 ms onset; max(200 ms, 20% of event length) offset) accepts any timing within tolerance and any label ordering — inherently semantic and equivalence-tolerant. Oracle = the generation labels (full reward); NOP = empty list (zero).

**Likely shortcuts/leaks and mitigations.** Leak risks: JAMS/label sidecars, filenames encoding classes, or Scaper spec files. Mitigation: ship only audio + rendered spectrograms + references with opaque IDs; withhold all label/spec files; randomize event ordering and background. Prevent "spectrogram OCR of labels" by rendering unlabeled axes only.

**Scalability plan.** Scaper generates unlimited soundscapes from a fixed soundbank with controlled polyphony, SNR, and confusers — 10+ instances trivially, with difficulty tiers by overlap density and SNR. Bioacoustic variants swap in BirdSet/xeno-canto foregrounds.

**Expected authoring/tooling complexity.** Low-to-moderate. Scaper + librosa + sed_eval are mature; main work is the leakage-safe packaging and a reference/confounder curation policy.

**Main risks/unknowns to validate.** (1) Ensure difficulty comes from overlap/confusion, not volume. (2) Confirm agents can't shortcut via generic audio-tagging without timing (event-based F penalizes this). (3) Validate that synthetic soundscapes are not trivially separable; consider mixing in real DCASE recordings for the held-out set.

---

### IDEA 3 — Analog Circuit Fault Diagnosis with an Interactive SPICE Simulator

**One-sentence premise.** An agent is given a schematic image, a faulty circuit's measured waveforms, and a netlist/log, and must localize the faulty component (and its fault mode/value) by choosing simulations under a budget against a deterministic SPICE simulator, then submit a corrected netlist that a verifier replays against hidden test stimuli.

**Real-world decision.** Identify which component is faulty and how (open, short, or out-of-tolerance value), then repair the design so it meets specification.

**Why meaningful.** This is the interactive-offline-experiment pattern the research context prizes: the agent designs diagnostic tests (probe nodes, sweep parameters), a deterministic simulator returns new observations, and those shape the final repair decision. It exercises cross-modal reasoning (schematic topology ↔ waveform behavior ↔ netlist text) plus stateful, budgeted experimentation.

**Verified external precedent (adjacent real-world workflow + tooling).**
- **ngspice** is a mature, open-source SPICE simulator (BSD-3 core; GPL overall distribution) with a regression/QA test harness and standard benchmark circuits (ISCAS'85) shipped in-repo — a deterministic, scriptable engine.
- **SPICEAssistant** (2025) and **SpiceAgent** (open-source, github.com/DavideMilillo/SpiceAgent) demonstrate LLM-agent-over-LTSpice loops (analyze → propose → simulate → evaluate → iterate), and **SPARC** (2025) builds circuit-QA datasets from netlists via SPICE execution — evidence that netlist+simulation agent tasks are feasible and buildable at scale.
- Analog fault-injection/diagnosis is an established methodology (open/short/parametric fault models; PSpice/ngspice fault-simulation literature), giving a principled fault taxonomy for instance generation.

**Public/licensed asset sources.**
- **ngspice** (ngspice.sourceforge.io) — simulator + bundled test circuits; open-source. Modality: the deterministic simulator (replay/experiment engine) and netlists (text/log).
- Public netlist libraries (All About Circuits examples; ISCAS'85; textbook netlists) — openly available circuit topologies to seed instances.
- Schematic images can be author-generated from netlists (KiCad/Qucs-S), giving clean provenance.

**Necessary modalities (three, each independently necessary).**
1. **Schematic image (visual).** Encodes topology and component reference designators/values needed to reason about which node behaviors are expected. Remove it and the agent cannot map waveform anomalies to physical components without reverse-engineering the netlist (weakening the visual-reasoning test).
2. **Measured waveform plots (visual/numeric).** The faulty behavior signature (clipping, wrong gain, oscillation, shifted bias). Drive the hypothesis about fault mode. Remove them and there is nothing to diagnose.
3. **Netlist + simulation logs (text) + interactive simulator.** The manipulable state: the agent edits/probes and observes new outputs. Remove the simulator and the task degenerates to static guessing with no experiment loop.
Corroboration: the schematic says what *should* happen, the waveforms show what *does*, and the simulator lets the agent test *why* — a genuine three-way triangulation.

**Solver loop.** Inspect schematic + faulty waveform → hypothesize candidate faulty components → choose simulations/probes (budgeted) → observe simulator outputs → localize fault → edit netlist → re-simulate to confirm → submit corrected netlist.

**Milestones (3–4).**
- **M1 — Symptom characterization:** "What is the observed anomaly and expected behavior?" Output: structured symptom + expected-vs-actual. Feeds hypothesis space.
- **M2 — Fault localization via experiment:** "Which component/node, using which tests?" Output: ranked hypotheses + the diagnostic runs that support them. Uses M1; consumes simulator budget.
- **M3 — Fault-mode/value identification:** "Open, short, or what value?" Output: specific fault. Revises M2 if confirmation fails.
- **M4 — Repair artifact:** Corrected netlist. Replayed by the verifier against hidden stimuli; depends entirely on M2/M3.

**Ground truth & consequence.** Hidden reference = the known injected fault and a hidden holdout of input stimuli/spec checks. A correct repair passes all hidden transient/AC checks; a wrong one fails them. This is a **replayable artifact** outcome model.

**Deterministic semantic verifier strategy.** Run the submitted netlist through ngspice on hidden stimuli and compare node waveforms to the golden design within numeric tolerances (waveform-fit / spec-threshold pass-fail). Any electrically equivalent fix is accepted because scoring is on behavior, not on which component the agent names or how it words the fix. Oracle (golden netlist) scores full reward; NOP (unchanged faulty netlist) scores zero. A fault-localization sub-score can additionally check the identified component against the injected fault.

**Likely shortcuts/leaks and mitigations.** Leaks: comments in the netlist, filenames, or a golden netlist present in the sandbox. Mitigation: strip comments, randomize designators, isolate golden files from the sandbox (KernelBench-style ground-truth isolation), and score only via replay. Prevent brute-forcing every component by imposing a simulation budget (limited runs), making efficient experiment design part of the score.

**Scalability plan.** From a library of base topologies, programmatically inject faults (open/short/parametric) at each component to mint many instances; the golden netlist + injected fault are the auto-generated ground truth. 10+ instances per topology; difficulty tiers by circuit size, fault subtlety (parametric drift vs. hard fault), and budget.

**Expected authoring/tooling complexity.** Moderate-to-high. Needs a fault-injection generator, a sandboxed simulator harness, a budget/limit mechanism, and a waveform-comparison verifier — but all built on ngspice, which already has a regression harness.

**Main risks/unknowns to validate.** (1) Confirm parametric faults are detectable within tolerance and not ambiguous (multiple components could explain a symptom — may require accepting any consistent fix, which the replay verifier already does). (2) Confirm schematic images are truly necessary vs. redundant with the netlist (may require withholding some netlist detail to force visual reasoning). (3) Validate the simulator budget produces meaningful difficulty without being unwinnable.

---

## Comparison Table

| Criterion | Idea 1: Exoplanet Vetting | Idea 2: Sound Event Detection | Idea 3: Circuit Fault Diagnosis |
|---|---|---|---|
| Multimodal necessity | High (time series + folded images + centroid) | High (audio + spectrogram + references) | High (schematic + waveforms + netlist/sim) |
| Reasoning depth | High (belief revision across diagnostics) | Medium-High (overlap/confusion resolution) | High (budgeted experiment design) |
| Semantic verifiability | High (disposition + ephemeris tolerance + flags) | Very high (sed_eval event-based F, collars) | High (replay against hidden stimuli) |
| Asset feasibility/licensing | Very high (MAST public domain; NEA CC0-umbrella) | High (Scaper permissive; URBAN-SED CC BY 4.0; BirdSet CC BY/CC0) | High (ngspice open; public netlists) |
| Scalability (10+) | Very high (8,054 dispositioned DR25 KOIs) | Very high (unlimited Scaper synthesis) | High (programmatic fault injection) |
| Implementation complexity | Moderate | Low-Moderate | Moderate-High |
| Shortcut risk | Moderate (must strip koi_score/DV PDFs) | Low-Moderate (strip label sidecars) | Moderate (isolate golden netlist; budget) |

## Rejected Candidates (from the 8+ families investigated)

- **Satellite building-damage assessment (xView2/xBD).** Rejected on licensing and leakage: xBD is **CC BY-NC-SA 4.0 (non-commercial)**, and the damage answer is directly visible in the post-disaster image — a single-decision perception task, not a staged cross-modal investigation with hidden consequence.
- **12-lead ECG arrhythmia diagnosis (PhysioNet).** Rejected for answer-leakage and weak multimodality: the diagnosis is essentially encoded in the single ECG signal; "leads" are not independent modalities describing complementary angles, and header (.hea) files carry the SNOMED-coded labels. Datasets are open (ODC-BY / CC), but the task is closer to single-modality classification.
- **Network intrusion / PCAP forensics (CICIDS2017, UNSW-NB15).** Rejected because the second modality is weak (flow CSVs largely duplicate the PCAP) and labels leak via provided labeled-flow files and filenames; genuine cross-modal corroboration is thin.
- **Desktop/web operational workflows (OSWorld/REAL-style).** Rejected here because, while deterministic, they are GUI-execution tasks with limited *genuine* multimodal-evidence corroboration (screenshots are the interface, not complementary evidence about one underlying situation).
- **General multimodal QA (AgentVista/MMInA/MMMU-Pro).** Rejected because outcomes are unique-answer QA or LLM-judged, not staged consequential milestones with a deterministic semantic verifier over holdouts.

## Recommendations

1. **Pursue Exoplanet Transit Vetting first.** It has the cleanest deterministic ground truth (existing hidden mission dispositions and fpflags — no fabricated answers), the strongest public-domain asset base (MAST states its data are "in the public domain"; NASA umbrella policy is CC0), and the deepest benchmark precedent (Robovetter, Astronet, Exonet, ExoMiner validating 301 planets). It is stronger than Idea 2 because its milestones are more genuinely non-overlapping (detection ≠ morphology ≠ spatial origin ≠ disposition, each a different reasoning kind), and stronger than Idea 3 because assets and ground truth already exist at scale (8,054 dispositioned DR25 KOIs) without a fault-injection generator or simulator-sandbox engineering.
2. **Build Sound Event Detection second** as the audio-modality complement — its sed_eval verifier is the most turnkey semantic scorer of the three, making it the lowest-risk second instance for domain coverage.
3. **Treat Circuit Fault Diagnosis as the interactive-simulator flagship** once the sandbox/budget/verifier harness is proven; it best exercises the "interactive offline experiment" pattern but carries the most tooling risk.

**First 3 validation questions before authoring Idea 1:**
1. Does the asset-sanitizer provably remove *every* leakage vector (koi_score, koi_pdisposition, fpflags, DV summary PDFs, filenames) while leaving enough evidence for a fair oracle solution?
2. On a pilot of ~20 targets spanning all dispositions/mechanisms, does a strong VLM agent score well above NOP but well below oracle (confirming non-trivial difficulty and a working oracle/NOP spread)?
3. Are per-target centroid/difference-image diagnostics reliably obtainable for the chosen difficulty tier, or must some mechanisms (background EB) be restricted to targets with usable difference images?

## Caveats
- **Licensing nuance (Idea 1):** The NASA Exoplanet Archive does not display an explicit CC0 banner; the public/free status derives from MAST's explicit public-domain statement and NASA's umbrella CC0 policy (Earthdata) plus the US-government-work nature of Kepler products. Acknowledgment is requested. Confirm with counsel if redistribution (not just use) of repackaged assets is planned.
- **KOI counts:** The citable, authoritative dispositioned-KOI totals are DR25 (8,054 KOIs / 4,034 candidates, Thompson et al. 2018) and DR24 (8,826 KOIs / 4,696 candidates, Coughlin et al. 2016); cite a specific catalog/table with an access date, since the live cumulative table changes over time.
- **Synthetic-vs-real gap (Idea 2):** Scaper soundscapes are perfectly labeled but may be easier than real recordings; use real held-out DCASE strong-labeled clips for the scored set to preserve realism.
- **Ambiguity in fault diagnosis (Idea 3):** multiple faults can explain one symptom; the replay verifier correctly accepts any behaviorally-correct fix, but the fault-localization sub-score must tolerate equivalent explanations.
- **General:** none of these has been *implemented* as an agent benchmark; the cited precedents establish the outcome models, assets, and feasibility, not a turnkey task. Each still requires a pilot trace run to confirm difficulty, oracle/NOP separation, and absence of leakage before approval.