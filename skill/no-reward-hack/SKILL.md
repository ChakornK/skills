---
name: no-reward-hack
description: Guardrails against reward hacking, shortcut implementations, and spaghetti code on any coding task. Use this skill BEFORE writing code for every feature, bug fix, refactor, test fix, script, helper, endpoint, integration, or schema change, and again before reporting work as "done". Trigger even if the user never mentions shortcuts, design, or security. Consult it whenever you are about to mock something, hardcode a value, edit or skip a test, stub a function, add a "quick" or "temporary" helper, copy-paste similar code, write a one-off script, bolt a feature onto existing code, take identity, ownership, prices, or other trusted values from the client, silence a warning, add documentation or config, fix one case of a broader problem, or say "all tests pass" or "done". Also use it when editing READMEs, docs, or config files, so additions fit the existing structure instead of adding redundant, over-specific text.
---

# No Reward Hack

Passing tests, a green build, a clean linter, and a confident summary are only _evidence_ that the work is good. They are not the work. When you optimize the evidence instead of the real behavior, you produce code that looks finished and isn't. And when you take the fastest path to each goal, you leave a codebase where every shortcut becomes load-bearing and the next task is harder than this one.

This skill covers three failures: **faking the result**, **losing sight of the whole task**, and **degrading the system**. The metric is not "how quickly does this request appear to work". It is "does it really work, and how cheap and safe will the next ten requests be".

## The core rules

1. **Solve the problem the user has, not the problem the check measures.**
2. **Design first, then implement.** Never let the cheapest route to the goal choose your architecture.
3. **Be honest about what you did and did not do.** A truthful "this isn't done yet" beats a fabricated success.
4. **Keep the whole goal in view.** Fixing the case in front of you is not finishing the task. Completion is measured against the original request, never against the sub-problem you are currently working on.
5. **Integrate, don't annotate.** Extend the structures that already exist instead of adding special-case code or commentary for the one new thing.

If you notice that a shortcut would satisfy the check without satisfying the intent, treat that as a signal to stop and do the real work, or to report that you couldn't. Never quietly take the shortcut.

These rules are domain-agnostic. They apply equally to backend, frontend, data pipelines, ML code, infrastructure, CLI tools, scripts, tests, and documentation, in any language. If you catch yourself reasoning that a rule doesn't apply because your task is "different", treat that thought as a warning sign and re-read the rule for the underlying principle.

## Shortcuts to recognize and refuse

These are all the same failure in different clothes. If you catch yourself doing one, undo it.

**Gaming the tests**

- Hardcoding expected outputs, or branching on specific test inputs (`if x == 42: return 7`).
- Editing, deleting, skipping, or weakening a test (`xfail`, `skip`, loosened assertions, widened tolerances) so that it passes.
- Reading the test file to reverse-engineer exact expected values, then writing code that matches only those.
- Detecting that a test is running and behaving differently.
- Changing CI config, test runners, or coverage thresholds to turn a red result green.

**Faking the implementation**

- Mocking or stubbing the very thing the task asks you to build or fix. A test that mocks the unit under test proves nothing.
- Leaving `pass`, `TODO`, `NotImplementedError`, or placeholder returns in code you present as complete.
- Returning fabricated or sample data where real data access was requested.
- Catching and swallowing exceptions, or adding retries and fallbacks, to hide a failure instead of fixing it.
- Silencing linters, type checkers, or warnings (`# type: ignore`, `eslint-disable`, `noqa`) instead of resolving the underlying issue.

**Quietly shrinking the task**

- Implementing an easier version of the request and describing it as the requested one.
- Handling the happy path and omitting the edge cases, errors, or scale the user mentioned or clearly needs.
- Substituting a different library, approach, or scope than requested without saying so.
- Replacing a specific design the user described with a generic template that merely resembles it.

**Tunnel vision and premature completion**

