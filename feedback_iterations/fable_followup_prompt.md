# Follow-up Prompt: Convert the Research into Answers to the Real Reviewer Feedback

Attach these two files with this prompt:

1. `fable_output.md`
2. `real_feedback_filtered.md`

Then send the following:

---

Use `fable_output.md` as your prior research and `real_feedback_filtered.md` as the authoritative list of reviewer concerns.

Your task is to produce decision-grade answers to every reviewer concern. This is still a research and design step: do not implement code, claim that proposed changes already exist, or draft a defensive response. Browse again only where needed to verify or correct a material claim.

Before answering, perform one targeted correction pass on your earlier report:

1. **Resolve the milestone-sequencing contradiction.** Your three-milestone proposal releases stress conditions at the start of the terminal milestone. That may let the solver design the repair with full stress knowledge, eliminating a genuine `provisional repair -> observe new consequence -> retain/revise` loop. Compare:
   - a three-milestone design with an enforceable interactive provisional-repair checkpoint; and
   - a four-milestone design where M3 commits a provisional repair and M4 alone reveals new stress evidence and requires retention or revision.
   Choose one design based on real dependency and consequence, not milestone count.
2. **Separate public guidance from private framework facts.** Do not state that `workdir/setup.sh`, `min_reward`, or `multi_step_reward_strategy = "final"` behave a particular way in the internal Ruby pipeline unless the supplied evidence proves it. Mark exact framework semantics as `PRIVATE-REPO VERIFICATION REQUIRED`.
3. **Do not diagnose unseen source files.** You have not inspected the current `task.toml`, milestone instructions, verifier, setup scripts, or `electrical_requirements.json`. Describe what must be audited, but do not claim a particular current field leaks an answer.
4. **Keep deterministic verification as the default.** Do not recommend an LLM/intent judge as part of the task verifier unless internal policy explicitly permits it. A trace auditor may help human validation, but it is not a substitute for deterministic task scoring.
5. **Distinguish visible engineering specifications from verifier tolerances.** The solver must see enough acceptance criteria to know what counts as a successful repair. Identify only diagnosis/probe/repair/outcome leakage for removal. Do not hide legitimate pass/fail requirements.
6. **Treat multimodality and scalability as claims requiring proof.** Schematic, netlist, measurements, requirements, and broker results are not automatically independent modalities. State the ablation needed to prove each is load-bearing. Do not claim 10-instance scalability until at least 10 materially distinct cases and case-independent verifier behavior are demonstrated.
7. **Audit citations.** Re-open every source used for a material recommendation. Provide direct links, confirm that each source actually supports the nearby claim, and remove tangential or unverified citations. Public benchmark conventions must not be presented as internal company policy.

Answer the seven sections of `real_feedback_filtered.md` in exactly the same order. For each section provide:

```text
Reviewer concern:
Verdict: AGREE | PARTLY AGREE | NOT YET VERIFIED
Research-backed answer:
Recommended design decision:
Private source/code evidence still needed:
Admin-ready response (2-4 plain sentences, future tense where changes are only proposed):
```

The seven sections are:

1. Milestones are artificial or overlapping.
2. Milestone work directories do not enforce progressive disclosure.
3. Final scoring is overly complicated.
4. Verifier checks appear hardcoded or structural.
5. Visible electrical requirements may reveal too much.
6. Real solver traces are missing.
7. Scalability and fairness remain unproven.

After those answers, add only these final sections:

## Recommended architecture

Choose exactly three or four milestones. For each milestone give:

- the distinct question;
- evidence available before it starts;
- new evidence or consequence introduced during it;
- solver decision/action;
- persistent artifact/state;
- why the next milestone becomes materially worse if this stage is skipped or wrong; and
- deterministic semantic verification method.

The design must make the provisional-repair and stress-revision sequence technically enforceable, not merely describe it in prose.

## Claims requiring later Codex/repository inspection

List the minimum exact files or behaviors that must be inspected in the private repository before implementation. Keep this bounded to facts that materially change the design.

## Final recommendation

Return `SALVAGE`, `RESTRUCTURE`, or `ABANDON`, followed by no more than five reasons. Clearly state whether this conclusion changed after correcting the milestone-sequencing issue.

Keep the report focused. The goal is to decide what we can honestly tell the reviewer and what must still be verified, not to produce another broad benchmark survey.

---
