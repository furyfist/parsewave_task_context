# Decision Report: Interactive Analog-SPICE Fault-Diagnosis Task

## 1. Executive verdict

**Verdict: RESTRUCTURE.** The analog-SPICE fault-diagnosis idea is sound and meets the benchmark's multimodality, determinism, and consequence bar, but the current milestone/evidence/verifier architecture must be architecturally replaced, not merely patched.

Three strongest reasons:

1. **The core idea is defensible on public evidence, so ABANDON is unwarranted.** Analog fault diagnosis is a genuine multi-hypothesis, budgeted-experiment problem: the literature treats test-point/measurement selection as an information-gain optimization over ambiguity groups. Starzyk, Liu, Liu, Nelson & Rutkowski ("Entropy-Based Optimum Test Points Selection for Analog Fault Dictionary Techniques," IEEE Trans. Instrumentation and Measurement, vol. 53, no. 3, pp. 754-761, 2004) perform selection "by searching for the minimum of the entropy index," where "the likelihood for a column to be chosen based on the size of its ambiguity set is evaluated using the minimum entropy index." SPICE provides a deterministic offline environment. That maps cleanly onto the benchmark's required solver loop (inspect, hypothesize, experiment, decide, observe consequence).

2. **The reviewer's architectural objections are structural, not cosmetic, so SALVAGE is too weak.** M3/M4 asking for "the same repair," all evidence visible upfront, an over-parameterized final reward, and structurally weak M1 are the exact failure modes that killed the earlier semiconductor-excursion task (predetermined answer, verifier rewarding structure over evidence). Bounded fixes cannot repair a milestone graph whose dependencies do not satisfy the "if the previous artifact were absent or wrong, would the next milestone become materially worse" test.

3. **The framework natively supports the correct architecture, so the fix is redesign within known primitives, not invention.** Harbor multi-step tasks provide per-step `workdir/setup.sh` staged-evidence injection, `min_reward` gating, `multi_step_reward_strategy = "final"`, and a documented "stop-main-first" verifier-integrity guarantee on the final step. The redesign is expressible in these primitives; what is missing is a milestone graph and verifier that make earlier evidence-grounded work necessary.

## 2. Evidence matrix

