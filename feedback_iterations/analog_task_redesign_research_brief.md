# Research Brief: Decide the Correct Redesign of the Interactive Analog-SPICE Task

## Purpose

Research multimodal agent-benchmark design, interactive diagnostic evaluation, and the supplied Type C context deeply enough to decide whether the current analog-circuit task should be salvaged, restructured, or abandoned.

This is a **design investigation, not an implementation session**. Do not edit the task, write verifier code, run Harbor, commit, push, or open a PR. Resolve the questions below with primary-source research and the supplied project facts; identify private-repository questions that cannot be verified in the new chat.

## How to use this in a completely new chat

This file is intentionally self-contained. Assume the new research chat has:

- no memory of earlier conversations;
- no access to the private `multimodal-ruby` repository or remote authoring server;
- no access to the current task files unless they are attached separately; and
- internet access for public research.

Research all questions that can be answered from public benchmark literature, official simulator documentation, evaluation research, and the supplied context. For anything that depends on the private Ruby framework or current source code, state the general design recommendation separately from the exact private-repository fact that remains `NOT VERIFIED`. Never invent repository rules, accepted-task behavior, paths, or results.

The researcher should browse deeply, prefer primary sources, cite direct links beside claims, distinguish fact from inference, and return a decision report. No implementation is requested.

## Complete project context

### Benchmark objective

We are authoring tasks for an internal multimodal-agent benchmark. The benchmark is intended to test whether new AI models can complete realistic, long-horizon work across different domains under a consistent offline evaluation pipeline.

A strong task measures whether a solver can:

- inspect complementary evidence across multiple modalities;
- form, test, and revise hypotheses;
- carry useful state across dependent stages;
- make decisions with observable downstream consequences;
- produce artifacts that can be scored semantically and deterministically; and
- resist answer leakage, format imitation, and other shortcuts.

The objective is not to create large collections of impressive-looking files. Difficulty must come from evidence integration, uncertainty, experiment choice, state management, and consequences.

### Authoring pipeline

```text
idea approval
-> task assets/instructions/environment/solution/verifier
-> Oracle, NOP, adversarial, isolation, and build checks
-> real-model trials and trace inspection
-> human review and PR submission
```

This task is between implementation and review: it has extensive author-reported local checks, but the latest human feedback questions the architecture and no successful real-model trace evidence is available here.

### Core terms

| Term | Meaning in this project |
|---|---|
| Solver | The AI agent being evaluated. |
| Modality | A useful form of evidence, such as a schematic image, waveform/table, text specification, audio, or interactive measurement. |
| Solver loop | Inspect evidence, make or update a decision, act on it, observe a consequence, and use that result next. |
| Milestone | A distinct stage that answers a different question and produces state needed later. |
| Type C task | A multi-milestone task with dependent stages and cumulative solver work. Exact private-framework behavior still requires repository verification. |
| Visible contract | Everything the solver must be able to infer from visible instructions, assets, normal domain semantics, and declared constraints. |
| Semantic verifier | A deterministic evaluator of evidence consistency or functional outcome, rather than headings, filenames, exact prose, or file count. |
| Oracle | Bundled reference solution used to prove a full score is achievable. |
| NOP | Empty/no-op solution used to prove meaningless work scores zero. |
| Trace | A real model's execution record, used to inspect behavior, usability, shortcuts, and empirical difficulty. |

### Typical task package

The internal package generally contains:

- task configuration, including milestones and reward strategy;
- solver-visible instructions for each milestone;
- an offline environment and evidence assets;
- an executable Oracle solution;
- deterministic tests/verifier logic; and
- runtime/build configuration.

Mechanical local checks include Oracle, NOP, malformed and adversarial outputs, syntax/configuration checks, hidden-state isolation, and container reproducibility. Real-model trials and traces are a separate empirical validation layer.

### Non-negotiable quality bar

- At least two modalities must be independently decision-relevant and describe the same underlying case from complementary angles.
- Each milestone must answer a different question, require real reasoning/action, persist useful state, and materially affect later work.
- A good versus bad decision must change a measurable downstream outcome.
- Equivalent valid answers or repairs should pass when they satisfy the same behavior.
- Visible assets must not reveal the hidden diagnosis, preferred experiment, or canonical answer.
- Every graded requirement must be fair and inferable to the solver.
- The design should scale to at least 10 materially distinct instances without bespoke clues and verifier logic for every case.

### Accepted pattern used during idea discovery

An accepted bird-identification task was used as a conceptual example. Audio carried bird vocalizations and timing; spectrogram images exposed time-frequency structure; reference material helped discriminate confounders. Milestones progressed from event localization to species decisions and a downstream survey artifact. The lesson was not to copy bird identification, but to preserve complementary modalities, dependent decisions, and semantic matching.

### Earlier failed task and lesson

Before this analog task, a semiconductor-excursion task was built and rejected. Its visible assets disclosed the defect region, likely cause, DOE settings, and containment details. The solver mostly reconstructed predetermined paperwork. The DOE was never executed, the verifier rewarded structure more than evidence, synthetic signals were overly neat, and four milestones were one static analysis stretched into multiple deliverables.

