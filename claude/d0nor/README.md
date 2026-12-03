# d0nor

One-shot GitHub donor hunt: one deterministic CLI call harvests and ranks repositories, and the agent judges the shortlist inline.

## What it does

Finding a donor repository (code you can start from) works best as a two-stage funnel. Stage one is harvesting, done by a deterministic CLI at zero token cost. Stage two is judgement, done by the model on the shortlist only.

`d0nor` is stage one. It runs one search net per term in parallel through `gh`, plus optional topic, code and awesome-list nets. It merges and deduplicates the results, drops dead, archived and low-star repos, and ranks them by donor score (stars × freshness × licence). With `--briefs N` it attaches each top repo's README, topics and health signals, so the agent can judge in the same turn.

Discovery never fans out to subagents; that was the expensive lesson this skill encodes.

## Install

Requires `zsh`, `jq` and the GitHub CLI (`gh`, logged in).

```bash
cp -r claude/d0nor ~/.claude/skills/
mkdir -p ~/.local/bin && ln -sf ~/.claude/skills/d0nor/d0nor ~/.local/bin/d0nor   # ~/.local/bin on PATH
d0nor --help
```

## Example

```bash
d0nor "dynamic eq" "spectral compressor" --mine --briefs 8
```

Exit codes: 0 ok, 1 every first-wave net failed, 2 bad usage. Always read the footer: `cobertura_parcial: true` means re-run, not "nothing exists".

## Used by

`c0ntra` calls it in its full march to find permissively licensed donors; without it, c0ntra falls back to `gh search repos` and `gh search code`.