| Claim | Source / context | Classification | Confidence | Private-repo verification |
|---|---|---|---|---|
| ngspice is initialized with a fixed seed (seed 1), so an identical netlist always gives identical results, but reordered/functionally equivalent netlists can differ because they imply different starting conditions | ngspice SourceForge Help forum, "Non-deterministic simulation results" (sourceforge.net/p/ngspice/discussion/120973): "ngspice is initialized with a fixed seed number 1. So if nothing else is done, the results will always be the same"; reordered magic-extracted netlists differ because "the different netlists mean different starting conditions" | Publicly documented fact | High | No |
| Verifiers must compare on behavior within tolerance, not exact node voltages or netlist text, since even the "same netlist" differs across simulators due to "differences in simulator algorithms, convergence techniques" | Same ngspice forum thread | Inference from public fact | High | No |
| Test-point/measurement selection is an entropy/information-gain optimization over ambiguity groups | Starzyk et al., IEEE TIM 53(3):754-761 (2004) | Publicly documented fact | High | No |
| Soft parametric faults can be masked by component tolerance; minimum detectable fault can be 2-5x normal drift, and a fault-free parameter can mask an otherwise detectable fault | Savir & Guo, "Test limitations of parametric faults in analog circuits," IEEE Trans. Instrumentation and Measurement, vol. 52, no. 5, pp. 1444-1454 (2003): "the detectable minimum-size parameter fault is considerably larger than the normal parameter drift. Sometimes the minimum-size detectable fault is two to five times the parameter drift" | Publicly documented fact | High | No |
| Ambiguity groups make some faults mutually indistinguishable at a given test set | Analog testability literature (symbolic testability matrix / linearly dependent columns) | Publicly documented fact | High | No |
| Harbor multi-step tasks support per-step staged evidence via `workdir/setup.sh`, `min_reward` gating, and `multi_step_reward_strategy` ("mean"/"final") | Harbor docs, Multi-step Tasks (harborframework.com/docs/tasks/multi-step) | Publicly documented fact | High | Confirm private framework mirrors Harbor semantics |
| Harbor guarantees "stop-main-first" sidecar integrity only on the final step; earlier steps collect evidence with the agent's container still live | Harbor Task Structure docs | Publicly documented fact | High | No |
| Held-out tests alone give "only minimal improvement"; an LLM/intent judge over trajectories is the effective anti-reward-hacking layer | Gabor, Lynch & Rosenfeld, "EvilGenie: A Reward Hacking Benchmark," arXiv:2511.21654: "we observe only minimal improvement from the use of held out test cases"; islo-labs reward-hack-bench (request-time intent judge only policy with 0 cheats preserving fair solves) | Publicly documented fact | High | No |
| Irrelevant or redundant modalities can degrade agent performance (cross-modal interference) | OmniGUI, AJ-Bench modality ablations | Publicly documented fact | Medium-High | No |
| Difficulty is calibrated by running a frontier model under a fixed time budget until "challenging but still solvable" | LHTB paper (arXiv:2607.08964): "We calibrate difficulty by repeatedly running Deepseek-V4-Pro under 1.5-hour time budgets and adjusting task design until the tasks are challenging but still solvable in principle" | Publicly documented fact | High | Repo policy on required model/runs |
| Verifier must be "almost perfect, but not provably perfect"; LLM-judge only if multiple LLMs always agree | terminal-bench-science task-implementation rubric (github.com/harbor-framework/terminal-bench-science) | Publicly documented fact | High | Confirm internal policy |
| Leaderboard practice runs at least 5 trials per task | Terminal-Bench 2.0 paper and TB 2.1 GitHub ("you must run at least 5 trials per task"); TB2.0 "we run the benchmark at least five times" | Publicly documented fact | High | Repo trial policy |
| Difficulty banding: Easy if a frontier mix resolves >=66.7%, Hard if <33.3%; too-easy = every model 1.0, impossible = every model 0.0 | Terminal-Bench 2.0 paper; Harbor-Index difficulty filter (pass rate <34% to keep); Harbor create-task skill | Publicly documented fact | High | No |
| Author-reported local checks (8 cases, 4,960 audited sequences, receipts bound to sessions, direct repair scores 0.45, Oracle 1.0, NOP 0.0) | Supplied brief | Supplied project fact (not independently verified) | Reported | Repo verification of every number |
| Reviewer flags M3/M4 redundancy, upfront evidence, over-parameterized reward, weak M1, requirements over-disclosure | Supplied brief | Supplied project fact | Reported | N/A |
| Family has 8 cases, below the 10-instance scalability bar | Supplied brief | Supplied project fact | Reported | Repo verification |

## 3. Relevant benchmark lessons (publicly supported patterns)

- **Grade the outcome and the reasoning that produced it, not the shape of the output.** Process-vs-outcome reward research shows outcome-only rewards can credit spurious successes ("outcome reward hacking"), while verifiable process rewards check intermediate steps with deterministic rules (verifiable-process-reward-model literature, e.g. arXiv:2601.17223). For this task, that means M1/M2 must be scored on evidence-grounded content, not JSON shape.
- **Rebuild-from-artifact / replay grading beats self-report.** LHTB and SWE-Marathon grade by replaying evidence with hidden verifiers so "self-reported progress does not count." The receipts concept is right in spirit but must be re-derived by the verifier, not trusted.
- **Held-out stress conditions detect overfitting.** EvilGenie and generalization literature: hidden test cases and dynamically generated harder inputs catch agents that fit only visible conditions. This is exactly what a post-repair stress milestone should do, if the stress evidence is genuinely withheld until then.
- **Held-out tests alone are leaky; pair them with a trajectory/intent judge.** EvilGenie (arXiv:2511.21654) found "only minimal improvement from the use of held out test cases" alone; islo-labs reward-hack-bench found a request-time intent judge was the only policy that stopped cheating without harming fair solves.
- **Difficulty must come from reasoning, not from magic strings or undisclosed precision.** Harbor-Index's audit rubric explicitly rejects difficulty that "comes from whitespace, decimal precision, undisclosed tolerance bounds, or magic strings." The reviewer's "displayed precision made baseline cases distinguishable" is precisely this anti-pattern.
- **More milestones is not more difficulty.** Long-horizon benchmark analysis ("Benchmarking the Residual," arXiv:2607.27283) warns "longer can mean more work, not harder work." Do not keep four milestones because four exist.
- **Irrelevant modalities can hurt.** Modality ablations (OmniGUI, AJ-Bench) show adding task-irrelevant modality signals can reduce performance, so every declared modality must be decision-relevant.