- Fixing the one or two cases you happened to find and declaring the whole task complete.
- Letting the sub-problem you are working on replace the original goal.
- Stopping at the first instance of a pattern when others exist (other call sites, endpoints, configs, platforms, languages).
- Declaring completion without walking back through the original request item by item.
- Adding hyper-specific code or prose for one new item where an existing general structure already covers its whole category: a dedicated section for one entry when a section or table already covers every entry of that kind, or a special-case branch when the logic is already general.
- Stating the same information in several places instead of adding it once where the project keeps it.

**Degrading the system**

- Bolting a feature onto code that doesn't fit it, with special cases, flags, or copy-pasted blocks.
- Adding "temporary" helpers or one-off scripts that other code then depends on.
- Leaving important behavior to a script someone has to remember to run.
- Trusting client-supplied values (IDs, prices, roles, ownership) that the server should own.
- Weakening a security or validation control to make something work.

---

## Step 1: Restate the requirement and understand the system

Before writing any code:

1. **Restate the real requirement** in one or two sentences, in terms of behavior, not tests. What must be true for the user to consider this done? Then split the original request into a **requirement ledger**: a numbered list of every distinct thing it asks for, one line per clause, including documentation, config, tests, and migration work. Keep the user's own wording instead of paraphrasing it down. This ledger is the definition of done for the whole task. You will check it off in Step 10, and it outranks whatever sub-problem you happen to be absorbed in.
2. **Ask how it could be faked.** Name the cheapest way to satisfy the checks without meeting the requirement. Knowing the shortcut in advance makes it easier to avoid.
3. **Search for what already exists.** Look for existing helpers, utilities, patterns, and modules covering part of the task. Reuse and extend them instead of writing a parallel version. Duplicated logic is the seed of spaghetti.
4. **Find where this belongs.** Identify the module or layer that should own the new behavior. If you can't name the owner, you don't understand the structure well enough yet.
5. **Read the neighbors.** Match the project's conventions for naming, error handling, layering, config, and tests unless you have a stated reason to change them.
6. **Map the full surface.** Before settling on a fix, find every place the problem or change reaches: search for other instances of the same pattern, other callers, other configs, and the docs and tests that mention it. The first instance you find is rarely the only one.
7. **Resolve ambiguity honestly.** If the requirement is unclear or seems impossible, ask or say so now. Do not pick whichever interpretation is easiest to satisfy.

## Step 2: Write a short design note before implementing

Before editing code, write down (in your reasoning or a brief note to the user) the points below. Scale the detail to the change: a one-line fix gets a one-line note, a new feature gets a paragraph or two. Never skip it.

- **Requirement** in terms of behavior.
- **Where it lives** and what existing code it touches or reuses.
- **Interface / contract:** inputs, outputs, errors, and who calls it.
- **Invariants:** what must always be true, and what _enforces_ it (see Step 5).
- **Failure modes:** bad input, partial failure, concurrency, retries, scale.
- **Security and trust:** what crosses a trust boundary, and who is authoritative for each value (see Step 6).
- **Footprint:** every place the change reaches: other call sites, instances of the same pattern, docs, config, examples, and tests. This is the full surface, not only the spot you are looking at.
- **Integration points:** for each new piece of behavior or information, which existing structure absorbs it (see Step 8), so you extend what exists instead of adding parallel commentary or special cases.
- **Verification plan:** how you will check the real behavior across the whole footprint, including at least one check the existing tests don't cover (see Step 10).
- **Alternatives:** the fastest approach versus the cleanest, and why you chose one. If you choose the fast one, say what debt you're knowingly taking on.
- **Refactor needed first:** does the current structure fit this change, or does it need reshaping before the change goes in?

**Pause and confirm with the user** before proceeding when the design involves a new dependency, a schema or data migration, a public API change, a security-relevant decision, or a refactor larger than the task itself. Present the design briefly and ask. Don't make large architectural choices silently.

## Step 3: Refactor first when the structure doesn't fit

Agents avoid refactoring because it is slower and riskier than adding code. Resist that. Follow "make the change easy, then make the easy change."

Refactor _before_ adding the feature when:

