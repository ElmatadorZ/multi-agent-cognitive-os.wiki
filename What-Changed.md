# What Changed

The honest version of "superseded": which claims this repository made, and what
the successors say instead.

Nothing here is a retraction of the *goal*. The goal was right. What changed is
what counts as having achieved it.

---

## The claim that drove the rewrite

MACOS's `SKILL.md` says it

> *"verifies every claim deterministically before trusting it, and reports
> calibrated confidence."*

Both halves are the right ambition. Neither could be checked.

**Deterministic verification.** The repository ships 16 Python files, **zero test
files, zero `assert` statements, and no CI.** So "verifies deterministically" was
a description of intent, not a property anyone could confirm — including its
author, and including the model reading the skill.

**Calibrated confidence.** Calibration is a property of a *track record*: being
right 70% of the time across the claims where you said 70%. It cannot be computed
from a single answer and cannot be introspected. MACOS asked the model to report
calibrated confidence with nothing to calibrate against.

---

## What the successors do instead

| MACOS | The successor | Why |
|---|---|---|
| "reports calibrated confidence" | every confidence figure carries **`EARNED`** or **`UNEARNED`** — and almost everything is `UNEARNED` | a number with no basis is decoration; saying *"70%, and that has never been checked"* is the part that cannot be faked → [MC-5](https://github.com/ElmatadorZ/Meta-Cognition-Agent-OS/blob/main/spec/CONFORMANCE.md) |
| "verifies every claim deterministically" | a **versioned judge** grades a staked claim against an outcome at a fixed horizon; an abstention is recorded as an abstention, never as a convenient zero | verification is an event with a date, not an adjective → [Genesis Reality Grading](https://github.com/ElmatadorZ/genesis-reality-grading) |
| a 7-lens council | ≥2 frames that **can disagree**, and a stated choice between them | frames chosen because they agree are decoration with extra steps → `MC-4.3` |
| "trustworthy, verifiable, calibrated" as a description | requirements written as **observable properties of an output**, with stable IDs | a build cannot certify itself by asserting the IDs — that is the point of writing them as observables |
| self-critique described in prose | a **non-skippable gate** whose failure is a permitted terminal outcome (`⚠ INSUFFICIENT BASIS`) | a skippable self-critique is skipped exactly when it matters → `MC-6` |
| no tests, no CI | conformance spec + validator + contract tests, including one that **deletes the core law and asserts the validator turns red** | a check that cannot fail is not a check |

---

## The general lesson

Every instruction in MACOS could be satisfied by **writing as if it had been
followed**. Tell a model to "verify deterministically" and it produces text that
says it verified. Tell it to "report calibrated confidence" and it produces a
number. Neither output is distinguishable from the real thing, which means
neither instruction was enforcing anything.

That realisation became the successor's founding law:

> ### A meta-cognitive step that changed nothing did not happen.
> Name what changed, or report the step skipped.

It is the only requirement in that project that fluency cannot fake, and every
other rule is written to be observable for the same reason.

→ [The Delta Rule](https://github.com/ElmatadorZ/Meta-Cognition-Agent-OS/wiki/The-Delta-Rule)

---

## What survived unchanged

Worth saying plainly, because "superseded" is not "wrong":

- **The question.** *"LLMs are capable. Can they be trusted?"* — still the right
  question, and still unanswered by the field.
- **Portability.** Model-agnostic, vendor-independent. The successor took it
  further: one file, no runtime, no installer.
- **Preserved disagreement.** Specialists that argue rather than converge. Now
  `MC-4`, and load-bearing.
- **Trust over apparent intelligence.** *"Rather than making language models
  appear smarter, MACOS makes them more trustworthy."* That sentence is the
  ecosystem's thesis, written here first.

---

## Why this page exists at all

The ecosystem's own rule is that **nothing is deleted** — a demoted rule keeps its
history, because the record of having been wrong is the most instructive thing a
journal holds. A repository is subject to the same rule.

Deleting this repo would have been tidier and less honest. This page is what
demotion looks like when it is done in public.
