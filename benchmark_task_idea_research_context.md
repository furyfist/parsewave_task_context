# Research Context: Pipeline-Ready Multimodal Benchmark Task Ideas

## Purpose

Find strong ideas for offline, multi-step benchmark tasks that can measure real multimodal-agent capability.

The goal is **not** to create a realistic-looking pile of files or a report-writing exercise. The goal is to create a fair, reproducible task in which an agent must make evidence-backed decisions that a deterministic verifier can score.

## What the benchmark is trying to measure

A task should test whether an agent can:

- investigate evidence across multiple modalities;
- retain and revise conclusions across several dependent stages;
- make decisions that affect a meaningful downstream outcome;
- create useful, grounded artifacts;
- avoid shortcuts, answer leakage, and format imitation.

Different task domains provide coverage: a model may be strong in coding but weak in audio, visual inspection, document reasoning, planning, or long-horizon state management. A task suite makes such differences measurable under the same conditions.

## Core vocabulary

| Term | Meaning |
|---|---|
| Solver | The AI agent being evaluated. |
| Evidence | Solver-visible inputs: images, audio, documents, logs, tables, video, etc. |
| Modality | A form of evidence, such as audio, image, text, or structured data. |
| Solver loop | `inspect evidence → decide/update → use result in next step`. |
| Milestone | A distinct stage answering a different question; later stages use earlier work. |
| Consequence | What becomes better or worse when the solver makes a correct or incorrect decision. |
| Verifier | Hidden deterministic tests that evaluate the submitted work. |
| Semantic verification | Evaluating substance/outcomes rather than only file shape or prose headings. |
| Oracle | Bundled deterministic solution; must score full reward. |
| NOP | Deliberately empty/no-op solution; must score zero reward. |
| Trace run | A real agent execution used to assess usability, difficulty, and shortcuts. |

## The idea filter

Answer each item in one or two strong sentences before investing in implementation.

1. **Real-world question** — What decision must the solver make?
2. **Evidence** — Which 2–4 modalities are independently necessary?
3. **Solver loop** — What does the solver inspect, decide, and then do with that decision?
4. **Milestones** — What distinct question does each milestone answer?
5. **Consequence** — What changes when the solver makes a good versus bad decision?
6. **Verifier** — How can the consequence be scored semantically and accept equivalent valid answers?
7. **Shortcut audit** — What visible asset might reveal the answer or permit imitation without investigation?
8. **Difficulty claim** — Why is the task hard beyond output volume?
9. **Visible contract** — Can every graded property be inferred from visible instructions, evidence, or normal artifact semantics?
10. **Feasibility** — Can an offline solver complete it with available tools, time, and resources?
11. **Ground truth** — What legitimate source of truth supports grading: measurable outcome, replay, hidden reference, or semantic matching?
12. **Scalability** — Can the team produce 10 additional high-quality instances without hand-inventing every clue, answer, and verifier rule?
13. **Asset integrity** — Can assets be sourced or created credibly, legally, and with clear provenance?
14. **Adversarial test** — How might a solver fake a plausible answer, and how will the verifier catch it?

## Non-slop requirements

Reject or redesign an idea when any of these are true:

- The workflow is `inspect files → fill forms → write report`.
- Inputs directly reveal the diagnosis, target, factor levels, or final decision.
- Multiple modalities are decorative rather than decision-relevant.
- Milestones are repeated formatting work rather than different analytical decisions.
- The verifier rewards required headings, file counts, or plausible-looking prose without checking evidence/outcomes.
- Difficulty comes mainly from huge input volume, long instructions, or many required files.
- Every instance requires bespoke manual clue writing and bespoke verifier logic.

## Hard requirements: multimodality and milestone design

### Genuine multimodality

Every proposed task **must** require multiple solver-visible files across at least two genuinely useful modalities. Multiple files of the same kind do not qualify by themselves.

The modalities must describe the same underlying situation, object, event, or decision from different useful angles, as in bird identification:

- audio provides the vocal evidence and event timing;
- spectrogram images expose frequency/time structure for fast scanning and visual comparison;
- reference audio/images and confounder material support discrimination between plausible alternatives.

For every modality, the Idea Brief must state:

1. what unique or easier-to-see signal it supplies;
2. which solver decision it affects; and
3. why the task becomes materially weaker if that modality is removed.

Reject an idea if its images, documents, audio, logs, or tables are decorative, duplicate the same obvious answer, or reveal the answer through filenames/metadata. The required relationship is **cross-modal corroboration and complementary evidence**, not simply high file count.

### Consequential, non-overlapping milestones

For a Type C task, use three or four milestones only when each is a genuine stage of work.

Every milestone must:

1. answer a different question from the prior milestone;
2. require a distinct kind of reasoning or action;
3. create a cumulative artifact/state that later milestones must read, validate, revise, or use;
4. materially affect later decisions and final reward; and
5. remain meaningful even before the final deliverable is produced.

A milestone is invalid if it merely changes format, repeats an earlier conclusion, requests a longer report, or exists solely to increase output volume. Later stages may correct earlier work when new evidence or outcomes justify it, but may not simply restate it.

Use this dependency test:

```text
If the previous milestone's artifact were missing or wrong,
would the later milestone become materially worse or require real repair?
```

If the answer is no, the stages are probably artificial subdivisions rather than a long-horizon workflow.

## Strong task patterns

Prefer one of these outcome mechanisms:

- **Semantic reconstruction/classification:** hidden references permit tolerant matching of real predictions (for example, event timing and identity).
- **Replayable artifact:** the solver produces a script, configuration, calibration, or transformation that runs against hidden holdout inputs.
- **Interactive offline experiment:** the solver chooses tests/actions under constraints; a deterministic simulator returns new observations that shape the final decision.
- **Stateful operational workflow:** each stage creates a grounded state that later stages must correct, extend, or use.

An interactive simulator is not required for every task. It is especially important when evaluating a plan, intervention, containment decision, or experiment design; otherwise the task may grade paperwork rather than quality.

## Desired research output

For each candidate idea, produce a short **Idea Brief**:

```text
Title:
Domain and real-world workflow:
Real-world decision:
Solver loop:
Necessary modalities:
Why each modality is independently necessary:
Three-to-four milestone questions:
How each milestone's state is used or revised later:
Outcome / ground truth:
Semantic verifier strategy:
Likely shortcuts and mitigations:
Why it is difficult:
How a family of 10+ instances could be produced:
Key risks or unknowns:
Go / revise / reject recommendation:
```

The desired final result is a small shortlist of ideas that are:

- realistic but self-contained and offline;
- genuinely multimodal;
- difficult because of reasoning and consequential decisions;
- semantically, deterministically verifiable;
- fair from solver-visible evidence;
- scalable into a reliable benchmark family.

## Research boundaries

- Do not start with Dockerfiles, task folders, schemas, or Harbor commands.
- Do not choose an idea merely because its artifacts look impressive.
- Do not require proprietary knowledge or unexposed standards.
- Do not claim an idea is difficult until its shortcut path and verifier mechanism are clear.
- Research may use public examples for inspiration, but a proposed task must have its own visible contract, legal/provenance plan, and deterministic evaluation plan.
