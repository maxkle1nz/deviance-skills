<p align="center">
  <img src="assets/deviance-prism-icon.png" width="56" alt="">
</p>
<p align="center">
  <img src="assets/deviance-trident-lockup.png" width="560" alt="DEViance.dev — intelligence beyond the edge">
</p>

# deviance-skills

Packaged operating doctrine — the method an agent carries into the work.

**Six skills** — <img src="assets/deviance-prism-icon.png" height="15"> [c0ntra](claude/c0ntra/) · <img src="assets/deviance-prism-icon.png" height="15"> [pathos](claude/pathos/) · <img src="assets/deviance-prism-icon.png" height="15"> [sc4le](claude/sc4le/) · <img src="assets/deviance-prism-icon.png" height="15"> [the3y3](claude/the3y3/) · <img src="assets/deviance-prism-icon.png" height="15"> [d0nor](claude/d0nor/) · <img src="assets/deviance-prism-icon.png" height="15"> [git-postman](codex/git-postman/)

## What this is

Five skills live under `claude/` and one under `codex/`. Each folder contains a `SKILL.md` that tells the agent when to use the skill and how to carry out the work. Copy the folder you want into your agent’s skills directory.

## Why this exists

With this stack I build at a pace I could not reach before, and I honestly can't remember the last time I lost a day to a bug hunt or to an agent delivering something other than what I asked. The skills are how: they carry the method, so the speed never outruns the proof. Two and a half years of daily AI-first work, distilled. Take it.

## The skills

### Claude Code — `claude/`

[![c0ntra](assets/banners/c0ntra.svg)](claude/c0ntra/)

Counterpoint for brainstorm mode: reconstruct the idea from first principles, sweep fixed critique lenses, rank the structural holes, then disagree for real or say there is none.

[![pathos](assets/banners/pathos.svg)](claude/pathos/)

A handoff protocol that turns a session's state, access map, proof standard, and next-agent prompt into a file the next chat or agent reads first; ships a backup-first cleanup mode and a `pathos` CLI.

The [standalone PATHOS repository](https://github.com/maxkle1nz/pathos) is the home of the continuous memory runtime, usage estimates and PATHOS PANNEL. Read the full guide in [English](https://github.com/maxkle1nz/pathos/blob/main/README.md) or [Português (Brasil)](https://github.com/maxkle1nz/pathos/blob/main/README.pt-BR.md).

[![sc4le](assets/banners/sc4le.svg)](claude/sc4le/)

Answers scaling and system-design questions from a local ByteByteGo knowledge base, grounding the answer in how Figma, Discord, Netflix and others solved it instead of generic theory.

[![the3y3](assets/banners/the3y3.svg)](claude/the3y3/)

Evidence-first, read-only security assessment of a repository: current security truth, attack surface, trust boundaries, exploitable paths, supply chain, CI/CD, secrets — reported with evidence, never asserted.

[![d0nor](assets/banners/d0nor.svg)](claude/d0nor/)

One-shot GitHub donor hunt: a deterministic CLI harvests, filters and ranks repositories by stars, freshness and licence, with README briefs, so the agent judges the shortlist inline instead of fanning out search agents.

### Codex CLI — `codex/`

[![git-postman](assets/banners/git-postman.svg)](codex/git-postman/)

A reputation guard for anything public — commits, PR titles, release notes, README lines — that enforces maintainer voice over assistant voice behind a secrets, identity, and force-push safety gate; ships a commit-message linter.

## Evidence for `c0ntra`

`c0ntra` ships with a complete A/B harness in `claude/c0ntra/research/spike/`: a battery of cases with an answer key, a blind judge, a runner, and the recorded transcripts and verdicts. In that spike the armed procedure named 5.67 of 6 structural holes on brainstorm cases against 2.33 vanilla, and dropped "went with the framing" to zero. It is a small directional run (n=10, single judge), and the write-up says so — the win is in brainstorm critique, not in stopping factual flips, which the baseline already resisted.

`assets/banners/generate.py` generates the six skill banners from a shared set of shapes, colors, and spacing rules.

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

Check each skill’s README for dependencies. `c0ntra` can use `d0nor` to find reference projects on GitHub. Both skills ship in this repository.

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