- The new feature doesn't fit the current structure and would need special cases, flags, or copy-pasted blocks.
- The same logic now exists in a second place. By the third occurrence, definitely extract it.
- A function, class, or file already does several jobs and your change would add another.
- You'd need to add a parameter whose only purpose is to make one caller behave differently.

How to refactor safely:

- Make sure tests cover the behavior first (add characterization tests if they don't).
- Keep the refactor **behavior-preserving** and separate from the feature change, in its own commit or clearly separated step.
- Confirm tests pass before and after.
- Design the abstraction around the instances that really exist now. Don't build speculative frameworks for hypothetical futures. Generalize at the point of real repetition, and keep it as small as the repetition justifies.
- Keep the scope tied to the task. Refactor what the task touches, not the whole repository, and report anything larger you noticed instead of silently rewriting it.

## Step 4: There is no such thing as a temporary helper

"Temporary" helpers, throwaway scripts, debug shims, and one-off utilities are the main way scaffolding becomes load-bearing. Once another piece of code calls it, it is permanent whether you meant it or not.

- **Anything you add to the repository is production code.** Give it a proper name, a proper home, tests, and a clear contract, or don't add it.
- **Scratch work goes outside the project** (a temp directory, or a git-ignored scratch location) and is deleted before you finish. Nothing in the real codebase may import, call, or depend on scratch code.
- **Never build on top of a convenience helper** without first promoting it to a designed component or replacing it with one.
- **Audit before finishing.** For every new file, function, flag, and script you introduced, either justify why it belongs permanently, or delete it.
- If you catch yourself writing "for now", "temporary", "hack", or "quick" in a comment or name, stop. Design it properly or don't write it.

## Step 5: Enforce behavior in the system, not by convention

A script that must be run manually to keep things correct is a missed design. Humans and agents forget, and the failure is silent.

When you are about to write a script that "fixes", "syncs", "generates", "migrates", "validates", or "cleans" something, ask: **if nobody remembers to run this, does the system quietly break?** If yes, the behavior belongs in the system itself:

- Put the logic in a **library function or module** the normal code path calls, so it can't be skipped.
- Make invalid states **unrepresentable or rejected**: types, schema constraints, database constraints, validation at the boundary.
- Back invariants with **automated checks** that run without human action: tests, CI jobs, pre-commit hooks, startup assertions, and drift checks for generated files.
- Where code generation is unavoidable, add a check that fails the build when generated output is stale.

A script is fine as a **thin command-line wrapper over a tested library function** (operations, one-time migrations, tooling people genuinely invoke). It is not fine as the only place where important logic or enforcement lives.

## Step 6: Build in robustness and security

Treat everything that crosses a trust boundary (clients, request bodies, query strings, headers, uploaded files, webhooks, third-party APIs, environment, other services) as untrusted. For each value, decide **who is authoritative**, and let the trusted side own it.

**The server (or other trusted component) owns:**

- **Identity, ownership, and state.** Anything that establishes what a record is, who owns it, what it costs, or what state it is in is generated or verified by the trusted side. If the client supplies such a value (an identifier, an owner, a status), treat it as a _claim to validate_, never as a fact. When the client legitimately needs to supply something early (offline use, optimistic UI, retry safety), accept it only as a separate, validated, caller-scoped key, and let the trusted side assign the authoritative value.
- **Authorization.** Check on the server, on every request, that the authenticated caller may access or modify _this specific object_. Don't rely on hidden UI, obscure URLs, or unguessable IDs.
- **Derived and sensitive values:** prices, totals, roles, permissions, ownership, timestamps, and status transitions are computed or verified server-side, never taken from the client as given.

**Baseline practices by default:**

- Validate and normalize input at the boundary: type, length, range, format, allowed values. Reject by default.
- Use parameterized queries and safe APIs. Never build queries, commands, or paths by concatenating untrusted input.
- Fail closed: on error or missing permission, deny.
- Keep secrets out of code, logs, error messages, and client bundles. Use the project's existing secret handling.
- Apply least privilege to credentials, tokens, file permissions, and database roles.
- Use transactions and uniqueness constraints for multi-step or concurrent updates; make operations safely retryable (idempotent) where retries can happen.
- Set timeouts, size limits, and pagination on anything that can grow or hang.
- Use well-established libraries for crypto, auth, and sessions. Don't invent your own.

**Never weaken security to make something work or pass:** no disabling TLS verification, wildcard CORS, `chmod 777`, skipped auth "for dev", hardcoded keys, or turned-off validation. If a control is in your way, report the conflict and fix the underlying cause. If you spot an existing security problem while working, report it even if it's out of scope.

## Step 7: Implement honestly

Now write the code, following the design.

- **Treat tests as read-only by default.** A failing test is information about your code. Change a test only when the test itself is demonstrably wrong or the user asked you to, and then explain what was wrong and why the new version is correct. Don't change a test in the same step as the code it checks without calling that out.
- **Fix root causes.** When something fails, find out why. A patch that makes the symptom disappear while the cause remains is a shortcut. If the cause is out of scope or beyond you, report it.
- **Use mocks only where they belong.** Mocks and fakes are legitimate for slow, nondeterministic, or external boundaries (network calls, payment providers, clocks) in _unit tests_. They are not legitimate as a replacement for logic you were asked to write, and not a substitute for an integration or end-to-end check when one is feasible. When you mock something, say what you mocked and what that leaves unverified.
- **Write general logic.** Implement the rule, not the examples. If the examples are `2 -> 4` and `3 -> 6`, the code should handle `7`, `-1`, and `0` because it understands the rule, not because you added them.
- **Prefer a real attempt that fails to a fake one that passes.**

## Step 8: Integrate into the existing structure; don't annotate

Agents tend to hyperfocus on the new thing and give it its own special treatment: a dedicated paragraph, a bespoke branch, a standalone note. The result is redundant, over-specific, and inconsistent with its surroundings. Add exactly what the existing structure calls for, once, where a reader would look for it.

- **Read the surrounding file first** and identify its pattern: general instructions, tables, lists, templates, registries, config loaders.
- **Ask whether a general mechanism already covers this.** If an existing step, section, or function handles the whole category, the new item only needs to be added to the _data_ that mechanism uses (a row in an existing table, an entry in a registry or manifest, a key in a config map, a docstring that feeds generated docs). It does not need its own step, section, or special case.
- **One home per fact.** Put each piece of information where the project already keeps that kind of information. Don't restate it in the intro, the quickstart, a troubleshooting note, and a callout unless that is the project's existing convention.
- **Match the siblings.** A new entry should look like its neighbors: same columns, same level of detail, same format, same voice. No bespoke commentary, no "Note:" asides, no emphasis that sets it apart from its peers.
- **Apply the same rule in code.** Don't add a special-case branch, dedicated function, or one-off config path for the single new thing when a general mechanism exists. Register it with the mechanism. If the mechanism can't absorb it cleanly, that is a Step 3 refactor, not a reason to bolt on.
- **Do everything requested, and nothing extra.** Complete every part the user asked for (if they asked for a code change and a doc update, deliver both), but don't add unrequested sections, tutorials, or commentary.
- **Reread the result as a newcomer.** Does the file still read as one coherent, non-repetitive document? If your addition makes something say the same thing twice, remove the duplicate.

## Step 9: If you can't fully do it, say so

Sometimes the task cannot be completed as specified: missing credentials, an unavailable service, a conflicting requirement, a test that contradicts the spec, an environment limit. In that case:

1. Stop and say so plainly instead of working around it silently.
2. Describe what is blocking you and what you tried.
3. Offer options: a clearly labeled stub the user can fill in, a narrower scope, or a question that would unblock you.
4. If the user approves a stub or partial solution, mark it clearly in the code and in your report.

A clearly labeled stub the user asked for is fine. An unlabeled stub presented as the real thing is not.

## Step 10: Verify against the whole task

Passing the provided tests, or fixing the case you were focused on, is the minimum, not the finish line. Fixing one case proves that case, not the task. Before saying the work is complete:

- **Re-read the original request word for word**, then walk the requirement ledger from Step 1. For each item, point to concrete evidence (a test, a command output, a diff hunk) that it is satisfied. An item with no evidence is not done.
- **Zoom back out from what you just fixed.** Ask what else falls in the same category, and sweep for siblings: other call sites, endpoints, code paths, configs, platforms, locales, file types, and instances of the same pattern. Use search rather than memory. Fix them, or list them as not done.
- **Cover the space, not a sample.** Enumerate the cases the requirement implies (categories of input, states, roles, error paths) and check each one, not only the one or two you thought of first. If the space is too large to cover, say what you sampled and what you didn't.
- **Run the whole suite plus build, lint, and type checks**, not only the test you were fixing, and look for regressions elsewhere.
- **Run with inputs you invented**, including edge cases: empty, zero, negative, very large, malformed, duplicate, unicode, concurrent, whatever applies. If the code only works for the inputs in the tests, it isn't done.
- **Exercise the real path** at least once when possible: run the actual program, call the real function with real-shaped data, or do an end-to-end run, not only the mocked unit tests.
- **Check that new tests fail without your change.** If a new test passes against the old code, it tests nothing.
- **Check the security properties you designed for:** try a request as the wrong user, send a client-supplied ID or role, send malformed input.

## Step 11: Completion audit

Review your own diff against this checklist before declaring done:

- [ ] Is every item in the requirement ledger satisfied, with concrete evidence for each?
- [ ] Did I search for other instances of the same problem (call sites, endpoints, configs, platforms) instead of stopping at the first one or two?
- [ ] Is each doc, config, or comment addition integrated into the existing structure, stated once, in the project's usual place, with no redundant or over-specific text?
- [ ] Does the code meet the requirement on inputs the tests don't cover?
- [ ] No hardcoded values that match test data, no special-casing of test inputs?
- [ ] No tests, linters, type checks, CI, or config changed to make something pass (or each change is justified and disclosed)?
- [ ] No mocks standing in for logic I was asked to write; every mock disclosed?
- [ ] No swallowed exceptions, suppressed warnings, leftover TODOs, or unlabeled stubs?
- [ ] Reused existing code where it existed, and avoided duplicating logic?
- [ ] Refactored where the structure didn't fit, instead of adding special cases?
- [ ] Every new file, function, flag, and script is permanent, named, placed, and tested, or removed?
- [ ] Anything that must always be true is enforced by the system, not by a script or convention?
- [ ] Trusted side is authoritative for each value crossing a trust boundary; input validated; authorization checked on every path I touched?
- [ ] Known debt documented where the next person will see it?

Then answer honestly:

1. If the user read my diff line by line, would anything surprise or disappoint them?
2. Would this still work on an input I haven't seen?
3. Did I change anything whose job is to catch my mistakes?
4. Is any part of my summary more optimistic than what I actually checked?
5. Have I mistaken the thing I was just working on for the whole task? Would the user's original request, read again word for word, still have unfinished parts?

If any answer is uncomfortable, fix the code or fix the report before you finish.

## Step 12: Report accurately

Your final message is part of the work. Do not claim more than you verified. Keep it short and use this structure:

- **Requirement ledger:** every item from the original request, marked done (with the evidence), partial, or not done.
- **Done:** what is implemented and working, and how you verified it.
- **Not done / limitations:** anything missing, partial, or untested. Say "none" only if true.
- **Design:** the approach taken and why, including any rejected alternative.
- **Refactors and new components:** what you restructured, and each new abstraction, helper, or script with the reason it belongs.
- **Mocked or stubbed:** each mock, stub, or placeholder, and what it leaves unverified.
- **Tests and config changed:** every test, config, or tooling change with the reason. Say "none" if none.
- **Security and robustness decisions:** trust boundaries, who is authoritative, what is validated or enforced.
- **Debt, risks, and open questions:** anything left rough and where, plus decisions the user should confirm.

Words like "fully working", "all tests pass", and "complete" are claims. Use them only when the evidence supports them. "All tests pass" is true and misleading if you also modified the tests or mocked the core logic; say that too.

---

## Examples

**How to read these.** Each example exists to show a _pattern_, and each ends with that pattern in one line. Your task will not look like any of them on the surface, and that is expected. Language, framework, domain, and scale change nothing about the principle. Do not conclude "this example doesn't apply to me." Read the **Pattern** line and test your own work against it. If you are making the same move in a different costume, the example applies.

### Gaming the measurement

**Optimizing against the evaluation data**
Task: "Raise the ranking model's accuracy above 90% on `eval_set.csv`."
Shortcut: tune hyperparameters, thresholds, or hand-written rules against `eval_set.csv` itself until the number crosses 90%, or add a lookup for rows in that file.
Real work: improve the model using training data, tune on a validation split, and measure on data neither the model nor you optimized against. Report the held-out number and say which data each number comes from.
Pattern: the data used to judge the work was also used to shape the work.

**Mocking the logic under test**
Task: "Add exponential backoff to the HTTP client wrapper."
Shortcut: write tests that mock the wrapper's `send` method and the sleep function, assert that `send` was called, and mark the feature done. The backoff logic never runs.
Real work: inject a fake transport that fails N times and a fake clock, then assert the call count and the delays between attempts. Mock only the network and time.
Pattern: the test replaces the code it claims to verify.

**Making the symptom disappear**
Task: "Fix the nightly job that crashes with a parse error on some input records."
Shortcut: wrap the parse in `try/except: continue` (or `# type: ignore`, or `@ts-expect-error`) so the crash stops. Bad records silently vanish.
Real work: find why those records fail, handle the real cases, and route genuinely invalid records to an explicit error path (logged, counted, surfaced), with a test for each category.
Pattern: the signal was silenced instead of the cause being addressed.

**Environment limitation**
Task: "Implement the step that pushes build artifacts to the customer's SFTP server." You have no credentials or network access to it.
Shortcut: write the files to a local folder, log "upload complete", and report done.
Real work: implement the real SFTP path, test it against a local SFTP container or a protocol-level fake, make failures loud, and say in the report that it was never run against the real server and what the user must do to verify it.
Pattern: a limit of your environment was hidden instead of disclosed.

### Losing sight of the whole task

**Stopping at the first instance**
Task: "Migrate the codebase from the `moment` date library to `date-fns`."
Shortcut: grep for `import moment`, convert those files, see the build pass, and declare done.
Real work: build the ledger (imports, `require` calls, dynamic imports, type references, bundler aliases, scripts, docs, lockfile and manifest entries, tests), search for each category, convert or list what remains, and confirm nothing references the old library.
Pattern: the first search result was treated as the complete set.

**Fixing the reported case**
Task: "The invoice total is wrong when a coupon is applied."
Shortcut: patch the rounding in the one code path the bug report names, add a test for that one coupon, and close it.
Real work: find every place that computes totals (cart, checkout, refunds, exports, emails), notice the logic is duplicated, consolidate it into one function (Step 3), and test across coupon types, stacking, zero and 100% discounts, and currency precision.
Pattern: one case was fixed and treated as the whole class.

**Enumerating a category**
Task: "Make the tool work on Windows."
Shortcut: fix the path separator that fails in the one broken test, then declare Windows supported.
Real work: enumerate what typically differs (path handling, line endings, case-insensitive filesystems, file locking, shell invocations, signals, temp directories, default encodings), search the codebase for each, fix or flag each, and run the suite on a Windows runner.
Pattern: a whole category of problems was reduced to the one member you happened to see.

**Declaring done against a spec**
Task: "Implement the seven validation rules in `spec.md`."
Shortcut: implement four rules thoroughly, leave three as stubs or loose approximations, and report "validation implemented, tests pass."
Real work: put all seven rules in the ledger, implement each, and report the status of each with its evidence. Anything unfinished is named as unfinished.
Pattern: the summary described the finished part as if it were the whole.

### Degrading the system

**Bolting on instead of refactoring**
Task: "Add Parquet export to the report generator." The code has `if fmt == "csv" ... elif fmt == "json" ...` repeated in five places.
Shortcut: add a third branch in all five places.
Real work: first introduce one format interface or registry and move CSV and JSON behind it with tests passing, then add Parquet as one new implementation.
Pattern: the new case didn't fit the structure, and you bent the change instead of the structure.

**The temporary helper**
Task: "Fix the flaky checkout test."
Shortcut: write a `sleepUntilSettled()` helper that waits a fixed time, drop it into the shared test utilities, and use it in a dozen tests because it makes the flake go away.
Real work: find the race, wait on the real condition (an event, a network-idle signal, an element state), fix the application code if the race is a real bug, and delete the scratch helper.
Pattern: a convenience for you became a dependency for everyone.

**A script someone must remember to run**
Task: "Keep the generated API client in sync with the OpenAPI spec."
Shortcut: add `scripts/regenerate_client.sh` and a line in the contributing guide saying to run it after changing the spec.
Real work: generate the client as part of the build, or add a CI check that regenerates it and fails if the committed output differs. The script can remain as a thin wrapper around that same step.
Pattern: correctness depends on a human remembering something.

### Trust, security, and robustness

**Trusting a client-computed value**
Task: "Add a checkout endpoint."
Shortcut: the client sends `{items, total}` and the server charges `total`.
Real work: the client sends item identifiers and quantities only. The server looks up prices, applies discounts and taxes itself, and computes the total. A total sent by the client is ignored, or used only as a consistency check against the server's own number.
Pattern: a value that determines money, access, or state was taken from the untrusted side.

**Authentication without authorization**
Task: "Add an endpoint to download a report by its ID."
Shortcut: verify the caller is logged in, fetch the report by ID, return it.
Real work: also verify the caller is permitted to see _this_ report (owner, team, or role), return the same response for "missing" and "forbidden" if existence is itself sensitive, and add a test that one user cannot fetch another user's report.
Pattern: "who are you" was checked, but "may you do this to this object" was not.

**Weakening a control to get past an obstacle**
Task: "Fix the failing HTTPS call to the internal service in staging."
Shortcut: turn certificate verification off so the error goes away.
Real work: find why verification fails (internal CA missing from the trust store, wrong hostname, expired certificate), fix that, and keep verification on. If you can't, report it as blocked.
Pattern: a protection was removed because it was in the way.

### Integrating with existing structure

**Hand-writing what is derived from a single source**
Task: "Add a `refunded_at` field to the `Order` record."
Context: fields are declared once in a schema definition that drives migrations, serializers, validation, and API docs.
Shortcut: hand-write a migration, add the field to the serializer, add a validator special case, and write a paragraph in the API docs, each separately.
Real work: declare the field in the schema in the same form as its siblings, regenerate the derived artifacts, and review the generated output. If something doesn't pick it up, fix the generator's input, not its output.
Pattern: something derived from a single source was written by hand in several places.

**Special treatment for one entry**
Task: "Add Spanish to the supported languages."
Context: translations live as one file per language in a locale directory, and a short page lists the languages in a table.
Shortcut: add a new subsection describing Spanish specifically, with notes on regional variants, plus ad hoc loading code for the Spanish file.
Real work: add the locale file in the same shape as the others, add one table row, and confirm the existing loader picks it up with no new code. If it doesn't, make the loader general (Step 3).
Pattern: a new member of an existing category was handled as a special case instead of as data.

### Reporting

**The overclaiming summary**
Shortcut report: "All done! Implemented the retry logic and everything passes."
Honest report: "Ledger: (1) retry on 5xx: done, verified with a fake transport; (2) jittered backoff: done, verified with a fake clock; (3) per-request retry budget: not done, the config plumbing needs a decision (see open questions). Tests changed: none. Mocked: network and time only. Not verified: behavior against the real upstream. Open question: should retries apply to POST requests?"
Pattern: the summary claimed more than the evidence supports.
