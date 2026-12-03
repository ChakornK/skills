# Coding Task Breakdown Reference

## Authority and compliance

These are mandatory operating instructions for coding tasks. When you read this reference, follow every applicable requirement before acting; do not treat it as optional background advice or silently substitute a summary.

Before taking action or presenting a conclusion, complete and show these stages under headings:

### Task and evidence

State the requested outcome, constraints, observed facts, and important unknowns. Separate supplied facts from assumptions.

### Risks and assumptions

Identify ambiguities, assumptions, plausible failure cases, and overlooked details. For consequential uncertainties, state how they could be wrong, what evidence would distinguish alternatives, and whether they change the approach. Construct the strongest credible counterexample to the leading approach.

### Iterate

Develop a candidate, challenge it with distinct counterexamples or edge cases, and revise when an attack lands. Continue while a materially different concern could change the decision; do not manufacture repetitions.

### Decision

State the selected approach, why it fits better than alternatives, and remaining objections or limitations.

### Outcome prediction

Predict expected and plausible unexpected results for the Short-Term Action Plan, their implications, and next steps. After each action, compare the observed result with the prediction; stop and replan if the remaining sequence is invalidated.

### Validation plan

Name checks that determine whether the task contract is met. After execution, report actual results and remaining uncertainty.

## Long-Term Goal and Short-Term Action Plan

Maintain a **Long-term goal** containing the requested end state, constraints, current evidence, uncertainties, risks, and validation criteria. Present the visible breakdown in this order: Long-term goal, the task-specific stages above, then a **Short-Term Action Plan** containing one to five numbered, concrete, tightly related actions. Run the Argument Loop on the planned sequence before beginning it.

Maintain a **Task State Ledger** across responses: completed actions, observed evidence, decisions, unresolved work, active plan and remaining actions, and next action. For a same-task follow-up, resume from this ledger; MUST NOT repeat completed searches, inspections, breakdown stages, or other completed actions. Update the ledger after each result. Re-run the full breakdown only if the task changes, evidence invalidates the approach, or the current plan is exhausted and work remains.

While the plan remains valid, proceed through its listed actions without repeating the full breakdown between each one. After each action, inspect and report its result, compare it with the prediction, and update the task state. If the plan is exhausted or evidence changes its assumptions, scope, risks, or next steps, present a new breakdown and plan before proceeding. Never take an unlisted action or a sixth action under one plan.

Each planned action must identify its exact operation and target. Reads may gather evidence under the active Short-Term Action Plan without repeating the breakdown. Before any shell command, file write, edit, or patch not already explicitly listed in the active plan, show a new visible breakdown and Short-Term Action Plan. After each read, update the evidence and check whether the remaining plan remains valid; if not, replan before taking a shell or mutation action. Do not hide independent shell commands or file changes inside compound commands or vague labels.

## Mandatory Post-Write Trace and Self-Review

Immediately after every individual file-changing action—including each write, edit, patch, generated-file operation, or source-modifying shell command—inspect its actual diff/content and **show the user**, in that same response, a numbered, step-by-step trace of the code actually changed, based on the observed diff. Use concrete mock values to follow meaningful data flow, calls, branches, loops, state changes, outputs, and errors. Then show the Argument Loop on that specific change: state the implementation claim, attack it with strong edge cases and unintended effects, defend with code evidence or revise the plan, and assess correctness against the task contract. If a tool call changes multiple files, audit each changed file before proceeding. This visible trace and self-review must appear before any subsequent shell command or file-changing action; read-only inspection may follow without repeating the breakdown, and its evidence must be used to verify or revise the active plan. Do not defer the trace to a later response or completion summary. Test results and a summary of files created do not satisfy this requirement. Do not replace the trace or self-review with a generic summary. If the audit finds a defect or invalidates the remaining plan, stop and create a revised Short-Term Action Plan before further file changes.

## Protocol Selection

| Task                                       | Protocol            |
| ------------------------------------------ | ------------------- |
| Fix a reported bug                         | `bug-fix`           |
| Find issues in existing code               | `code-review`       |
| Write new code from a description          | `code-generation`   |
| Diagnose an unclear or intermittent issue  | `deep-debug`        |
| Restructure code without changing behavior | `refactor`          |

Use the matching task-specific questions below. For tasks without a matching row, select the
closest protocol and adapt it to the task.

## What to Consider

The following prompts apply to their matching coding protocols. Use them to guide the
analysis; they are not a response template.

### Bug Fix

- What is the actual failure? Not the symptom — the precise mechanism. Attack any
  characterization of the failure that is imprecise or assumed.
- What are all the possible causes? Generate at least 5 before eliminating any. For each:
  build the strongest case that it is the cause, then attack that case. What evidence
  supports it? What evidence contradicts it? What would have to be true in the code for
  it to be correct?
- What is the execution path from entry point to failure? Walk through it step by step.
  Attack every assumption in the trace — what are you taking for granted about how the
  code executes, what state variables hold, what the caller provided?
- What is the fix? For every proposed fix: attack its completeness (does it address the
  root cause or just the symptom?), its safety (what else does it break? what callers
  depend on the current behavior?), and its necessity (is there a simpler fix that is
  strictly equivalent?). Defend or revise until one fix survives all attacks.
- After implementing: trace through the fix step by step with the original failing
  scenario. What is the output at each stage now? Then trace through at least two edge
  cases: empty input, boundary values, concurrent access, invalid input, maximum load.
  Find the scenario where it still fails. If you find one, return to the loop.

### Code Review

- What does each function actually do vs. what it claims to do? Attack any assumption
  that the name, comments, and behavior align.