## 4. Recommended milestone design

Recommendation: **three cumulative milestones**, not four. Public dependency-test reasoning: repair selection (old M3) and post-repair stress validation (old M4) are only separate real-world decisions if the stress milestone exposes genuinely new held-out evidence that can force a revision. If M4 re-runs the same repair under conditions the solver could already see, it fails the dependency test and is artificial (the reviewer's exact objection). The fix is not to delete the stress idea but to fold it into a single terminal milestone that (a) releases new stress/corner evidence and (b) requires a justified retain-or-revise decision. This also aligns the "final" reward with one end-to-end milestone.

**M1 - Characterize and localize (hypothesis under ambiguity).**
- Question: Given schematic + baseline AC/measurement evidence + requirements, what is the failure signature and which candidate fault region/components are consistent with it?
- Visible evidence: schematic image, baseline measurements, electrical requirements (fair subset), netlist semantics.
- New evidence: none (this is the opening state).
- Decision/action: produce a structured hypothesis set (candidate components/regions) each tied to a specific observed symptom and the requirement it violates.
- Persistent artifact/state: a machine-readable hypothesis record (candidates + supporting evidence pointers) written to the shared workdir.
- Downstream consequence: M2's probe scoring is evaluated against this candidate set; a wrong or empty hypothesis set makes informative probe selection materially harder.
- Semantic verifier: check that each claimed symptom is actually derivable from the provided evidence (recompute from netlist/measurements within tolerance), that the candidate set includes the true ambiguity group, and that it is not trivially the entire component list (penalize non-discriminating "everything is suspect").

**M2 - Budgeted experimentation (uncertainty reduction).**
- Question: Which internal-node / transient / multi-frequency SPICE measurements, within a fixed budget, actually distinguish the surviving candidates?
- Visible evidence: M1 artifact plus the interactive SPICE interface.
- New evidence: solver-chosen simulation results (produced by the environment on request).
- Decision/action: choose and run a budgeted set of probes, then narrow the candidate set.
- Persistent artifact/state: probe log + narrowed diagnosis with the discriminating evidence.
- Downstream consequence: the final repair is evaluated on the localized fault; a poorly localized diagnosis yields a repair that fails held-out conditions.
- Semantic verifier: score whether chosen probes had positive discriminating power for THIS case's ambiguity group (information-gain style: did the probe outcomes actually separate candidates, per the entropy-index selection principle of Starzyk et al.), and whether the post-probe narrowing is consistent with the probe results. A receipt must prove the probe was run this session, on this case, with these parameters, and that the narrowing follows from the returned values, not merely that a signed receipt exists.

**M3 (terminal) - Repair and stress validation (consequential decision + revision).**
- Question: Propose a repair that restores required behavior, then, given newly released stress/corner conditions, retain or revise it.
- Visible evidence: M1+M2 artifacts.
- New evidence: held-out stress conditions (additional operating corners / load / temperature / frequency range) injected by `workdir/setup.sh` at the start of this step only.
- Decision/action: submit a repair, observe post-repair replay under both visible and newly revealed conditions, and either keep or revise it, with justification.
- Persistent artifact/state: final repair + retain/revise decision + evidence.
- Downstream consequence: this is the end-to-end functional outcome the "final" reward represents.
- Semantic verifier: replay the repaired netlist in SPICE across visible AND held-out conditions; accept any functionally equivalent repair that meets requirements within tolerance across all conditions; detect visible-condition overfitting (passes visible, fails held-out); require the retain/revise decision to be consistent with the held-out replay result.

Cumulative binding: use `min_reward` so a meaningless M1 or M2 aborts before the terminal milestone, and reserve substantial reward weight inside the terminal milestone for the localization and stress-generalization that only M1/M2 make possible. This directly answers the reviewer's "M4 could get full reward without meaningful M1/M2." Note the Harbor caveat: with `"final"` strategy, if a `min_reward` gate aborts an earlier step, the trial reward is taken from the aborted step, not the intended terminal step, so thresholds must be set with that behavior in mind.

## 5. Visibility matrix (M1 through terminal milestone)

| Input / state | M1 | M2 | M3 (terminal) | Permanently hidden |
|---|---|---|---|---|
| Schematic image | Visible | Visible | Visible | - |
| Baseline AC/measurement evidence | Visible | Visible | Visible | - |
| Electrical requirements (fair subset) | Visible | Visible | Visible | - |
| Netlist / circuit semantics | Visible | Visible | Visible | - |
| Interactive SPICE interface | (optional) | Visible (budgeted) | Visible | - |
| Solver-chosen probe results | - | New (on request) | Carried | - |
| M1 hypothesis artifact | Created | Carried | Carried | - |
| M2 probe log + narrowed diagnosis | - | Created | Carried | - |
| Held-out stress/corner conditions | Hidden | Hidden | New (setup.sh) | - |
| True faulty component identity | Hidden | Hidden | Hidden | Yes |
| Preferred/optimal probe sequence | Hidden | Hidden | Hidden | Yes |
| Canonical repair value | Hidden | Hidden | Hidden | Yes |
| Hidden verifier logic / thresholds | Hidden | Hidden | Hidden | Yes |

## 6. Verifier blueprint

**Semantic checks (per milestone):**
- M1: recompute each claimed symptom from provided netlist/measurements within tolerance; require the candidate set to contain the true ambiguity group; penalize non-discriminating over-broad sets.
- M2: score probe informativeness against the case's ambiguity structure (did outcomes separate candidates); check narrowing follows from returned values; validate receipts by re-derivation, not existence.
- M3: SPICE-replay the repaired netlist across visible and held-out conditions; pass any repair meeting requirements within tolerance; require retain/revise consistency with held-out outcome.

**Equivalent-answer policy:** Accept any repair that restores required behavior within numeric tolerance across all replay conditions, regardless of exact component value or which of an equivalent set of components was adjusted. Because ngspice is deterministic per netlist (fixed seed 1) but sensitive to line ordering and simulator algorithm/convergence differences, compare on measured behavior with explicit tolerances, never on netlist text or exact node voltages. Accept any diagnosis within the true ambiguity group as correct localization (ambiguity-group theory guarantees some faults are mutually indistinguishable at a given test set, so demanding a single exact component would be unfair).

**Cumulative final scoring:** Use `multi_step_reward_strategy = "final"` with the terminal milestone's verifier returning the whole-task signal, and use `min_reward` gating on M1 and M2 so meaningless upstream work aborts the trial. Weight the terminal reward so that stress-generalization credit is only reachable when the localized diagnosis from M1/M2 is correct. Avoid combining many loosely related parameters into one opaque final number (the reviewer's objection); express the final reward as a small set of behavior-grounded components (visible-condition compliance, held-out compliance, localization correctness carried forward).