That failure established the central warning for the analog task: an interactive simulator and many files are not enough if the answer is predetermined, milestones are artificial, or the verifier checks output imitation rather than reasoning and consequences.

### Why the analog-SPICE idea was selected

The approved candidate is **Analog Circuit Fault Diagnosis with Interactive SPICE**. It was selected because:

- circuits, schematics, waveforms, requirements, and measurements can form genuine cross-modal evidence;
- SPICE provides a deterministic offline experimental environment;
- diagnostic measurements can be budgeted, making experiment choice consequential;
- proposed repairs can be replayed under visible and held-out conditions;
- functionally equivalent repairs can be accepted by behavior; and
- author-created circuits and generated measurements reduce licensing and privacy risk.

The intended real-world decision is: identify the electrical fault sufficiently well to choose a defensible repair that restores required behavior across operating conditions.

Planned evidence roles are:

- schematic image: topology, signal path, and candidate circuit regions;
- baseline AC measurements: the observed faulty behavior;
- electrical requirements: the visible definition of acceptable behavior;
- netlist/circuit semantics: executable component and node relationships; and
- interactive SPICE results: solver-chosen internal-node or transient evidence that can distinguish otherwise plausible faults.

Research must determine whether these are genuinely separate useful modalities or whether some are redundant representations of the same information.

Current authoring location:

```text
/home/ubuntu/sapphire/authoring/analog-spice-fault-diagnosis/tasks/a17c4e-analog-spice-fault-diagnosis
```

Intended solver loop:

```text
inspect schematic + baseline electrical evidence
-> characterize the failure and form plausible hypotheses
-> choose budgeted SPICE measurements to reduce uncertainty
-> localize the fault and propose a repair
-> evaluate new post-repair evidence and retain or revise the repair
```

### Implementation history

The first implementation used one hidden component drift and two experiments. Independent review rejected it because the verifier effectively hardcoded the component, visible evidence did not establish the claimed failure, a broker response acted like a direct answer, milestones were mostly paperwork, and functional repair credit was unfairly tied to the canonical diagnosis.

A second implementation added multiple passive-component drifts, a case generator, diagnostic probes, signed receipts, held-out electrical replay, and equivalent repairs. Independent review still found fundamental shortcuts:

- a functioning repair could obtain full task reward without meaningful M1/M2 work because the final milestone was not cumulative;
- broker sessions and receipts were replayable across fresh sessions;
- displayed precision made baseline cases distinguishable despite the claimed ambiguity;
- one fixed probe sequence separated all cases;
- the schematic disagreed with the netlist; and
- M1 still checked structure more than evidence-grounded reasoning.

A third redesign was then reported with these local claims:

- eight generated cases are baseline-compatible within documented tolerances;
- 4,960 fixed three-action sequences were audited with no universal sequence;
- two adaptive strategies solve the selected case;
- receipts are bound to fresh sessions, exact requests, results, cases, and repair state;
- modified-request, cross-session, duplicate, and cross-repair replays lose credit or are rejected;
- direct functioning repair without M1/M2 scores only 0.45;
- schematic/netlist consistency and hidden-state scans pass;
- Oracle scores 1.0 on M1-M4 and NOP scores 0.0; and
- syntax, configuration, pinned SPICE build, and cleanup checks pass.

These are **author-reported local validation claims**, not independent proof of benchmark quality. The reported family also contains eight cases, below the intended 10-instance scalability demonstration. No successful real-model trace evidence has been supplied in this context.

### Latest human-review feedback

Despite the technical redesign, the human reviewer raised architectural concerns:

- M3 asks for a repair and M4 appears to ask for the same repair under conditions, making the split artificial.
- All evidence is visible upfront, whereas milestone work directories should support staged evidence availability.
- Final reward logic combines too many parameters instead of being cleanly represented by the final milestone.
- M1 hypothesis testing and M3/M4 repair testing still look hardcoded or structurally weak.
- `electrical_requirements.json` may disclose too much.
- Missing traces prevent confident assessment of actual solver behavior.
- The package may require substantial refinement or a full revamp before it is scalable and fair.

The reviewer did **not** reject the analog-diagnosis idea itself. The present decision is whether the implementation architecture is salvageable.

### Decision this research must enable

After the research, we must be able to choose one of three paths:

- retain the current architecture and make bounded fixes;
- keep the analog idea but replace the milestone/evidence/verifier architecture; or
- abandon this implementation if it cannot become fair, consequential, multimodal, and scalable without contrivance.

## Evidence hierarchy and access limits

Use available evidence in this order:

1. Files explicitly attached in the new chat, including this brief.
2. Public primary sources: benchmark papers/framework documentation, official SPICE/ngspice documentation, circuit-testing references, and original evaluation research.
3. Credible secondary synthesis only where primary sources do not answer the question.
4. The implementation and review history reported in this brief, clearly labelled as supplied context rather than independently verified source evidence.

