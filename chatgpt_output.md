I completed the research pass against your supplied criteria as a **hard filter**, not merely as inspiration. I screened eight workflow families and rejected several that initially looked attractive because they failed on licensing, genuine multimodal necessity, offline feasibility, or semantic consequence.

The three strongest candidates are:

1. **Audio-Visual Incident Localization → Constrained Camera Tracking Replay**
2. **Flood-Blocked Route Recovery from Post-Disaster Imagery**
3. **Cross-Modal UI Regression Triage → Executable Repair**

The first is the cleanest to pursue immediately. The second has the strongest real-world operational consequence but one licensing question remains around SpaceNet8 annotations. The third has excellent deterministic evaluation but requires careful anti-shortcut instance construction.

---

# Research sweep: 8 workflow families investigated

| Workflow family | Strongest evidence | Result |
|---|---|---|
| Audio + video sound-event localization | STARSS23 / DCASE audiovisual SELD | **Final #1** |
| Disaster imagery + road-network routing | SpaceNet8 | **Final #2** |
| Screenshot + runtime + source-code repair | VisualWebArena, WebArena-Verified, Playwright, GUI bug-localization research | **Final #3** |
| Acoustic + vibration industrial diagnosis | UOttawa + KAIST rotating-machine datasets | **Revise / reject for now** |
| Autonomous-driving incident response | CARLA | Reject: simulator/tooling burden |
| Household embodied manipulation | BEHAVIOR-1K / OmniGibson | Reject: too heavy for this pipeline |
| Astronomy signal vetting | TESS/MAST | Reject: provenance + leakage/domain-contract problems |
| Generic YouTube audio-video event localization | VGGSound / AudioSet-family data | Reject: underlying media-rights problem |

This satisfies the requested ≥8-family search before selection.

---

# 1. Audio-Visual Incident Localization → Constrained Camera Tracking Replay

### Benchmark premise

**Given synchronized spatial audio and 360° video of a cluttered real scene, determine which consequential sound event is active, associate it with the correct physical source, and produce a camera-tracking program that keeps that source in view under slew/FOV constraints.**

### Real-world decision

A monitoring system hears an event—knocking, footsteps, speech, a bell, a door, etc.—and must decide **what happened, where the responsible source is, and where an inspection/PTZ camera should point over time**.

This turns audiovisual localization into a consequential operational decision: the output is not a description; it controls whether the relevant source would actually remain observable.

---

## Why this is meaningful

STARSS23 was explicitly designed for **audio-visual sound-event localization and detection (SELD)**. It combines multichannel audio and synchronized video, with human temporal labels and spatial labels based on optical/motion-capture tracking. Its authors report benefits from visual object positions in audiovisual SELD. [STARSS23 paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/e6c9671ed3b3106b71cafda3ba225c1a-Abstract-Datasets_and_Benchmarks.html) 

This is therefore unusually good benchmark material because the hidden truth is not another model's judgment: it is **time-indexed event identity plus measured source direction**.

### Evidence classification

