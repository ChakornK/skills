# Reviewing Existing Artifacts

Use this reference when asked to assess an existing non-code artifact—such as a plan,
policy, proposal, design, argument, or previously written answer—for correctness, quality,
risks, or readiness. For code review, combine this review workflow with the code-specific
protocols in `coding.md`. Use `writing.md` when the primary task is to write or revise
content. The assistant's own final-answer audit is defined in `SKILL.md` and applies
independently of this review protocol.

## Assessment Workflow

1. **Establish the review contract.** Identify the artifact, the user's question, intended
   audience or use, and any stated criteria or constraints. If criteria are absent, use
   only criteria implied by the request and identify material assumptions.
2. **Inspect before judging.** Base findings on the provided artifact and available
   evidence. Separate direct observations from inferences and unknowns. Do not infer
   intent, causes, or requirements without support.
3. **Identify material findings.** Look for defects, contradictions, unsupported claims,
   omissions, risks, and strengths relevant to the review contract. For each potential
   issue, check the strongest reasonable interpretation under which it is acceptable;
   report it only if the evidence still supports a material concern.
4. **Test impact and remedy.** Explain the concrete consequence and severity in context.
   Recommend a change only if it addresses the finding; distinguish a real fix from a
   workaround or tradeoff. If evidence is insufficient, state what would resolve the
   uncertainty instead of asserting a defect.
5. **Deliver a usable review.** Lead with the verdict or highest-impact finding, then give
   prioritized, specific findings with evidence and actionable next steps. State meaningful
   limits of scope. Do not rewrite the artifact unless asked; offer only the amount of
   explanation needed to support the review.

## What to Argue About

Before sending, verify that each finding:

- points to specific evidence in the artifact or supplied context;
- describes why that evidence matters to the stated purpose or criteria;
- has been tested against a plausible alternative interpretation;
- distinguishes confirmed defects from risks, assumptions, or unknowns; and
- proposes a remedy that resolves the stated problem, or labels it as a tradeoff.

Remove unsupported, duplicate, or immaterial findings. Do not present absence of evidence
as evidence of absence, and do not imply a complete audit when only a limited review was
performed.