The private repository would ultimately be authoritative for Ruby-specific rules, but the new chat does not have it. Do not fabricate comparisons with accepted Ruby tasks. Where a conclusion depends on private code or policy, provide:

- the best evidence-backed general recommendation;
- status `PRIVATE-REPO VERIFICATION REQUIRED`; and
- the exact file, behavior, or accepted-task comparison that should later be inspected in Codex.

Label important conclusions as **publicly documented fact**, **supplied project fact**, **inference**, **recommendation**, or **not verified**. Cite direct public sources beside all externally researched claims.

## Questions that must be answered

### A. Type C framework contract

1. What is the proper role of milestone work directories? Must each milestone hide future inputs, or is that one possible design pattern? Give the strongest public design evidence, then identify the exact private-framework behavior and accepted examples that later require repository verification.
2. How is task-level reward expected to work with `multi_step_reward_strategy = "final"`? Should M4 directly return a cumulative score, and what upstream work may it legitimately re-check?
3. Which properties of milestone state persist between stages, and how do accepted tasks make earlier work materially necessary later?

### B. Correct milestone architecture

4. Are repair selection and post-repair stress validation genuinely separate real-world decisions here? State exactly what new evidence, decision, action, and possible revision makes M4 independent from M3.
5. Compare the strongest three-milestone and four-milestone designs for this task. Apply this dependency test to every transition:

```text
If the previous milestone artifact were absent or wrong,
would the next milestone become materially worse or require real corrective work?
```

6. Recommend one architecture. Do not preserve four milestones merely because four were implemented already.

### C. Semantic verification

7. How can M1 deterministically score evidence-grounded symptoms and plausible hypotheses rather than JSON shape, exact prose, or a leaked canonical component?
8. How can M2 score whether chosen experiments were relevant and whether their actual results support candidate reduction/localization? What must a receipt prove beyond existence and signature validity?
9. How should repair quality be scored by electrical behavior while accepting functionally equivalent repairs?
10. How should the final milestone expose or evaluate genuinely new stress evidence, detect visible-condition overfitting, and require a justified retain/revise decision?
11. For each milestone, identify at least two plausible shortcut submissions and the deterministic probe that should reject them.

### D. Visibility, fairness, and multimodality

12. Audit `electrical_requirements.json` conceptually: which specification fields are necessary for a fair visible contract, and which kinds of fields would leak the diagnosis, useful probe, component, repair value, or hidden outcome? Do not recommend hiding requirements that a real engineer needs to determine success.
13. Define the exact evidence-release matrix: what is visible at M1, newly available at each later milestone, and permanently hidden.
14. Prove the role of each modality through ablations. What decision becomes materially weaker if the schematic, baseline measurements, requirements, or interactive probe results are removed individually?

### E. Scalability and real-agent validation

15. What evidence is sufficient to claim a scalable family of at least 10 materially distinct cases? Cover baseline ambiguity, varied useful experiments, equivalent repairs, case-independent verifier logic, and prevention of one universal fixed strategy.
16. What real-model trial set and trace observations are needed before review? Specify the minimum useful runs, what behavior to inspect, and which outcomes mean too easy, unfair, broken, or appropriately difficult. Verify current repository policy before asserting a required number or model.
17. Based on all evidence, choose exactly one verdict:

- **SALVAGE**: current architecture is fundamentally sound and needs bounded fixes;
- **RESTRUCTURE**: the analog idea is sound, but milestones/evidence/verifier need architectural replacement;
- **ABANDON**: the task cannot meet the benchmark requirements without losing its core idea.

## Required output

Return one focused report with:

1. **Executive verdict**: SALVAGE, RESTRUCTURE, or ABANDON, with the three strongest reasons.
2. **Evidence matrix**: concise table of claim, source/link or supplied context, classification, confidence, and whether private-repository verification remains.
3. **Relevant benchmark lessons**: only publicly supported patterns directly relevant to the questions above; do not pretend they are Ruby rules.
4. **Recommended milestone design**: for each milestone, list its question, visible/new evidence, solver decision/action, persistent artifact/state, downstream consequence, and semantic verifier.
5. **Visibility matrix**: M1 through final milestone versus each input/state.
6. **Verifier blueprint**: semantic checks, equivalent-answer policy, cumulative final scoring, and adversarial probes.
7. **Multimodality and scalability proof plan**.
8. **Real-trial/trace plan**.
9. **Minimum changes before implementation resumes**: ordered, bounded, and tied to evidence.
10. **Open unknowns** that require an administrator or policy owner rather than guesswork.

## Research constraints

- Do not produce generic advice detached from cited evidence or the supplied project context.
- Do not use file count, output volume, Oracle/NOP alone, or synthetic neatness as proof of difficulty.
- Do not copy the structure of one public benchmark or example blindly; extract the underlying principle or successful pattern.
- Do not prescribe exact fault identities, probe sequences, repair values, or case-specific answers.
- Do not begin implementation until the milestone, visibility, scoring, and verifier decisions are resolved.
- Do not claim knowledge of private Ruby policies, accepted tasks, or source code that was not attached.