**Direct benchmark precedent.** DCASE uses STARSS23 for audiovisual SELD, and Sony publishes the benchmark baseline. The baseline predicts active event classes plus their DOA trajectories. [Sony baseline](https://github.com/sony/audio-visual-seld-dcase2023) 

**Adjacent real-world workflow evidence.** Sound-event localization is applicable to monitoring, surveillance and robotic perception; STARSS itself evaluates tracking/localization of sound-producing physical sources. 

**Proposed inference.** Converting the estimated trajectory into a **constrained PTZ-camera replay** is my benchmark design; STARSS/DCASE does not itself benchmark camera control. That extra layer needs validation before authoring.

---

## Public/licensed assets

### STARSS23

Direct source: [Zenodo STARSS23 record](https://zenodo.org/records/7880637)

License: **MIT License** according to the dataset record. 

Available evidence includes:

- 4-channel spatial audio;
- synchronized 360° equirectangular video;
- human event-class/time annotations;
- DOA and source-distance reference values;
- spatial labels derived from optical tracking.

DCASE documents **13 event classes**, common overlap of up to three simultaneous target events, and occasional overlap up to six. 

The development corpus alone contains **168 clips across 16 rooms**—70 Tokyo clips totaling about two hours and 98 Tampere clips totaling about 5.5 hours. Another 79 evaluation clips total about 3.5 hours. Video is 1920×960 at 29.97 fps and synchronized with the audio except for 12 explicitly documented missing-video recordings. 

That supports the *raw-scale* claim. It does **not** prove that 168 good Type-C instances exist; qualifying segments still need an automated multimodal-difficulty screen.

---

# Necessary modalities

### 1. Spatial audio

Unique signal: event identity/onset and acoustic direction, including events that may be visually ambiguous, temporarily occluded, or outside the current region of attention.

Decision affected: **which event is active and when tracking should begin/end**.

Remove it and the solver could follow visually salient people/objects without establishing which object actually generated the target sound.

### 2. 360° video

Unique signal: spatial object/source correspondence—the physical object/person at the estimated acoustic direction and its motion.

Decision affected: **which physical source trajectory should be tracked**.

Remove it and the solver has an acoustic DOA trajectory but weaker source association when events overlap or multiple plausible sources occupy nearby directions.

STARSS was explicitly created to combine these two signals, and its benchmark reports benefit from visual object positions. 

**Important constraint:** not every STARSS clip necessarily requires both modalities. Instance generation therefore must deliberately select segments where unimodal solutions are inadequate.

---

# Solver loop

`inspect audio → establish event timeline → inspect synchronized video → bind events to physical source → derive track → replay camera → inspect misses → revise`

That is substantially stronger than `watch/listen → classify → write report`.

---

# Milestones

### M1 — Which relevant event is active, and when?

Solver produces a structured event timeline:

`class, onset, offset, confidence/ambiguity`

Distinct reasoning: temporal acoustic/event analysis.

**Dependency:** M2 only searches the video during candidate time intervals produced by M1. Bad event segmentation introduces wrong visual candidates.

### M2 — Which physical source generated it, and where does it move?

Using synchronized video plus the M1 timeline, solver produces a time-indexed target trajectory:

`timestamp → azimuth/elevation or normalized panorama position`

It may revise incorrect M1 event boundaries if visual evidence demonstrates a bad association.

Distinct reasoning: cross-modal temporal correspondence + spatial association.

**Dependency:** M3 consumes this trajectory directly.

### M3 — What camera policy keeps the source observable?

Solver outputs a PTZ-like schedule:

`timestamp, pan, tilt, FOV`

subject to visible constraints such as maximum slew rate and minimum/maximum FOV.

Distinct reasoning: constrained planning/trajectory transformation.

A deterministic replay returns observable diagnostics such as target-out-of-frame intervals or budget violations.

### M4 — Can the policy be repaired after replay?

Solver revises M2/M3 using the replay diagnostics, then submits the final schedule.

Final scoring occurs on a withheld temporal segment or withheld target intervals.

Without correct M2 state, M3/M4 require genuine repair; therefore the milestones pass your dependency test.

---

# Ground truth and consequence

DCASE's reference labels are frame-indexed and include active class, source identity, azimuth, elevation and distance, with a 100 ms temporal resolution. 

The consequence can therefore be literal:

- correct event/source → camera is on target;
- wrong association → camera tracks the wrong person/object;
- poor trajectory → target leaves FOV;
- impossible trajectory → slew constraint is violated;
- false event → camera spends its attention budget on an irrelevant source.

No prose judge is needed.

---

# Deterministic semantic verifier

Hidden replay should score outcomes rather than exact files:

**Event localization:** temporal IoU/F1 with tolerance around onset/offset.

**Source localization:** angular error against hidden DOA trajectory, only during active target frames.

**Camera replay:** at each evaluation frame, project hidden ground-truth DOA into submitted camera FOV.

Score something like:

`target coverage − false-tracking penalty − slew violations − reaction delay`

Equivalent solutions naturally pass: ten different pan/tilt schedules are all valid if they keep the correct source within the permitted FOV and obey the same operational constraints.

This is a particularly strong semantic verifier because it tests **physical consequence**, not matching a canonical JSON trajectory.

---

# Shortcut/leak audit

Major risks:

- STARSS development directories contain reference labels.
- Clip names/split metadata may permit memorization.
- Easy scenes may have one obvious visible source.
- A wide 360° FOV would trivialize the tracking stage.
- If the target class is explicitly named too narrowly, event detection can collapse into simple search.

Mitigations:

- package raw audio/video only; exclude label directories;
- rename clips and remove source dataset identifiers from solver-visible metadata;
- create benchmark-local timestamps rather than original filenames;
- restrict camera FOV and slew budget;
- algorithmically select segments with overlapping events/moving sources;
- reject any instance that is solved sufficiently well by audio-only or video-only baselines.

That final **unimodal-ablation gate** should be mandatory.

---

# Scalability

The source corpus demonstrably has hundreds of recordings, 16 development rooms, 13 event classes and frequent polyphony. 

**Supported claim:** the raw dataset is easily large enough to search for >10 task candidates.

**Inference requiring validation:** at least ten recordings will satisfy the stronger Type-C filter of cross-modal ambiguity + meaningful source movement + camera-control difficulty.

An automatic generator could scan labels for:

- ≥2 simultaneous localized events;
- minimum angular target movement;
- minimum event duration;
- source crossings/proximity;
- no missing synchronized video;
- sufficient separation between train/test instances.

Then humans review only generated candidates instead of writing clues.

---

# Authoring/tooling complexity

**Moderate-low.**

No heavy physics simulator is required.

A verifier needs:

- FFmpeg/OpenCV or equivalent for media preparation;
- WAV/audio tooling;
- a small deterministic spherical-coordinate/FOV simulator;
- standard CSV/JSON parsing.

The replay engine is simple geometry.

### Main unknowns

1. How many clips actually defeat both unimodal baselines?
2. Does the annotated acoustic DOA align closely enough with visually observable source position for camera replay?
3. How should occluded/non-visible-but-audible periods be scored?

### Recommendation

**GO, pending those three validation experiments.**

---

# 2. Flood-Blocked Route Recovery from Post-Disaster Imagery

### Benchmark premise

**Use post-flood satellite imagery and a road network to determine which roads remain traversable, plan an emergency route, selectively investigate uncertain edges, then revise the route before deterministic traversal replay.**

### Real-world decision

Can an emergency vehicle travel from staging point A to incident point B **without entering flood-blocked road segments**, and which route should it actually take?

This is exactly the sort of consequential decision your benchmark criteria favor: bad visual reasoning produces a failed route rather than merely an incorrect paragraph.

---

## Why it is meaningful

SpaceNet8 explicitly targets infrastructure/flood mapping for disaster response, including **route obstructions, flooded roads/buildings and road-speed prediction**. [Official SpaceNet8 repository](https://github.com/SpaceNetChallenge/SpaceNet8) 

The challenge asks how accurately flood-obstructed roads can be characterized from pre-event roads and post-event satellite imagery. [SpaceNet8 challenge page](https://www.topcoder.com/challenges/a6c49990-e4a9-4e90-a731-4cc6502e6beb) 

The CVPR paper describes roughly **850 km²**, ~32,000 buildings and ~1,300 km of roads. [CVPR paper](https://openaccess.thecvf.com/content/CVPR2022W/EarthVision/html/Hansch_SpaceNet_8_-_The_Detection_of_Flooded_Roads_and_Buildings_CVPRW_2022_paper.html) 

### Evidence classification

**Direct benchmark precedent:** flooded-road mapping and road-speed extraction from satellite imagery.

**Adjacent workflow:** the challenge itself motivates rapid damage mapping for directing first responders and evaluating route obstruction. 

**Proposed inference:** converting those predictions into a multi-stage **route-planning/reconnaissance/replay benchmark** is not a native SpaceNet8 task.

---

# Asset sources and licensing

### Satellite imagery

The SpaceNet8 paper states that its imagery is released under **Creative Commons 4.0 Non-Commercial** terms. [IEEE source](https://www.computer.org/csdl/proceedings-article/cvprw/2022/873900b471/1G562AxvvH2) 

### Road/flood annotations

SpaceNet8 publicly distributes reference data for its challenge and its baseline explicitly trains on pre-event imagery/reference data and flood labels. 

However, **I did not find a primary source in this pass that states as explicitly as the imagery statement that every annotation/reference table is covered by the same CC BY-NC 4.0 license.**

That matters.

So I would **not yet claim the annotation assets are cleared for benchmark redistribution**. Their exact license should be verified before approval.

A fallback is to provide road topology from OpenStreetMap under its ODbL terms, but that creates its own attribution/share-alike obligations and does not solve the hidden flood-label question.

This licensing uncertainty is the main reason this is ranked second rather than first.

---

# Necessary modalities

### 1. Post-event satellite imagery

Unique signal: whether particular road sections are visibly inundated, disrupted or ambiguous after the disaster.

Decision: which edges should be considered passable or suspect.

Remove it and the solver sees the nominal network but cannot infer disaster state.

### 2. Structured road graph/table

Unique signal: connectivity, junction topology, edge lengths/speeds and candidate alternate paths.

Decision: whether local flood observations actually break end-to-end accessibility and what detour is viable.

Remove it and the task degenerates into pixel classification; the solver cannot reason about route consequence.

The modalities refer to the **same physical road network**, one describing state and the other topology.

---

# Solver loop

`inspect map + imagery → update road-edge state → compute route → investigate uncertainty → update edge state → recompute route → traverse/replay`

This is a very natural Type-C loop.

---

# Milestones

### M1 — Which relevant road edges are traversable?

Output:

`edge_id → passable / blocked / uncertain`

plus optionally estimated traversal cost.

Distinct reasoning: geospatial visual change/flood interpretation.

### M2 — Given that edge state, what route should the responder take?

Output ordered edge/node sequence and predicted cost.

Distinct reasoning: graph planning.

If M1 is wrong, the proposed route crosses blocked edges or takes unnecessary detours.

### M3 — Which uncertainty should be resolved?

Give the solver a limited reconnaissance budget—e.g. request two road-edge zooms.

The deterministic simulator reveals the corresponding withheld high-resolution crop or second post-event observation.

Solver must choose **which uncertain edges are decision-critical**, not simply inspect everything.

Distinct reasoning: information acquisition under a budget.

### M4 — Revise and commit the route

Solver updates passability judgments and recomputes the route.

Hidden replay determines whether the submitted vehicle reaches the destination and at what travel cost.

That is a genuine stateful chain: M3 only makes sense because of the candidate route produced from M1/M2.

---

# Ground truth and consequence

Hidden flood-road labels establish which road segments are actually compromised; hidden/reference road speeds provide traversal costs.

The verifier simulates a vehicle walking the submitted graph path:

- blocked edge → traversal failure;
- disconnected path → failure;
- excessive detour → reduced efficiency score;
- valid alternative route → accepted;
- optimal or near-optimal safe route → high reward.

The SpaceNet8 benchmark itself targets flooded-road characterization and road speed, so this semantic outcome is directly connected to its data. 

---

# Deterministic semantic verifier

Do **not** compare against one canonical route.

Instead:

1. validate that every submitted edge forms a contiguous start→goal path;
2. look up hidden passability;
3. fail or penalize blocked traversal;
4. sum hidden edge travel costs;
5. compare cost to the optimum feasible path under hidden state.

For example:

`route_score = hidden_optimal_cost / submitted_valid_cost`

capped at 1.

Any semantically equivalent detour can therefore score full or near-full credit.

The reconnaissance stage can likewise be scored indirectly: the solver is not rewarded for selecting canonical crops; it receives information and is rewarded if the resulting route improves.

---

# Shortcut/leak audit

Risks:

- visible GeoJSON may contain flood attributes;
- filenames may expose area/event identity;
- masks accidentally included beside imagery would reveal answers;
- precomputed challenge outputs could be memorized;
- start/goal pairs could produce only one topological path, trivializing reasoning;
- reconnaissance may be useless if the initial image is already definitive.

Mitigations:

- derive solver-visible graph with **flood attributes removed**;
- random opaque edge/tile IDs;
- strip geotags/metadata not required by visible semantics;
- no masks or solution tables in solver filesystem;
- select subgraphs with ≥2 viable pre-event route alternatives;
- require at least one route-critical uncertain/blocked edge;
- ensure reconnaissance materially changes posterior route choice in the oracle.

---

# Scalability

The underlying corpus has ~1,300 km of roads over 850 km², so there is clearly substantial raw geographic scale. 

A generator can search connected road subgraphs for start/goal pairs satisfying deterministic criteria:

- path length in a desired range;
- ≥2 alternate pre-flood paths;
- at least one flooded edge on the nominal shortest path;
- a safe detour exists;
- at least one ambiguous edge is available for reconnaissance.

**That ≥10-instance yield is an inference**, not a fact established by SpaceNet8. It must be measured by running the generator.

No hand-authored clue chains are required.

---

# Complexity

**Moderate.**

Common components:

- GeoPandas/Shapely;
- NetworkX;
- raster/image crop utilities;
- deterministic shortest-path verifier;
- simple reconnaissance asset server/replay.

No GPU is required at verification time.

### Main risks

- exact redistribution license for annotation/reference files;
- satellite-image registration issues;
- poor-quality/misaligned post-event imagery;
- some roads may be visually impossible to adjudicate fairly.

Notably, the SpaceNet8 winning-solutions repository itself reports exclusions for annotation errors and lower-quality imagery, confirming that source-quality screening matters. 

### Recommendation

**GO CONDITIONALLY:** resolve annotation licensing and run a fair-instance-generation study first.

---

# 3. Cross-Modal UI Regression Triage → Executable Repair

### Benchmark premise

**Given a failing rendered UI state, source/DOM structure and runtime evidence, identify the actual user-visible regression, localize its cause, repair the application, and survive hidden cross-state browser replays.**

This is deliberately **not** “inspect screenshot → file bug report.”

The artifact being scored is a working system.

---

## Real-world decision

A developer must decide:

**What is actually broken, what implementation caused it, and what minimal repair restores intended behavior without breaking other states or viewports?**

---

# Why this matters

VisualWebArena already demonstrates **reproducible, execution-based evaluation of multimodal web agents** and contains 910 released visual-web tasks. [VisualWebArena](https://github.com/web-arena-x/visualwebarena) 

More importantly, WebArena-Verified demonstrates that web-agent evaluation can be performed **offline through network-trace replay with deterministic scoring**, explicitly removing LLM-as-judge evaluation in favor of normalized/structural comparison. It provides 812 verified tasks and a 258-task hard subset. [WebArena-Verified](https://github.com/ServiceNow/webarena-verified) 

There is also evidence that GUI information materially aids software fault localization. A study on 80 reproducible bugs from 39 open-source Android apps found GUI-interaction information improved Hits@10 by 13–18% relative to baseline text-retrieval bug localization. [Paper](https://arxiv.org/abs/2310.08083) 

Another study found visual and textual UI representations have different strengths and that adding localized buggy UI information improved code localization by 9–12% Hits@10. [Paper](https://arxiv.org/abs/2408.04075) 

### Evidence classification

**Direct benchmark precedent:** multimodal web interaction + deterministic execution/replay evaluation.

**Adjacent real-world evidence:** GUI visual state can help localize underlying source-code bugs.

**Proposed inference:** automatically generated, author-owned web regressions structured specifically as 3–4 Type-C repair milestones.

---

# Assets and licensing

The cleanest implementation should **not reuse third-party website content at all**.

Use benchmark-author-created mini applications containing:

- HTML/React components;
- CSS;
- local images/icons;
- JSON/API fixtures;
- deterministic frontend state.

Those assets can be authored and licensed by the benchmark itself.

Tooling can use **Playwright**, whose repository/software is open source, while its official test APIs support both semantic assertions and screenshot comparisons. [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) 

ARIA/accessibility-tree snapshots and element-state assertions provide additional non-pixel evaluation mechanisms. [ARIA snapshots](https://playwright.dev/docs/aria-snapshots) 

VisualWebArena itself is MIT-licensed code, though this proposal does not need its third-party website data. 

---

# Necessary modalities

This candidate has the **highest multimodal-shortcut risk of the three**, so instance design matters.

### 1. Rendered screenshot / short visual reproduction

Unique signal: the actual spatial manifestation—occlusion, wrong responsive layout, clipped content, mismatched visual state, disappearing affordance.

Decision: what the user-visible failure actually is and which UI region/state matters.

Without pixels, the solver may see suspicious code but cannot determine which candidate bug manifests.

### 2. Source/DOM/code

Unique signal: executable implementation and causal repair location.

Decision: which component/style/state implementation must change.

Screenshot-only cannot produce a grounded executable repair.

### 3. Runtime trace/network/console state — only where justified

Unique signal: distinguish a visual symptom caused by runtime state or failed resource/data flow from an otherwise similar pure-layout failure.

Decision: CSS/component fix versus state/request/resource fix.

This modality should **not be mandatory on every generated instance merely for modality count**. Only retain instances where ablation demonstrates that it affects diagnosis.

The minimal guaranteed task is screenshot + code/DOM.

---

# Solver loop

`reproduce → inspect rendered failure → localize against code/runtime → patch → execute browser replay → observe residual regressions → revise`

---

# Milestones

### M1 — What observable behavior is actually wrong?

Reproduce the provided state and emit a structured defect specification:

- affected element;
- state/viewport;
- measurable failed invariant.

This is not free prose; for example, `checkout.total overlaps checkout.submit at viewport X`.

### M2 — What implementation caused it?

Map the rendered defect into the component/source/runtime chain.

Output a causal localization, such as file/component plus defect category.

M3 cannot be solved robustly without identifying the relevant implementation state.

### M3 — Repair the application

Produce the executable patch.

Visible tests may cover the reported state but not the full hidden state matrix.

### M4 — Validate and revise against replay

A deterministic validation run exposes a bounded set of diagnostics from public tests; solver can revise.

Final hidden tests run:

- additional viewport widths;
- alternate content lengths;
- loading/error states;
- keyboard/accessibility paths;
- related components.

Wrong diagnoses lead directly to patches that fail those hidden states.

---

# Ground truth and consequence

The hidden truth is **application behavior**, not a human-written “correct explanation.”

Correct repair means, under deterministic browser execution:

- required element remains usable/visible;
- intended action causes the correct state transition;
- accessibility semantics remain correct;
- specified geometry/layout invariants hold;
- unrelated states do not regress.

Wrong repair gives reproducible test failures.

---

# Deterministic semantic verifier

Use a combination rather than pure screenshot similarity.

### Functional

Playwright assertions:

- expected URL/state;
- element visibility;
- clickability;
- form values;
- state transitions.

Playwright explicitly supports assertions about page state. [Page assertions](https://playwright.dev/docs/api/class-pageassertions) 

### Structural/semantic

ARIA snapshot / accessibility-tree invariants. 

### Geometric

Read actual bounding rectangles and enforce relations:

- no overlap;
- element inside viewport/container;
- target above/below another target;
- minimum hitbox;
- no clipping.

### Visual

Use screenshot region comparison only where appearance itself is semantic.

Playwright supports deterministic screenshot comparisons, but fixed OS/browser/fonts/assets are necessary to avoid turning antialiasing into a benchmark target. 

**Equivalent fixes are naturally accepted** because the verifier never examines source diff equality. CSS grid, flexbox, component restructure or another valid fix can all pass if observable semantics are correct.

---

# Shortcut/leak audit

Major risks:

1. source code alone exposes the mutation;
2. visible tests specify the solution;
3. screenshot includes obvious red annotations;
4. mutation appears as suspicious `/* BUG */` or recently changed line;
5. solver simply restores a known git diff;
6. screenshot pixel test forces exact implementation rather than outcome.

Mitigations:

- no baseline/golden repository or git history;
- mutation is semantically plausible code;
- multiple plausible suspect components;
- opaque fixture identifiers;
- hidden test matrix;
- geometry/behavior tests instead of exact CSS;
- no golden screenshot supplied to solver;
- use screenshot merely as evidence of actual failure;
- automatically run unimodal shortcut baselines and discard code-only-trivial examples.

---

# Scalability

There is **adjacent evidence** that GUI defect data can be generated automatically: Nighthawk introduced heuristic generation of labeled buggy screenshots to avoid manual labeling. [Nighthawk](https://arxiv.org/abs/2205.13945) 

But that does **not prove** this exact Type-C web-repair generator will scale.

The proposed generator could apply controlled mutation families to benchmark-owned applications:

- overflow/clipping;
- breakpoint errors;
- z-index/occlusion;
- flex/grid constraints;
- loading-state wiring;
- stale component state;
- failed asset/request paths;
- accessible-label/control regressions.

For every generated mutation:

1. golden app must pass all tests;
2. mutated app must fail the target state;
3. oracle repair must restore all states;
4. NOP must fail;
5. screenshot-only/code-only shortcut checks run;
6. instance is accepted only if the visual modality changes localization success.

Producing 10 instances is technically easy. Producing **10 good Type-C instances** is an empirical claim that should only be made after this filter is run.

---

# Complexity

**Moderate.**

Tooling is standard:

- Node/React/static applications;
- Playwright;
- Docker;
- local fixture server.

No GPU, internet or subjective judge is needed.

### Key risks

- code may make the screenshot unnecessary;
- visible reproduction steps might over-specify the answer;
- CSS bugs can produce too many equivalent states for brittle pixel scoring;
- generated bugs can feel synthetic unless mutation templates are grounded in real UI failure modes.

### Recommendation

**GO / REVISE:** promising, but run the multimodal-ablation study before committing to a task family.

---

# Comparison

Scores are **1–5; higher is better**. For implementation complexity, 5 means *simpler/cheaper to implement*. For shortcut risk, 5 means *lower risk/easier to control*.

| Criterion | AV incident + camera replay | Flood route recovery | UI regression repair |
|---|---:|---:|---:|
| Multimodal necessity | **5** | **5** | 4 |
| Reasoning depth | 4 | **5** | **5** |
| Semantic verifiability | **5** | **5** | **5** |
| Asset feasibility / licensing | **5** | 3.5 | **5** |
| Scalability evidence | **5** | **5** | 4 |
| Implementation complexity | **5** | 4 | 4 |
| Shortcut resistance | 4 | 4 | 3 |
| **Overall** | **33/35** | **31.5/35** | **30/35** |

The important distinction is that the STARSS23 option already has unusually strong support for **all three difficult foundations simultaneously**: genuine paired modalities, measured spatial ground truth, and clearly licensed real-world media.

---

# Strong rejected candidates

## A. Multisensor rotating-machine fault diagnosis

This initially looked like a top-three candidate.

The [University of Ottawa rolling-bearing dataset](https://data.mendeley.com/datasets/y2px5tg92h/5) is **CC BY 4.0** and provides synchronized accelerometer + microphone measurements for 20 bearings across healthy, developing-fault and faulty states, totaling 60 datasets. It also provides 24,000 derived spectrogram images. 

The [KAIST rotating-machine dataset](https://data.mendeley.com/datasets/ztmf3m7h5x/6) is also **CC BY 4.0** and includes vibration, acoustic, temperature and three-phase motor-current signals across normal, bearing faults, misalignment, unbalance and three load conditions. 

**Why it failed:** I found strong evidence that multiple modalities *exist*, but not sufficient evidence that they are **independently necessary on selected instances**. Vibration alone can be extremely diagnostic for bearing/fault datasets. Without a verified cross-modal ablation, adding audio/current risks violating your decorative-modality rule.

There is also an explicit leakage problem: KAIST's documented filename convention includes **load, condition and severity**.  Renaming fixes the leakage, but not the modality-necessity issue.

**Verdict: REVISE**, not bad idea.

---

## B. CARLA emergency/autonomous-driving investigation

[CARLA](https://github.com/carla-simulator/carla) is an open simulator supporting configurable sensors and environments and has Scenario Runner/benchmark tooling. 

This can clearly support camera + LiDAR + structured vehicle-state reasoning with deterministic-ish scenario replay.

**Why rejected:** excessive infrastructure relative to the target benchmark. Unreal/CARLA packaging, simulator synchronization, sensor setup and hardware requirements make it a much larger engineering commitment than a geometry/audio replay or browser runner.

The task would be good research, but **not the most pipeline-ready option**.

---

## C. BEHAVIOR-1K household intervention

BEHAVIOR is extremely strong semantically: its tasks have formal BDDL goal predicates, and current challenge evaluation uses task success/partial predicate satisfaction. The 2026 challenge evaluates 100 full-length tasks with RGB, depth and proprioception. [BEHAVIOR Challenge](https://behavior.stanford.edu/challenge/index.html) 

**Why rejected:** this is almost a complete robotics benchmark platform by itself. It demands OmniGibson, robot policies and heavy simulation rather than a compact offline multimodal Type-C task.

Its own evaluation documentation notes simulator nondeterminism. 

Excellent benchmark; wrong scope.

---

## D. TESS exoplanet/candidate vetting

MAST exposes TESS light curves, target-pixel files, full-frame images and data-validation products. [MAST TESS](https://archive.stsci.edu/missions-and-data/tess) 

That creates a tempting image/time-series/document investigation workflow.

**Why rejected:** disposition/candidate products create serious answer-leakage risks, the visible scientific contract would require significant specialist knowledge, and this research pass did not establish sufficiently explicit redistribution/license terms for all desired TESS products. Publicly downloadable is not the same as benchmark-redistributable.

---

## E. YouTube-based audiovisual event localization

[VGGSound](https://www.robots.ox.ac.uk/~vgg/data/vggsound/) is large and its dataset materials are under CC BY 4.0, but its own license page explicitly says **copyright in the original videos remains with their original owners**. 

AudioSet's strongly labeled metadata is CC BY 4.0, but that does not automatically grant clean redistribution rights for every underlying YouTube video. [AudioSet labels](https://research.google.com/audioset/download_strong.html) 

STARSS23 provides a far cleaner audiovisual option, so accepting this rights complexity would provide no benchmark advantage.

---

# Ranked recommendation

## 1. Pursue now: **Audio-Visual Incident Localization → Camera Tracking Replay**

It has the best balance of all your hard constraints.

Most importantly:

**The multimodality is not invented by the benchmark author.** STARSS23 itself was created for audiovisual localization and provides synchronized observations of the same physical scene. 

**The ground truth is unusually strong.** Event activity is human-annotated and source DOA is human-confirmed from motion-capture tracking. 

**The final consequence is deterministic.** Once the solver outputs a camera schedule, simple geometry says whether the true sound source is in frame.

**Equivalent valid answers are easy to accept.** The verifier scores target coverage rather than matching one canonical trajectory.

**Asset provenance is unusually clean.** STARSS23 is published on Zenodo under MIT. 

**The dataset has genuine scale.** Hundreds of recordings, many rooms, 13 classes and overlapping events provide enough raw diversity that a ≥10-instance family is plausible without handcrafted clue-writing. 

The only important unsupported component is the **PTZ-control transformation**. But unlike adding an arbitrary report-writing stage, that transformation creates a simple, meaningful and replayable operational consequence.

---

## 2. Second: **Flood-Blocked Route Recovery**

Conceptually, this may actually have the **best milestone chain**:

`infer passability → route → choose reconnaissance → revise route → traversal`

It is arguably more consequential than camera tracking.

I rank it second only because I would not approve asset packaging until the exact reuse terms for the SpaceNet8 annotation/reference layer are verified. The imagery license alone is explicitly documented. 

---

## 3. Third: **Cross-Modal UI Regression Repair**

This has the strongest engineering verifier and easiest author-owned asset story.

Its weakness is benchmark validity rather than tooling: **it is dangerously easy to create instances where the source code makes the screenshot unnecessary**.

If an automated generation + unimodal-ablation system solves that, this could ultimately become the most scalable of all three.

---

# First 3 validation questions before authoring the #1 idea

### 1. Does genuine multimodal necessity survive ablation?

Build an automatic candidate-selector, then test selected clips with:

- audio only;
- video only;
- audio + video.

Do not approve the family unless there are ≥10 candidate segments where each unimodal route loses materially while cross-modal reasoning succeeds.

This is the single most important validation.

### 2. Does STARSS geometry support a fair deterministic camera replay?

For candidate segments, verify temporal synchronization and map hidden `(azimuth, elevation)` into panorama coordinates.

Check whether:

- source position is visually meaningful;
- annotation lag is small enough;
- occluded/off-screen-but-audible intervals can be identified;
- a fixed FOV/slew model produces stable scores.

If hidden DOA and observable video position disagree often, the PTZ consequence should be redesigned rather than patched with tolerances.

### 3. Can ≥10 difficult instances be selected automatically?

Define the generator before authoring the task:

`polyphony + target duration + movement + visual ambiguity + valid synchronization + unimodal-ablation failure`

Then run it across STARSS23.

The project should proceed only if that filter yields a comfortably larger pool than ten—ideally **20–30+ candidates**—so the final family does not depend on hand-selecting clever scenes.

---

## Bottom line

I would take **STARSS23 audiovisual incident localization + constrained camera replay** into a validation spike first.

It most cleanly satisfies your benchmark contract:

> **real multimodal evidence → dependent state → consequential action → deterministic replay**

rather than:

> multimodal files → diagnosis → report.

**Flood-route recovery** is the strongest second direction and may overtake it if annotation redistribution is confirmed. **UI regression repair** is a strong third family, but it should not enter implementation until screenshot/code ablations prove that its multimodality is causal rather than cosmetic.