<p align="center">
  <img src="assets/deviance-prism-icon.png" width="56" alt="">
</p>
<p align="center">
  <img src="assets/deviance-trident-lockup.png" width="560" alt="DEViance.dev — intelligence beyond the edge">
</p>

# deviance-skills

Packaged operating doctrine — the method an agent carries into the work.

**Start here** — the 6 of 14 I reach for most: <img src="assets/deviance-prism-icon.png" height="15"> [c0ntra](claude/c0ntra/) · <img src="assets/deviance-prism-icon.png" height="15"> [pr00f](claude/pr00f/) · <img src="assets/deviance-prism-icon.png" height="15"> [m4nual](claude/m4nual/) · <img src="assets/deviance-prism-icon.png" height="15"> [v1tals](claude/v1tals/) · <img src="assets/deviance-prism-icon.png" height="15"> [git-postman](codex/git-postman/) · <img src="assets/deviance-prism-icon.png" height="15"> [pattern-architect](codex/pattern-architect/)

## What this is

These are skills for Claude Code (`~/.claude/skills/`) and Codex CLI (`~/.codex/skills/`). Each one is a procedure an agent loads on demand: a fixed way to run a class of work — brainstorm counterpoint, a prove-first feature rite, a session handoff, a repo health checkup. They were pulled from a setup in daily use, and these are the ones that survived it. Copy the folder you want into your skills directory and the agent picks it up.

## Why this exists

With this stack I build at a pace I could not reach before, and I honestly can't remember the last time I lost a day to a bug hunt or to an agent delivering something other than what I asked. The skills are how: they carry the method, so the speed never outruns the proof. Two and a half years of daily AI-first work, distilled. Take it.

## The skills

### Claude Code — `claude/`

[![c0ntra](assets/banners/c0ntra.svg)](claude/c0ntra/)

Counterpoint for brainstorm mode: reconstruct the idea from first principles, sweep fixed critique lenses, rank the structural holes, then disagree for real or say there is none.

[![pr00f](assets/banners/pr00f.svg)](claude/pr00f/)

Prove first, design after: an isolated lab whose contract battery starts red before any code, an adversarial and property harness taken up to a real oracle, then a PRD distilled from what the spike proved.

[![pathos](assets/banners/pathos.svg)](claude/pathos/)

A handoff protocol that turns a session's state, access map, proof standard, and next-agent prompt into a file the next chat or agent reads first; ships a backup-first cleanup mode and a `pathos` CLI.

