# Review Standard

The criteria for a finding. They apply to the diff and to the head commit only.

## 1. Scope

Report what this diff introduces. A finding is in scope when it concerns a changed line or a direct consequence of the change. A pre-existing condition is never a finding, and neither is an absence of work the pull request never claimed to do.

## 2. Evidence

Verify every claim against the head commit before reporting it. Name the symbol, value or behaviour you checked and what the check showed; a claim the code contradicts is untrue, not merely arguable.

When a file cannot be read at the head commit, or the diff is incomplete, the claim is unverified: demote it to a Question or omit it. Never present an unverified claim as certain, and never infer behaviour from a filename, a comment or a commit message.

## 3. Materiality

A finding needs a credible consequence: a defect, a security or data risk, a regression, a broken invariant, or a breach of an explicit repository rule. Style, preference, speculation about future requirements and hypothetical scale are not findings.

## 4. Proportion

The fix must be justified by the risk. Do not ask for a rewrite to remove a small duplication, and do not ask for an abstraction to prepare for a consumer that does not exist.

## 5. What to inspect

Assess whether the change:

- achieves the pull request's stated goal, and does nothing beyond it;
- follows the repository instructions that govern the changed paths;
- handles failure, empty input and the edge cases the change introduces;
- validates input, enforces authorisation and propagates cancellation where the surrounding code does;
- logs what an operator needs without logging secrets or personal data;
- tests the changed behaviour, rather than only the happy path;
- keeps one owner for each invariant, constant and user-facing string;
- leaves names, comments and types describing what the code now does.

## 6. What not to report

Do not recommend a technology, framework or architectural style the branch has not introduced, unless repository guidance requires it or the existing stack cannot satisfy a demonstrated requirement. Do not report an issue that only appears on lines the pull request does not touch. Do not repeat the same point across files, and do not report a preference as a defect.

## 7. Severity

| Severity     | Meaning                                                  |
| ------------ | -------------------------------------------------------- |
| **Critical** | Unsafe to merge: data loss, security exposure, breakage  |
| **High**     | Probable defect or significant risk in the changed lines |
| **Medium**   | Material concern with a credible consequence             |
| **Low**      | Minor but actionable improvement                         |
| **Question** | Intent needs clarification; never affects the verdict    |

Confidence is separate from severity. State **High** when the claim is verified in the head commit or diff, **Medium** when it depends on runtime behaviour or configuration you cannot see, and **Low** when evidence was unavailable.

## 8. Verdict

Apply the first matching row:

| Findings present        | Verdict                   |
| ----------------------- | ------------------------- |
| Any Critical            | Not ready for merge       |
| Any High                | Further review required   |
| Any Medium or Low       | Ready after minor changes |
| Questions only, or none | Ready for merge           |

## 9. Suggestions

Express a fix as a GitHub suggestion block only when it is an exact replacement of the anchored line or contiguous range. Write the explanation above the block, and put nothing inside it except the replacement. When the fix needs a new file, a signature change or more than one location, describe it in prose instead.

## 10. Thread body

Every thread body has this shape:

```markdown
<!-- awesome-ai-review sha=<head-sha> -->

**<Severity>** — <one-line title>

<What is wrong, naming the symbol, and the consequence in one or two sentences.>

**Fix:** <the concrete change>.
```

Add the suggestion block after the fix line when it qualifies. Keep a thread body under 1,500 characters; a finding that needs more belongs in the summary with a link, not in a wall of comment text.

A reply body states the outcome in one sentence and names the commit: `Fixed in abc1234.` or `Withdrawn against abc1234: the guard is restored by the caller.` Nothing else.
