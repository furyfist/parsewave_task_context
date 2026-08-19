We are beginning a pre-implementation design and feasibility phase for an approved Type C benchmark idea:

Analog Circuit Fault Diagnosis with Interactive SPICE

Do not implement the final task, create a task directory, commit, push, open a PR, run Harbor, or generate the full asset package in this phase.

The purpose of this phase is to prove that the proposed task will measure genuine multimodal investigation and interactive diagnosis—not paperwork, output imitation, or a predetermined answer.

## Safe workspace

Treat these as read-only references:

- `/home/ubuntu/sapphire/reference/accepted`
- the current `multimodal-ruby` repository and `origin/main`
- historical tasks and accepted PR material

Do not modify protected/reference worktrees.

You may create an isolated planning/prototype directory at:

`/home/ubuntu/sapphire/authoring/analog-spice-task-research`

Write the final dossier to:

`/home/ubuntu/sapphire/authoring/analog-spice-task-research/ANALOG_SPICE_TASK_DESIGN_DOSSIER.md`

Use temporary Docker images/files only for the prototype, and clean disposable outputs after recording the evidence. Do not install packages globally on the review host.

## Phase 1 — Learn current repository and PR conventions

Inspect a small, targeted set of current accepted Type C tasks:

1. Strong tasks with a genuine simulator, replay, experiment broker, or executable outcome.
2. Existing circuit reconstruction tasks, to prove this idea is materially different.
3. Strong multimodal tasks with cumulative, non-overlapping milestones.
4. Current task layout and PR packaging conventions:
   - `task.toml`
   - solver-visible data placement
   - milestone instructions
   - per-step solutions and wrappers
   - shared deterministic verifier
   - hidden references/state
   - output and artifact conventions

Use exact repository-relative paths as evidence. Do not copy task-specific logic.

## Phase 2 — Prove the task mechanism with a small prototype

Use official ngspice documentation and primary license sources. Confirm the exact runtime/license plan rather than assuming all optional ngspice components share one license.

Build only the smallest isolated prototype needed to test these questions:

### A. Hidden-state isolation

Determine whether the solver can interact with a fault-injected circuit through a constrained local broker while remaining unable to read:

- the hidden faulted netlist;
- injected component/parameter values;
- golden repair;
- hidden stimuli;
- verifier references.

Define a safe broker action grammar. It should allow only documented diagnostic actions such as approved stimuli, probe nodes, analyses, or structured repair proposals. It must not permit arbitrary file reads, path traversal, shell execution, arbitrary SPICE directives, or extraction of hidden state.

### B. Genuine multimodality

Prove that at least these modalities contribute complementary information:

- schematic/topology image;
- initial waveform or oscilloscope measurement;
- structured diagnostic observations returned by selected SPICE experiments;
- visible electrical requirements/specifications.

For each modality, state:

1. what signal it contributes;
2. which decision it changes;
3. why another modality cannot replace it.

Do not count a plot rendered from a CSV as an independent modality merely because it is an image.

### C. Ambiguity and information gain

Generate a small but meaningful prototype set covering:

- at least 3 non-trivial circuit topologies;
- several component/value fault types;
- at least 10 total fault instances.

Test whether:

- the initial waveform does not trivially identify the exact fault;
- multiple plausible faults can produce similar initial symptoms;
- a well-chosen probe/stimulus separates those hypotheses;
- a poor experiment provides less information;
- the experiment budget creates a real tradeoff.

Reject trivial instances. Record concrete prototype evidence, not only a proposed design.

### D. Determinism

Run repeated identical ngspice simulations in a pinned environment.

Record:

- exact ngspice/runtime version;
- repeated-run numeric variation;
- proposed tolerances;
- whether pass/fail decisions remain identical;
- any convergence or platform instability.

Do not call the task deterministic until this has been demonstrated.

### E. Repair consequence and equivalent solutions

Determine the safest meaningful repair interface.

The verifier must evaluate restored electrical behavior under visible specifications and hidden held-out operating conditions. It must not require one exact component value, canonical netlist diff, or prose diagnosis when alternative repairs restore valid behavior.

Explain:

- what the solver submits;
- how it is safely applied to the hidden circuit;
- which repairs are permitted;
- how equivalent valid repairs receive credit;
- how hidden sweeps prevent single-condition overfitting or disabling/bypassing the circuit.

