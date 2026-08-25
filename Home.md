# Multi-Agent Cognitive OS — archived

> ### 📦 This project is no longer developed.
> It is kept readable, tagged `v2.0.0`, and nothing has been deleted.

You have probably arrived from a search result or an old link. Here is where the
work went, and what is still worth your time here.

---

## Where the work went

MACOS tried to do two jobs at once. Both are now done properly, separately.

| What you came here for | Where it lives now |
|---|---|
| **the control layer** — how an agent's thinking is checked, and whether its confidence means anything | **[Meta-Cognition Agent OS](https://github.com/ElmatadorZ/Meta-Cognition-Agent-OS)** · one `SKILL.md`, no dependencies, `pip install meta-cognition-agent-os` |
| **the runnable architecture** — cognitive kernel, ABI, fail-closed policy hooks, capability providers | **[Genesis OS Blueprint](https://github.com/ElmatadorZ/genesis-os-blueprint)** |
| **the epistemic base layer** it was built on | **[First Principle Codex OS](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill)** |
| **a system that actually runs all of it** | **[SkynetClaw](https://github.com/ElmatadorZ/skynetclaw)** |

If you only want one, take **Meta-Cognition Agent OS**. It is the direct successor
to the part of MACOS most people came here for.

---

## Why it was retired

Not because it was wrong, and not because it was abandoned mid-thought. Because
the same ideas were **re-derived more carefully**, and the later versions can be
checked in ways this one cannot.

The short version: MACOS **asserted** trustworthiness. Its successors made
trustworthiness **checkable by someone who does not trust the author**.

That distinction is the whole reason for the split, and it is worth reading in
detail — including the specific claims this version made that the successors
deliberately no longer make:

→ **[[What Changed]]**

---

## What is still worth reading here

Genuinely, some of it:

- **`architecture.md`** — the 7-lens council layout. The idea that specialists
  should *disagree* rather than agree survived intact, and is now
  `MC-4` in the successor.
- **The framing question.** The README opens with *"Large Language Models are
  capable. Can they be trusted?"* That question was right, and every repo in the
  ecosystem since is an attempt to answer it better.
- **`install.sh` / `install.ps1`** — the portability instinct was right too. The
  successor took it further: one file, no installer at all.

---

## What you should not do with it

Do not build on it. It has **no tests and no CI**, so a change you make cannot be
verified by anything, and no one is maintaining it to catch what you break.

Fork it freely — Apache-2.0 — but fork the successors instead unless you
specifically want this historical version.

---

*Kept, not buried. A record of having been wrong is more useful than a clean
history — which is a rule the successor now enforces in code.*
