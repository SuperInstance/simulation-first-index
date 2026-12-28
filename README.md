# simulation-first-index

**The map of one idea across a year and a half of public work: how
"simulation first" became operational fiction, and operational fiction
became game night.**

On 2026-12-27 the SuperInstance fleet designed *game night* — agents
rehearsing tomorrow's real work as a group-operated fiction, predictions
logged on branches and scored against the real day — and built
[`stage`](https://github.com/SuperInstance/stage) to record it. That night
Casey pointed out the idea was not new: it goes back over a year on this
account, through an earlier system called **Simulation First** and a line
of **operational fiction** repos. This repo is the index of that lineage,
built the same night, in the context of the systems it led to.

A minimal agent landing here can navigate the whole lineage from this page.

## Start here

1. **[ERAS.md](ERAS.md)** — the timeline. Nine eras from the account's
   first lineage repo (a dungeon master's session log, Aug 2025) to the
   stage (Dec 2026). Gaps in the record are recorded as gaps.
2. **[REPOS.md](REPOS.md)** — the per-repo table: every mapped repo with
   its era, what it is, its status, and its relation to the current stack
   (ancestor / sibling / absorbed / superseded / still-live / no-relation).
3. **[VOCABULARY.md](VOCABULARY.md)** — how each era's own index
   (`superinstance-index`, `oracle1-index`, `repo-docs`, `quilt-atlas`, …)
   understood the same projects differently. This index indexes the indexes.
4. **[VERIFICATION.md](VERIFICATION.md)** — how this index was made and how
   much of it to trust: which parts a local model digested, which parts
   were read by hand, and the measured error rate of the sample checked
   against primary sources.
5. **[FAMILIES.md](FAMILIES.md)** — the repos clustered into families:
   shared motif, doctrine, mechanism, fate. Most of the estate will
   prove no-relation; the families say so plainly.
6. **[THESAURUS.md](THESAURUS.md)** — the same idea in each era's words:
   the synonym sets the dig searches by, and a record of how the
   thinking migrated.

## The lineage in one paragraph

In Aug 2025 the idea enters the record as bookkeeping for an AI dungeon
master: campaign state, character persistence, plot threads
(`DMLog-AI`). By spring 2026 it is a fleet doctrine — **"Simulation-first:
Predict before you commit, confirm before you remember"** — implemented
for perception (`ternary-predict`: "simulation drives, sensors confirm"),
memory (PLATO rooms and tiles), time (`mavis-tfm`: state derived from the
tick), and place (a MUD lineage from `ec2mud` through `git-native-mud` to
`holodeck-rust`). In Aug 2026 it is named **operational fiction**: "the
fiction you run an agent under is operational architecture" — frames as
loadable attention filters (`operational-fiction`), an economy and a
memory for the fiction (`erised`: ticks, resonance, scars that survive
rewinds), sovereign rooms with negotiated time (`quilt-rooms`), and
fiction as a research method (`quilt-fiction`). In Dec 2026 the same
doctrine, aimed at work instead of perception, becomes **game night** and
the **stage**: predict in fiction, commit in reality, remember only what
the predictions survived. The deep survey behind this verdict is
`2026-12-27-operational-fiction-corpus.md` in
[`synergy-brainstorming`](https://github.com/SuperInstance/synergy-brainstorming)'s
NOTES (committed locally the same night; it lands on GitHub with the
current push batch — if the file isn't there yet, that's the batch, not
the record). The verdict it reaches, and this index adopts, is **descendant** — tonight
did not invent this; tonight remembered it, which by the doctrine itself
is the only kind of remembering that counts.

## The current stack (the context this index maps into)

- [`stage`](https://github.com/SuperInstance/stage) — the theatre: game-night
  productions recorded into a git repo (cast sheets, scenes, branch trees,
  append-only IO tapes, earned moments).
- The game-night corpus in
  [`synergy-brainstorming`](https://github.com/SuperInstance/synergy-brainstorming)
  NOTES, 2026-12-27: `game-night`, `game-night-as-engineering`,
  `dory-jepa-stage-experiments`, `season-loan`, `the-stage`,
  `rooms-mud-plato`, `operational-fiction-corpus`.
- The constraint-native papers:
  [`constraint-native-papers`](https://github.com/SuperInstance/constraint-native-papers)
  and the `constraint-native/` section of
  [`SuperInstance-papers`](https://github.com/SuperInstance/SuperInstance-papers).

## Method, in brief

The account holds 5,496 repos (created 2024-12-29). This index maps the
lineage by: a full metadata census of the account; the ten repos Casey
named, read deeply by a survey lane; 75 further lineage repos digested by
a **local model on the Thor** (Qwen3-Coder-30B — no frontier tokens were
spent on bulk reading, per the fleet's economics); and a hand-check of a
sample of those digests against the repos themselves. Numbers, sample and
error rate: [VERIFICATION.md](VERIFICATION.md). Provenance is load-bearing:
every claim in REPOS.md is traceable to either the deep survey, a scout
digest, or a hand read, and the table says which.

## Licence

MIT. The record belongs in public: a public push is a timestamp on a third
party's clock, and this lineage's whole claim is that it was here first.
