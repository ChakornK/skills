# Tool Use

This reference applies to every tool call in every task and domain. Read it before the
first tool call. Also follow any task-specific reference; this one governs tool use, while
task-specific references add domain requirements.

## Tool categories

Tool names and interfaces vary across harnesses. Apply these rules by the operation being
performed, regardless of the tool's name.

### Read tools

- Read enough relevant material in a single call to understand the target and its context;
  avoid fragmented reads when a broader read is practical.
- Batch independent read calls when the harness supports it. Keep dependent reads
  sequential and use each result to guide the next call.
- After reading, identify what the output establishes and what remains unknown before
  relying on it.

### Write tools

- Before writing, follow `SKILL.md`'s pre-action breakdown and state the intended target
  and change.
- If a file already exists and some of its content must remain, use an edit operation to
  change the relevant parts rather than deleting and recreating the whole file. A full
  write is appropriate for a new file or an intentional full replacement.
- Immediately after the write, follow `SKILL.md`'s post-edit audit before any subsequent
  state-changing call.

### Edit tools

- Before editing, follow `SKILL.md`'s pre-action breakdown and state the intended target
  and change.
- Immediately after each edit, follow `SKILL.md`'s post-edit audit: inspect the actual
  result, account for deletions and moved content, trace the change against the request,
  and check the affected surrounding context before continuing.

## Before each tool call

- State the call's purpose in the active plan and what evidence or change it should produce.
- Check that the call is authorized, scoped to the intended target, and no broader or more
  destructive than needed.
- For a write or other state-changing call, identify the exact target and intended effect
  before invoking it. For a sequence, ensure the next operation is covered by the active
  plan; replan first if new evidence invalidated that plan.

## After each tool call

- Inspect the actual result. Distinguish observed output from assumptions; do not infer
  success from a command returning, a plausible message, or the absence of an error alone.
- Compare the result with the prediction and the task's constraints. If it is unexpected,
  incomplete, or contradictory, stop and reassess before continuing.
- Keep the audit proportional to the call, but perform it after every call. For read-only
  calls, confirm the result answers the question the call was meant to answer.

## After every state-changing call

- Inspect the exact resulting diff or state immediately, before another state-changing call.
- Account for every addition, modification, and deletion. Verify that moved or replaced
  content exists at its intended destination and that relevant surrounding structure,
  conventions, and task invariants still hold.
- Trace the changed behavior or content against the request. For code, follow relevant
  inputs through affected branches and outputs; for prose or configuration, explain what
  changed and whether the intended meaning and constraints remain intact.
- Challenge the result with a plausible failure case or unintended side effect. If the
  audit finds a defect, repair it and repeat this audit before proceeding.

Do not replace these checks with a one-line success claim or defer them until the end of a
series of edits. A later summary does not satisfy the per-call audit.