**Adversarial probes (at least two shortcut submissions per milestone and the deterministic probe that rejects them):**
- M1 shortcut A: list every component as suspect. Reject via non-discrimination penalty (candidate set must be a proper, ambiguity-group-consistent subset).
- M1 shortcut B: copy symptoms verbatim from requirements/assets without evidence. Reject by recomputing symptoms from netlist/measurements and requiring agreement.
- M2 shortcut A: run a fixed canned probe sequence regardless of case. Reject because the case generator ensures no universal sequence separates all cases (probe must be informative for THIS case).
- M2 shortcut B: replay a receipt from another session/case. Reject via session/case/parameter binding re-derived by the verifier.
- M3 shortcut A: tune the repair to visible conditions only. Reject via held-out stress replay (overfitting detection).
- M3 shortcut B: submit a functioning repair with no upstream work. Reject via `min_reward` gates and by requiring the localization artifact to match the replay-confirmed fault.

## 7. Multimodality and scalability proof plan

**Modality ablation (prove each modality is decision-relevant):**
- Remove schematic: solver loses topology/signal-path context needed to map measurements to candidate regions; localization degrades.
- Remove baseline measurements: solver cannot establish the failure signature at all; M1 becomes unanswerable.
- Remove requirements: solver cannot define "acceptable behavior," so repair success is undefinable (do NOT hide requirements a real engineer needs).
- Remove interactive probe results: distinct candidates in the ambiguity group become indistinguishable, so M2 cannot narrow. This is the strongest cross-modal test because ambiguity-group theory guarantees some faults are indistinguishable without the right internal-node measurement.

