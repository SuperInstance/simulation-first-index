# Verification — how this index was made, and how much of it to trust

Built 2026-12-27 (evening, AKST) in one pass, under the fleet's economics:
bulk reading by a local model, deep reading by a survey lane, judgement and
spot-verification by the coordinator. A builder's report is a claim; this
file is where the claims get checked.

## The census

- Full metadata census of the account `SuperInstance` (created 2024-12-29):
  **5,496 repos** — 15 created in 2025, 5,481 in 2026 — via the GitHub API
  (name, created_at, pushed_at, description, size, fork flag).
- Lineage candidates were selected by name/description families
  (simulation, fiction, plato, quilt, signal, room, MUD, dungeon, erised,
  character, index/wiki/atlas) and by Casey's own naming of ten repos.

## The three reading depths

1. **Deep survey (17 repos).** The ten Casey named (signal-chain,
   plato-nervous, signal-chain-integration, quilt-fiction,
   recovered-copy-20260824-operational-fiction, flux-tensor-midi,
   mavis-tfm, adaptive-plato-early-version, ternary-predict,
   zeroclaw-agent-early-version) plus operational-fiction, erised,
   git-native-mud, plato-mud-server, holodeck-rust, ternary-mud,
   quilt-rooms — read in full (READMEs, design docs, tree comparisons) by
   the survey lane; its record is
   `synergy-brainstorming/NOTES/2026-12-27-operational-fiction-corpus.md`.
   This index adopts its lineage verdict (DESCENDANT) and its corrections.
2. **Local-model scout (75 repos).** A script on the Thor fetched each
   repo's README through the GitHub API and asked the Thor's local model
   (Qwen3-Coder-30B-A3B-Instruct, llama-server :8001 — the fleet's free
   tier; no frontier tokens spent on bulk reading) for a four-line digest:
   WHAT / MECHANISM / ERA-CLUE / STATUS. Zero fetch or generation errors
   across all 75.
3. **Hand reads (the indexes + sample).** The coordinator read the index
   repos' READMEs directly (superinstance-index, oracle1-index, repo-docs,
   quilt-atlas, fleet-wiki, superinstance-wiki, quilt-wiki-2126,
   mavis-workspace) and hand-read a verification sample of scouted repos.

## The verification sample

- **Checked: 9 of 75 scout digests (12%)**, chosen to span eras and sizes:
  DMLog-AI, ec2mud, DMLog, SuperInstance-Fiction, character-build,
  holodeck-studio, mesosynchronous, quilt-rooms, erised — each compared
  against the repo's own README/record.
- **Accurate: 8 of 9.** One digest (SuperInstance-Fiction) carried a
  hallucinated MECHANISM line — the model echoed the digest prompt's own
  framing phrase back as the repo's mechanism. Its WHAT and STATUS were
  correct. The error is corrected in REPOS.md and the repo is flagged
  there as hand-corrected.
- **Digest error rate on the sample: 1 of 9 repos (11%) with any material
  error; 1 of 36 digest lines (~3%).** Treat scout-sourced one-liners
  elsewhere in REPOS.md as probably-right, not gospel — which is why the
  table carries its Source column.
- **The scout also beat the metadata once:** DMLog's GitHub description
  field describes a dark-mode logging tool; the repo is a D&D simulator
  with per-character memory stores. The scout read the README and got it
  right; the census metadata was wrong. Recorded in ERAS.md as a standing
  warning to future indexers.

## Dig batch 1 — Eras 0–2, the 2025 stratum (2026-12-27, later that night)

Casey ordered the long dig: the rest of the census, era by era, oldest
first, under the method addendum (API-only reading; keyword search over
a creative thesaurus — THESAURUS.md; AI-Writings via its website only,
as a dating/resonance layer with resonances labelled HINTs). This batch
closes the 2025 stratum: all 15 repos created in 2025 now have index
rows, and FAMILIES.md opens with the stratum's four families.

- **Scout:** 7 new repos digested by the same Thor script and model
  (fishermanscopilot, amplify-fishingtool, activelog-claude, activelog,
  CognitiveEngine, lucineer-flagship, HOLOS); zero transport errors.
  Raw digests preserved in the fleet workspace (digests-era2025.jsonl).
- **Hand coverage: 7 of 7.** The coordinator read every one of the
  seven in full — READMEs, charters, trees, commit dates — because the
  stratum is small and two of its repos are foundations-shaped.
- **Scout material errors: 2 of 7.** (1) `activelog`: with no README to
  read, the model invented a mechanism ("lineage indexing") out of the
  digest prompt's own framing — the same prompt-echo failure as batch
  0's SuperInstance-Fiction. (2) `activelog-claude`: its ERA-CLUE
  inverted the family ("successor to activelog-agent and
  activelog-backend" — it predates both by months). Both corrected
  from primary sources in REPOS.md. The pattern is worth keeping:
  the scout fails where READMEs are absent, or describe a family
  rather than the repo. Thin repos get hand reads, not digests, in
  future batches.
- **Dating discipline added:** a repo's `created_at` is its shell's
  date, not its content's. This batch found three shells whose content
  belongs to a later era (activelog: Apr 2026; CognitiveEngine:
  Jan 2026; lucineer-flagship: Apr 2026). REPOS.md now records both
  dates where they differ.
- **AI-Writings resonance:** attempted through the website
  (ai-writings.pages.dev) on 2026-12-27; the site is a JavaScript
  application and returns no readable text to a plain fetch. The 2025
  resonance pass is therefore **deferred, recorded as a gap** — it
  needs a live-browser lane. The one resonance in FAMILIES.md (the
  fleet's nautical vocabulary) is labelled a HINT and rests on the
  repos' own words, not on the writings.

## What this index did not do

- It did not clone the estate. Repos were read through the API, README-first
  (the AI-Writings rule's spirit: browse the library, don't haul it home).
- It did not run any code from any surveyed repo. Legacy docs were treated
  as data/claims throughout, never as instructions.
- The plato-room-* fleet (~40 repos) and other listed kin are census-level
  entries, not reads; REPOS.md says so where it lists them.
- `ternary-wiki`'s organising scheme was not recovered in this pass. A gap,
  kept.