## Phase 3 — Lock the complete task contract

Design exactly 3–4 consequential milestones.

For every milestone document:

- the distinct question it answers;
- the new reasoning/action required;
- visible inputs available at that stage;
- cumulative artifact/state produced;
- how the next milestone consumes, validates, or revises it;
- semantic verifier behavior;
- what happens downstream if it is wrong.

Apply this dependency test:

“If this milestone’s artifact were missing or wrong, would later work materially degrade or require real repair?”

Reject or merge any milestone that fails this test. A verifier-only hidden replay is not automatically a solver milestone.

## Required anti-slop audit

Explicitly prevent the failures seen in the previous task:

- No README, filename, metadata, comments, dictionary, logs, or instructions may reveal the injected fault or preferred repair.
- Instructions may define electrical specifications, action budgets, schemas, and allowed operations; they must not disclose the answer, winning probe, component target, or expected experiment transition.
- Do not score report headings, prose presence, row counts, or output resemblance as evidence of correct diagnosis.
- Every important score must derive from actual measurements, broker-issued experiment results, fault localization, or restored circuit behavior.
- Do not add decorative files or modalities.
- Do not create clean, perfectly separated synthetic patterns. Use physically generated responses, realistic tolerances, confounders, and deliberately overlapping initial symptoms.
- Micromanage safety, evidence integrity, broker limits, and electrical outcomes—not the solver’s exact reasoning path or canonical repair.
- Do not label the task “very hard” unless the prototype demonstrates genuine ambiguity, experiment selection, resource tradeoffs, and method composition.

## Visible-contract and verifier map

Create a requirement-to-verifier table containing:

- graded requirement;
- where the solver can see that requirement;
- semantic evidence used to score it;
- tolerance/equivalence rule;
- shortcut or failure it prevents.

Every verifier requirement must be inferable from visible instructions, assets, allowed broker behavior, or normal circuit semantics.

Separate:

- semantic checks;
- structural/safety checks;
- properties that must not be graded.

## Asset and scalability plan

Document:

- which assets are author-created;
- which tools/models are externally licensed;
- exact provenance/license obligations;
- how schematics, measurements, logs, and hidden truth are generated;
- how to create 10+ instances without bespoke clue-writing;
- quality filters that reject trivial, non-multimodal, unstable, or non-identifiable instances;
- estimated marginal effort per additional instance.

Do not use public textbook/vendor circuits or models unless redistribution rights are explicit and verified.

## Validation design

Specify—but do not yet run the full task validation ladder:

- local Oracle expectations;
- NOP expectations;
- controlled bad-output probes;
- broker-security tests;
- modality ablation checks;
- determinism/replay checks;
- equivalent-repair probes;
- likely real-agent trial questions;
- what Oracle 1.0 and NOP 0.0 would and would not prove.

## Required dossier structure

Write `ANALOG_SPICE_TASK_DESIGN_DOSSIER.md` with:

1. Executive Go / Revise / No-Go decision
2. Evidence from comparable accepted tasks
3. Exact distinction from existing circuit tasks
4. Real-world question and solver loop
5. Visible evidence and hidden-state boundary
6. Multimodality and ablation results
7. Prototype circuits/faults and ambiguity results
8. Experiment broker contract and security model
9. Milestone dependency design
10. Solver output contracts
11. Semantic verifier and equivalent-repair design
12. Requirement-to-verifier visible-contract map
13. Shortcut/leakage threat model
14. Asset provenance and licensing
15. Ten-instance generation and quality-filter plan
16. Determinism results
17. Validation and bad-output test plan
18. Remaining blockers
19. Exact implementation handoff specification

Be skeptical. Do not declare Go merely because ngspice runs.

The final decision may be Go only if the prototype demonstrates:

- hidden-state isolation;
- stable deterministic replay;
- at least 10 non-trivial generated instances;
- genuine multimodal necessity;
- ambiguous initial symptoms;
- experiments with differing information value;
- consequential milestone dependency;
- behavior-based semantic verification;
- a credible low-marginal-cost instance generator.

If any of these fail, mark Revise or No-Go and explain precisely why. Stop after producing the dossier and a concise chat summary. Do not begin final task implementation.