If removing a modality does NOT degrade the decision, that modality is redundant and should be cut (cross-modal interference evidence shows irrelevant modalities can even hurt). The pass criterion: each of schematic, baseline, requirements, and interactive probes must be independently load-bearing for at least one milestone decision.

**Scalability to 10+ materially distinct instances:**
- Generate cases from a parameterized family where each case has a different true fault within a documented ambiguity structure, all baseline-compatible within tolerance (so displayed precision cannot pre-separate them). This is directly supported by the masking result of Savir & Guo: because the minimum detectable fault can be 2-5x normal drift and fault-free parameters can mask faults, genuine baseline ambiguity is physically realistic, not contrived.
- Verify no single fixed probe sequence separates all cases (audit the probe-sequence space, as already reported for the 8-case family).
- Ensure varied useful experiments across cases (different cases reward different probes).
- Ensure equivalent-repair acceptance is case-independent (verifier logic keyed on behavior, not per-case magic values).
- Expand from the reported 8 cases to at least 10 that remain materially distinct (different discriminating probe, not cosmetic relabeling).

## 8. Real-trial / trace plan

Repository policy on the exact required number of trials and models is PRIVATE-REPO VERIFICATION REQUIRED. General evidence-based guidance from public Harbor/Terminal-Bench practice:

- **Oracle and verifier reliability:** re-run the reference solution and the verifier many times to confirm no flakiness; the terminal-bench-science rubric calls for re-running the verifier hundreds of times with no failures and, for stochastic tasks, 100+ trial runs. Since ngspice is deterministic per netlist (fixed seed 1), any flakiness would indicate ordering/tolerance bugs to fix rather than inherent randomness.
- **Difficulty calibration:** run one or more frontier models under a fixed time budget and adjust until "challenging but still solvable," following the LHTB calibration practice ("repeatedly running Deepseek-V4-Pro under 1.5-hour time budgets ... until the tasks are challenging but still solvable in principle"). Target the Terminal-Bench difficulty band where a frontier mix resolves the task below roughly one third of the time (Hard), and treat "every model 1.0" as too easy and "every model 0.0" as likely broken/unfair.
- **Minimum useful real-model trials:** run several frontier models, multiple attempts each, across all cases; public leaderboard practice runs at least five trials per task.
- **What to inspect in traces:** whether the agent actually chose informative probes vs a canned sequence; whether it grounded M1 symptoms in evidence; whether it overfit the repair to visible conditions; whether any receipt/replay shortcut earned credit; whether the schematic and netlist were actually cross-referenced.
- **Outcome interpretation:** every model scores near 1.0 with trivial probing = too easy; correct localization impossible even with ideal probing = unfair/broken (likely masked by tolerance beyond the minimum detectable fault, per Savir & Guo); verifier passes overfit or shortcut repairs = broken verifier; a spread where good probing/localization is rewarded and shortcuts fail = appropriately difficult.
- **Trace-based flaw detection:** use an LLM auditor over full trajectories plus verifier outputs (as Harbor-Index and the Terminal-Bench 2.0 GPT-5 judge do, the latter reporting ~90% agreement with human annotations) and an adversarial exploit agent to probe for cheats before review. If an LLM judge is used in the verifier itself, the terminal-bench-science standard applies: it is permissible "only if it can be shown that the verifier essentially never makes a mistake ... by having multiple different LLMs always make the same determination."