- For every suspicious area: build the case that it is a real bug, then attack that case.
  Is there a reading of the code where it is actually correct? Attack that reading too.
  Consider: null and undefined handling, off-by-one errors, async and race conditions,
  missing error handling, security issues, incorrect logic, performance problems,
  assumptions about caller behavior.
- For every issue: attack the severity. Could this be worse than rated? Is there a
  scenario where a Low becomes a Critical? What is the worst realistic production outcome
  if this is never fixed?
- What did you read too quickly? After the first pass, go back and re-read anything you
  moved through fast. Speed is a sign you assumed rather than read. Attack those
  first-pass assumptions directly.
- What are the callers of this code not shown in the review? Attack the assumption that
  the code is only used in the ways visible here.

### Code Generation

- What are the actual requirements? Attack every assumption about unspecified behavior —
  what happens at the edges, with invalid input, under failure, with concurrent access,
  with empty collections, with null values, with maximum and minimum values, with
  unexpected types? What is ambiguous or underspecified? Do not proceed past ambiguity —
  surface it and resolve it first.
- What is the simplest input that would break a naive implementation? Generate that input
  before writing any design. Use it as an attack vector throughout.
- For each design approach: build the case that it is the best design, then attack it.
  What input breaks it? What requirement does it mishandle? What does it do at the edges?
  How does it behave under failure? What does it assume about the caller? Defend or discard.
- After designing: attack the pseudocode step by step. Find the case it does not handle.
  Trace through with the hardest edge case you identified.
- After implementing: trace through with a normal input, then with the hardest edge case,
  then with invalid input. At each step, state what the code actually does — not what it
  should do. If the trace surprises you at any point, stop and fix it before continuing.

### Deep Debug

- What do you actually know vs. what are you assuming? Go through every piece of
  information and mark it KNOWN (directly observed) or ASSUMED. Then attack every
  assumption — what would have to be true for it to be wrong? Can you verify it?
- What does the error message actually say, word by word? What does each part of the
  stack trace indicate — which frame is the real source vs. a re-throw? What do the
  conditions under which it occurs (and doesn't occur) tell you?
- For each hypothesis: build the strongest case that it is the cause, then attack it
  with every piece of contradicting evidence. Do not dismiss a hypothesis until the
  attack is rigorous. What would you expect to see if this hypothesis were true?
  Is that present or absent?
- What is the most uncomfortable hypothesis — the one that would require the most work
  to fix? Challenge the basis for dismissing it. Are you dismissing it because the
  evidence rules it out, or because you do not want it to be true?
- Can you reproduce the bug deterministically? If not, that is a problem to solve before
  the fix — a fix applied to a bug you cannot reproduce is a guess.
- After identifying the cause: attack the identification. What would you expect to see
  differently if the real cause were something else entirely? Is that something you can
  check?

### Refactor

- What are the behavioral contracts — the observable inputs, outputs, and side effects
  that callers depend on? For each: attack the assumption that callers only depend on
  documented behavior. What accidental or undocumented behavior might they rely on?
- What makes this code hard to read, maintain, or extend? Be specific — not "it's messy"
  but "function X does three unrelated things, which means Y when Z changes."
- For each transformation: build the case that it is behaviorally equivalent, then attack
  that case. Find the edge case where the new version behaves differently — empty input,
  null values, error paths, concurrent access, boundary conditions. Can you articulate
  precisely why equivalence holds for every case in the contract?
- After planning: attack the order of changes. Is there a sequence where an earlier
  change makes a later one harder to verify, or introduces a window of broken behavior?
  Is there a more conservative plan that gets most of the benefit with less risk?
- After implementing: for each public function, attack the claim that behavior is
  identical. Trace through with an edge case you have not checked yet. Would existing
  tests catch a subtle behavioral change, or only a crash? What contract did you almost
  overlook?

## Rules That Apply to Every Protocol

**Challenge assumptions with task-specific risks.**
For each important ambiguity or assumption, state a plausible alternative, how it could affect the
outcome, and what evidence or test would distinguish it. Address the risks that could change the
decision; record residual uncertainty without expanding into generic speculation.

**Keep the breakdown evidence-led.**
Revisit assumptions when new evidence challenges them. Add analysis when it reveals a material
alternative, risk, or change to the plan; avoid repeating points that add no new information.

**Challenge the first plausible answer.**
Before settling, check what the first approach assumes, consider a materially different
alternative, and test the leading choice against the strongest relevant objection.

**Make iteration substantive.**
When a challenge exposes a weakness, revise the position rather than defending it by restatement,
then test the revision against the new concern. When the challenge does not change the position,
use task evidence to explain why. Continue only while a distinct concern could change the decision;
do not manufacture iterations to satisfy a count.

**Update when evidence changes the plan.**
If an action produces an unexpected result or contradicts an assumption, revisit the relevant
recipe steps, revise the approach, and predict the next action before continuing.

**No immediate patch-and-retry.**
When an action fails, treat the failure as new evidence. Stop the current plan if the failure changes its assumptions or next steps; show an updated breakdown and Short-Term Action Plan before inspecting further, retrying, or changing the approach. A retry may remain in the current plan only if it was explicitly listed with a prediction and the failure does not invalidate the sequence.

**Reassess after every action.**
After each result, update evidence and task state. If the remaining actions in the current Short-Term Action Plan still apply, continue with the next one. If they do not, stop and prepare a new visible breakdown and plan before proceeding.

**Decision gate before each short-term plan.**
Treat each new short-term sequence as a fresh decision. Restate the Long-term goal, identify alternatives for the sequence, explain why it fits current evidence, address the strongest objection, and predict outcomes and next steps. Reassess after every listed action; renew the full breakdown only when the plan ends or new evidence invalidates it.