The [standalone PATHOS repository](https://github.com/maxkle1nz/pathos) is the home of the continuous memory runtime, usage estimates and PATHOS PANNEL. Read the full guide in [English](https://github.com/maxkle1nz/pathos/blob/main/README.md) or [Português (Brasil)](https://github.com/maxkle1nz/pathos/blob/main/README.pt-BR.md).

[![m4nual](assets/banners/m4nual.svg)](claude/m4nual/)

Builds the canonical operations book of a system from one source — a greppable `MANUAL.md` for agents plus a generated human page — with typed anchors that must grep against the real code.

[![v1tals](assets/banners/v1tals.svg)](claude/v1tals/)

A periodic repo checkup across technical debt, real browser e2e, design taste, ergonomics, animation, performance, and doc-to-code coherence, ending in dispatched fixes rather than a report.

[![sc4le](assets/banners/sc4le.svg)](claude/sc4le/)

Answers scaling and system-design questions from a local ByteByteGo knowledge base, grounding the answer in how Figma, Discord, Netflix and others solved it instead of generic theory.

[![the3y3](assets/banners/the3y3.svg)](claude/the3y3/)

Evidence-first, read-only security assessment of a repository: current security truth, attack surface, trust boundaries, exploitable paths, supply chain, CI/CD, secrets — reported with evidence, never asserted.

[![sp3c](assets/banners/sp3c.svg)](claude/sp3c/)

The KERNEL-SPEC pattern: one executor-normative spec so agents can build a big system from the document alone, without the author in the loop. Every rule numbered and testable, silence becomes a seat-request instead of a guess, and amendments consolidate before they rot into two competing specs.

[![d0nor](assets/banners/d0nor.svg)](claude/d0nor/)

One-shot GitHub donor hunt: a deterministic CLI harvests, filters and ranks repositories by stars, freshness and licence, with README briefs, so the agent judges the shortlist inline instead of fanning out search agents.

### Codex CLI — `codex/`

[![proof-grown-systems](assets/banners/proof-grown-systems.svg)](codex/proof-grown-systems/)

The SAMBA method: contract first, build from it, prove behavior with artifacts, close a checkpoint, expand only through new contracts — with a hypothesis-to-class ladder that keeps claims proportional to evidence.

[![git-postman](assets/banners/git-postman.svg)](codex/git-postman/)

A reputation guard for anything public — commits, PR titles, release notes, README lines — that enforces maintainer voice over assistant voice behind a secrets, identity, and force-push safety gate; ships a commit-message linter.

[![pattern-architect](assets/banners/pattern-architect.svg)](codex/pattern-architect/)

Two cognitive modes for turning an idea into a reusable generator and then into product surfaces: diagnose the wound, distill the sensibility, declare the exclusions, build the generator before any feature.

[![universal-triple-flow](assets/banners/universal-triple-flow.svg)](codex/universal-triple-flow/)

An orchestration pattern for one director thread plus two or more Codex CLI lanes in tmux, with a lane matrix, disjoint write scopes, and a shared channel file so lanes never duplicate work.

[![fastlane](assets/banners/fastlane.svg)](codex/fastlane/)

A delegation workflow that hands bounded implementation to a fast Codex worker while the parent keeps architecture, proof, and integration — baseline snapshot, anti-false-positive checks, and a model fallback when the worker is unavailable.

`c0ntra` is proven, not presumed. It ships with a complete A/B harness in `claude/c0ntra/research/spike/`: a battery of cases with an answer key, a blind judge, a runner, and the recorded transcripts and verdicts. In that spike the armed procedure named 5.67 of 6 structural holes on brainstorm cases against 2.33 vanilla, and dropped "went with the framing" to zero. It is a small directional run (n=10, single judge), and the write-up says so — the win is in brainstorm critique, not in stopping factual flips, which the baseline already resisted.

The banners are generated, not drawn one-off: `assets/banners/generate.py` emits all thirteen from the DEViance hermetic form grammar (phi rails, rhythm cuts, bone/void/signal). Change the grammar, regenerate the set.

## Install

Copy the skill folder you want into your agent's skills directory.

Claude Code:

```bash
cp -r claude/c0ntra ~/.claude/skills/
```

Codex CLI:

```bash
cp -r codex/git-postman ~/.codex/skills/
```

`sc4le` clones the public knowledge base it reads (ByteByteGo `system-design-101`) on first use when the clone is missing, so it works from a fresh copy.

## Offer-first — so they don't fire behind your back

These skills change *how* a task is done, so they shouldn't activate silently. [`OFFERING.md`](OFFERING.md) is a short policy: the agent **offers** a matching skill once and waits for your OK — it doesn't invoke behind your back, and it doesn't pester you over loose keyword matches (at most one offer per skill per objective). The trigger source stays each skill's own `SKILL.md`; the policy only adds the offer behavior on top. This pack never edits your `CLAUDE.md` — adoption is one line you paste yourself. Full matrix and the exact line are in [`OFFERING.md`](OFFERING.md).

## Status — honest

These were extracted from a setup in daily use, not written for display. Several lean on other tools from that setup — m1nd, askGOD, uiproof, a fast Codex worker, a local knowledge base. Where a skill does, it names the dependency and degrades with a note instead of failing: the default march runs without external search, the CLI falls back to a bundled script, the worker falls back to another model, the knowledge base clones itself. `d0nor`, which `c0ntra` uses to hunt donors, now ships here as its own skill with its CLI.

The `m1nd-first` skill is not here. It ships with the m1nd repo it belongs to: https://github.com/maxkle1nz/m1nd

The `agy` skill is not here either. It ships with [Wingman AGY](https://github.com/maxkle1nz/wingman-agy), the CLI it teaches: Claude Code and Codex hand work to Antigravity agents with it, and `agy setup --apply` installs it.

## Continue from here

MIT licensed — fork it. The way to add one is to write your own variation of a skill and test it against real use. That is how the skills here earned their spot.

---
<p align="center">
  <img src="assets/deviance-prism-icon.png" width="44" alt="DEViance Intelligence">
  <br>
  <sub>A <b>DEViance Intelligence</b> prototype — <i>beyond the edge</i> · by <a href="https://github.com/maxkle1nz">Max Kle1nz</a></sub>
</p>