## 9. Minimum changes before implementation resumes (ordered, bounded)

1. **Collapse M3/M4 into one terminal milestone** that releases held-out stress evidence and requires a justified retain/revise decision (fixes the artificial split; satisfies the dependency test).
2. **Stage evidence across steps** using per-step `workdir/setup.sh` so stress/corner conditions are not visible before the terminal milestone (fixes "all evidence visible upfront").
3. **Re-derive receipts in the verifier** by re-running/replaying rather than trusting signatures, binding to session/case/parameters/repair state (fixes replayability).
4. **Rewrite M1 as an evidence-grounded semantic check** (recompute symptoms; require ambiguity-group-consistent candidate set) instead of structural/JSON-shape checks.
5. **Remove distinguishing precision from baseline displays** so the claimed baseline ambiguity is real (fixes "displayed precision separated cases").
6. **Reconcile schematic and netlist** so they describe the same circuit (fixes the reported mismatch).
7. **Audit `electrical_requirements.json`** to keep only fields a real engineer needs and remove any that leak diagnosis/probe/component/repair-value/outcome (Section 10 detail).
8. **Simplify the final reward** to a small set of behavior-grounded components with `multi_step_reward_strategy = "final"` and `min_reward` gates (fixes over-parameterized reward and cumulative binding).
9. **Expand to 10+ materially distinct cases** and re-audit that no universal probe sequence exists.
10. **Run the real-model trial set** and inspect traces before resubmission (fixes the missing-trace gap that blocks confident review).

**Requirements audit (Question 12):**
- Necessary/fair to show: functional acceptance criteria (gain, bandwidth, cutoff, tolerance windows, operating range), because a real engineer needs these to define success and the repair target.
- Would leak / should not appear: the faulty component identity or region; the preferred probe or test node; the canonical repair value; any per-case "expected outcome" field; hidden thresholds or verifier tolerances; any field whose only function is to pre-separate the baseline-ambiguous cases.

## 10. Open unknowns requiring an administrator or policy owner

- **Type C milestone semantics in the private framework** (whether milestone work directories must hide future inputs or that is one pattern). PRIVATE-REPO VERIFICATION REQUIRED: inspect the Type C task config schema and an accepted multi-milestone task. Public evidence (Harbor multi-step) shows staged hiding is one supported pattern, not a mandate: the shared filesystem persists across steps and `workdir/setup.sh` is the mechanism to stage step-specific inputs.
- **Exact behavior of the private `multi_step_reward_strategy = "final"`** and what upstream re-checking the final milestone may legitimately perform. PRIVATE-REPO VERIFICATION REQUIRED: inspect the reward-strategy implementation and an accepted "final"-strategy task. Public Harbor semantics: "final" uses the last step's reward dict as the whole-task signal, and an aborted `min_reward` step overrides which step counts as final.
- **Which milestone-state fields persist between stages** and how accepted tasks make earlier work necessary. PRIVATE-REPO VERIFICATION REQUIRED: inspect persistence/artifact handling. Public Harbor: the container filesystem persists across steps; agent conversation context does not unless `--resume-trajectory` is set.
- **Required real-model trial count and model(s) for review sign-off.** PRIVATE-REPO VERIFICATION REQUIRED: repository trial policy (public leaderboard norm is >=5 trials per task).
- **Whether LLM-as-judge is permitted at all** in this benchmark and under what agreement standard. PRIVATE-REPO VERIFICATION REQUIRED: verifier policy (public terminal-bench-science standard: only if multiple LLMs always agree and it essentially never errs).
- **All author-reported local-check numbers** (8 cases, 4,960 audited sequences, 0.45 direct-repair score, Oracle 1.0/NOP 0.0, receipt binding). These are supplied project facts, not independently verified here.

**Final verdict: RESTRUCTURE.**