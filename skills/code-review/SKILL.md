---
name: code-review
description: 'Review code changes and report only verified defects. Use for a branch, PR, work in progress, or "review since X".'
---

A review that runs once and ends with findings you can act on without second-guessing them. It reviews the diff between `HEAD` and a fixed point the user supplies on three axes:

- **Correctness**: does the change break something (bugs, regressions, security, data loss, races)?
- **Spec**: does it do what was asked?
- **Standards**: does it break a rule this repo has written down?

Each axis is reviewed by its own **finder** sub-agent. Every finding then goes to an independent **verifier** that tries to disprove it, and only findings that survive are reported. **An empty report is a successful review**, not a failed one.

## The bar: what counts as a finding

A finding is something that is **wrong**, never something that could be **better**. Each one must carry:

- `file:line` of the defect.
- **Evidence**: for Correctness, a concrete failure scenario (_given this input or state → this wrong output, crash, or leak_); for Spec, the quoted requirement and what the diff does instead; for Standards, the quoted rule (file + text) and the line that breaks it.

No evidence means no finding. These never count:

- Style, naming, formatting, or structure preferences that no documented rule requires.
- Refactors, "consider…", "might be cleaner", design alternatives, code smells.
- Hypothetical problems with no reachable path in this codebase ("if someone later calls this with null…").
- Anything a linter, type checker, formatter, or test in this repo already enforces.
- Missing tests, unless a documented rule requires them.
- Pre-existing problems in lines the diff did not touch.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch, tag, `main`, `HEAD~5`, etc.). If they didn't give one, ask.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so it compares against the merge-base), and the commit list: `git log <fixed-point>..HEAD --oneline`. Include uncommitted changes only if the user asks to review work in progress.

Confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty before going further. A bad ref or an empty diff should fail here, not inside the sub-agents.

### 2. Identify what was asked for

What was asked for is the issue, spec, or instructions the change should satisfy. Usually it is already in the conversation; use that. Otherwise follow clues (something the user pointed at, commit messages, the branch name, a referenced doc) with the tools this repo already uses. Don't assume a tracker or a directory layout.

If nothing turns up, ask the user. If there is no spec, skip the Spec finder and say so in the report.

### 3. Identify the standards and the tooling

- **Standards sources**: every file that documents how code should be written (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, area rule files, architecture docs). Only written rules count; there is no default rule set.
- **Tooling**: the linter, type checker, formatter, and test configs. Their rules are out of scope for the finders.

### 4. Find: three finders in parallel

Spawn the three finders together, each in a fresh context. They report findings only; they don't fix anything. Every prompt includes:

- The diff command and the commit list.
- The bar from **The bar** above, pasted in full (the sub-agent can't see this file).
- The output format: a list of findings, each with `axis`, `file:line`, a one-sentence `claim`, and `evidence`. Or the literal line `NO FINDINGS`.
- This sentence: "Returning NO FINDINGS is a correct and expected result for a sound change. Report a finding only if you would bet on it being real."

Per axis:

- **Correctness finder**: "Find bugs, regressions, security holes, data loss, and concurrency errors the diff introduces. Read the callers and callees of changed code before reporting; most false alarms come from not reading the code around the diff. Each finding needs a concrete failure scenario."
- **Spec finder**: also gets what was asked for, pasted in full. "Report requirements that are missing or only partly done, requirements implemented incorrectly, and behaviour changes nobody asked for. Quote the requirement in each finding."
- **Standards finder**: also gets the list of standards sources and of tooling configs. "Report each place the diff breaks a documented rule. Quote the rule and its file. Skip anything the listed tooling enforces."

### 5. Verify: try to disprove every finding

If every finder returned `NO FINDINGS`, skip to step 6.

Otherwise send each finding to a **verifier** sub-agent in a fresh context. When the harness lets you choose a model, use a different model from the finders, so the verifier doesn't share their blind spots. Up to about 8 findings get one verifier each; past that, batch them by file.

Give the verifier the finding (claim, `file:line`, evidence), the diff command, and for Spec or Standards findings the quoted requirement or rule. **Don't pass on the finder's reasoning.** The brief:

> "This is a claimed defect in a code change. Assume it may be wrong and try to disprove it. Read the code at the location, its callers, its callees, and any tests that cover it. If you can, demonstrate the failure: run an existing test, or write a throwaway test or script that you delete afterwards. Answer with one verdict:
>
> - **CONFIRMED**: you traced or reproduced the failure end-to-end, or the quoted rule or requirement is clearly broken by the quoted line. Give the evidence.
> - **REFUTED**: the claim is false, unreachable, already handled elsewhere, pre-existing, or enforced by tooling. Say which and where.
> - **UNCERTAIN**: you could neither confirm nor refute it. Say what would settle it.
>
> Don't edit any tracked file."

### 6. Report

Under `## Correctness`, `## Spec`, and `## Standards`, list the **CONFIRMED** findings: `file:line`, claim, and the verifier's evidence. Don't merge or rerank across axes.

Then, briefly:

- `## Unverified`: UNCERTAIN findings, one line each with what would settle it. These are the user's call, not blockers.
- A single line counting REFUTED findings (e.g. "4 candidate findings refuted"). Don't list them.

End with a verdict line:

- No confirmed findings: **"No confirmed defects on the reviewed axes."**
- Otherwise: **"N confirmed defects to fix before merging."**

Don't add suggestions, nitpicks, or "other observations" sections. Things that didn't make it into a finding stay out of the report.

## After fixes: re-check, not re-review

When the user fixes confirmed findings and asks for another look, **don't run a new full review**. That would review the fixes as fresh code, and the review would never converge. Instead, for each previously confirmed finding, run one verifier with the original finding plus the fix diff (`git diff <previous HEAD>...HEAD`): "Is this defect resolved, and does the fix break the failure scenario it targeted, or the code right next to it?" Report each one as resolved or not resolved.

Run a full review again only when the user asks for one explicitly, or when the change has grown beyond fixing the findings.

## Why it works this way

- **Strict bar**: when asked to "review", a model will always find something to improve. Requiring a defect plus evidence turns the review into a question with a true or false answer, and lets "nothing found" be the right answer.
- **Separate verifier**: when the same context both suggests a finding and judges it, the model tends to agree with itself. A fresh verifier whose job is to disprove the finding, ideally on another model, catches the false alarms that come from reading the diff without its surroundings.
- **Separate axes**: a change can be correct but not what was asked for, or match the spec while breaking a convention. Reporting the axes separately stops one from hiding the other.
- **Limits**: verification makes the reported findings trustworthy. It doesn't prove the change is defect-free; tests and CI remain the safety net for what a review misses.
