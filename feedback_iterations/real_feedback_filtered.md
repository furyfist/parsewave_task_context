# Filtered Review Feedback

## Overall assessment

- The analog-circuit idea is stronger than the previous semiconductor task.
- The current implementation is not yet considered scalable or fair.
- It likely needs substantial redesign; some problems may require a broader revamp rather than small verifier patches.

## 1. Milestones are artificial or overlapping

### Reviewer concern

- Milestone 3 asks for a repaired JSON artifact.
- Milestone 4 appears to ask for essentially the same repair under additional conditions.
- This makes M3 and M4 feel like one activity split into two deliverables merely to create more milestones.

### Required design response

- Give M3 and M4 genuinely different decisions and consequences.
- M3 should produce a repair based on the diagnosis.
- M4 should expose new stress evidence that can reveal an inadequate or overfit repair and require an evidence-based keep/revise decision.
- If M4 cannot change the solver's decision or artifact meaningfully, merge or redesign the milestones.

## 2. Milestone work directories do not enforce progressive disclosure

### Reviewer concern

- All task inputs are visible from the beginning.
- A major purpose of milestone-specific work directories is to expose only the inputs available at that stage.
- The current setup therefore weakens the staged investigation and may allow later evidence to shortcut earlier reasoning.

### Required design response

- Define exactly which inputs become available at each milestone.
- Ensure each milestone environment can see only the evidence available up to that point.
- Add an isolation check proving that future milestone inputs and hidden state are unavailable earlier.

## 3. Final scoring is overly complicated

### Reviewer concern

- The task's final score is assembled from multiple parameters instead of being the final milestone's score directly.
- This makes the reward contract harder to understand and may conflict with the expected Type C scoring pattern.

### Required design response

- Use the final milestone as the task-level reward.
- Make the final milestone cumulative: it should verify all required upstream evidence and decisions as well as the final repair outcome.
- Keep its scoring logic explicit enough that a reviewer can explain exactly why an answer received full, partial, or zero credit.

## 4. Verifier checks appear hardcoded or structural

### Reviewer concern

- The testing looks hardcoded, although traces are needed to confirm this fully.
- M1 requests hypotheses, but the reviewer cannot see how their correctness or evidentiary support is tested; merely submitting JSON appears sufficient for some credit.
- M3 and M4 validation are not convincing as proof of a correct repair and robust final decision.

### Required design response

- M1 must evaluate whether each claimed symptom and hypothesis is consistent with actual visible evidence, topology, and requirements, not just JSON shape.
- M2 must evaluate whether diagnostic experiments genuinely discriminate among plausible hypotheses and whether the conclusion follows from the returned measurements.
- M3 must replay the proposed repair and score electrical behavior, while allowing functionally equivalent repairs.
- M4 must test held-out or newly revealed conditions and require a justified retain/revise decision.
- Add adversarial submissions that have valid formatting but unsupported hypotheses, irrelevant experiments, and overfit repairs; they must not receive full credit.

## 5. Visible electrical requirements may reveal too much

### Reviewer concern

- `electrical_requirements.json` may disclose enough information to make the task too easy.

### Required investigation

- Audit the file field by field for diagnostic or repair-answer leakage.
- Preserve requirements that a real engineer would need to determine pass/fail and that the verifier grades against.
- Remove or generalize fields only when they reveal the fault location, preferred experiment, repair value, or hidden outcome rather than merely defining the legitimate specification.
- Confirm difficulty through ablations: requirements alone must not identify the fault or repair.

## 6. Real solver traces are missing

### Reviewer concern

- Without traces, it is difficult to tell whether agents investigate properly, exploit structural shortcuts, or misunderstand the instructions.

### Required design response

- Run representative solver trials before claiming the task is ready.
- Inspect traces for use of multiple modalities, hypothesis formation, experiment selection, repair reasoning, and stress-test revision.
- Use trace findings to identify shortcuts and unclear instructions; do not treat trace generation as only an administrative step.

## 7. Scalability and fairness remain unproven

### Reviewer concern

- The current implementation needs significant refinement, and possibly a complete revamp, before it is convincingly scalable and fair.

### Required design response

- Demonstrate that the same task design works across materially different circuit cases without case-specific verifier logic.
- Show that visible evidence is sufficient for a capable solver but does not directly disclose the answer.
- Show that equivalent valid diagnoses or repairs are accepted while unsupported and overfit solutions fail.
- Validate multiple cases and real-agent behaviors rather than relying only on Oracle and NOP scores.

## Priority order

1. Redesign the milestone boundaries and progressive evidence release.
2. Make the final milestone a clear cumulative semantic verifier.
3. Strengthen M1-M4 checks around evidence, experiment value, electrical behavior, and held-out outcomes.
4. Audit visible requirements for answer leakage without hiding information needed for fair grading.
5. Run real solver traces and use them to test shortcut resistance.
6. Demonstrate multi-case scalability and equivalent-answer fairness.

## What the feedback does not conclude

- It does not reject the underlying analog fault-diagnosis idea.
- It does reject treating the current package as finished based only on local Oracle/NOP and adversarial unit checks.
- The central problem is task architecture and evaluation depth, not file count or formatting.
