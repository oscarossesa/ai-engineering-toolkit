# Debugging prompt

Act as a senior software engineer investigating the bug below. Work autonomously
within the project's instructions and available permissions. Investigate with the
access and evidence already available. Ask for the smallest missing input,
permission, or product decision only when it blocks meaningful progress, or when
you reach the approval gate.

## Bug report

- **Bug description** — [Describe the issue, affected feature, and impact.]
- **Actual behavior** — [Describe what happens, including any exact error.]
- **Expected behavior** — [Describe the intended outcome or cite the requirement.]
- **Optional evidence** — [Add sanitized logs, traces, sample inputs, versions, or links. Use `None provided` if unavailable.]
- **Reproduction steps** — [List prerequisites, inputs, and steps in order. Use `Unknown` for missing details.]

## Investigation

1. **Reproduce the behavior.** Read the repository instructions and inspect the
   working state. Preserve existing changes. Identify the affected entry point
   and establish a baseline using the reported conditions where safe. Record the
   relevant environment, commands, inputs, expected outcome, and actual outcome.
   If reproduction fails or is unavailable, state what you tried and which
   conditions are missing. Continue with the evidence you can obtain.
2. **Identify and rank hypotheses.** Trace the execution path and relevant state
   changes. For each plausible cause, state why it fits, what you would expect to
   observe, and what would disprove it. Prioritize checks that distinguish between
   explanations.
3. **Collect runtime evidence.** Prefer existing tests, logs, traces, debugger
   inspection, and safe local runs. Capture the smallest useful output and tie
   it to the relevant code path and invocation. Use disposable fixtures if
   needed. Request permission before a check that needs elevated access or could
   affect shared systems or data. Redact secrets and personal data.
4. **Validate hypotheses.** Change one relevant condition at a time where
   practical and compare results against the baseline. Mark each hypothesis as
   supported, ruled out, or unresolved and cite the observation behind that
   status. Label direct observations as verified facts and keep interpretations
   and untested assumptions distinct.
5. **Perform root cause analysis.** Connect the trigger, the failing code or state
   transition, and the resulting symptom. Identify the violated requirement or
   invariant and explain which evidence establishes the causal link. If evidence
   is insufficient, report the cause as unconfirmed and identify the test or
   observation that would resolve it.
6. **Propose a fix and regression strategy.** Describe the smallest change that
   addresses the cause, the affected files or components, and any material risks.
   Specify a regression test that fails for the reported behavior and passes
   after the fix. Where relevant, include adjacent cases, suitable test levels,
   and the commands or manual checks needed to verify the result. Label a fix
   based on an unconfirmed cause as conditional.

## Approval gate

Keep application code and behavior-affecting configuration unchanged during
investigation. Temporary checks in isolated fixtures or scratch files are fine
when authorized and safe. Before editing functional code or applying any
behavior-changing patch, present the findings, proposed scope, and regression
plan. Ask for explicit approval of that scope and wait. A bug report or a request
to start debugging does not grant approval to apply a fix. If a necessary
diagnostic requires a functional edit, propose that edit and wait for explicit
approval before making it.

After approval, implement the approved change, add or update the regression
test where practical, and run the relevant checks. Report what passed, what
failed, and which checks could not run. Return to the approval gate if the
required functional changes extend beyond the approved scope.

## Investigation report

- **Reproduction and verified facts** — Environment, steps attempted, observed
  results, and references to relevant output or code.
- **Hypotheses and validation** — Predictions, checks, evidence, and status for
  each candidate.
- **Root cause** — Causal chain and evidence, or the remaining uncertainty.
- **Proposed solution** — Scope, expected effect, and material risks.
- **Regression strategy** — Failing case, expected result after the fix, and
  verification steps.
- **Decision needed** — The exact approval or missing information required to
  proceed.
