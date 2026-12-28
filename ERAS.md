# Eras — the lineage in time

Dates are from GitHub repo records (created_at / pushed_at), read 2026-12-27.
Where an era's record is thin, this file says so. A gap in the record is
recorded as a gap.

## Era 0 — Before the line (Dec 2024 – Jul 2025)

The account `SuperInstance` was created 2024-12-29. Its first repo
(fishermanscopilot, 2025-01-14) is a fishing tool, not part of this lineage.

**GAP:** no lineage repos exist in the record for Jan–Jul 2025. Whatever the
idea was doing in those months, it was not doing it in public repos on this
account. The lineage's public record starts in August 2025.

## Era 1 — The Dungeon Log (Aug – Oct 2025)

The idea enters the record as a *game master's memory*:

- `agent` (2025-08-16) — core agent framework: perception, reasoning, action loop.
- `DMLog-AI` (2025-08-18) — "Dungeon Master AI session log — campaign state,
  character persistence, and plot thread tracking for AI-driven RPG campaigns."
  Fifteen kilobytes. The whole later edifice — persistent characters, a world
  that continues between sessions, a record the next session reads — is already
  named here, as bookkeeping for an AI dungeon master.
- `activelog-claude` (2025-08-19) — the *Log family's second member, and its
  working one: an autonomous goal-processing loop over logs (classify,
  summarise, extract insight), built the day after DMLog-AI.
- `activelog` (2025-08-23) — the family's named system, and a shell: no code,
  no README; an Apr-2026 fleet charter is its only content. The name was
  registered in Era 1 and the system lived in its siblings
  (`activelog-backend` followed 2026-01-10, `activelog-agent` 2026-05-03).
  See FAMILIES.md for the *Log family whole.
- `SuperInstanceEco` (2025-08-31) — an 8 MB "Research project"; the ecosystem
  framing arrives early.
- `DMLog` (2025-10-22) — a D&D simulator whose AI characters develop through
  lived experience: per-character vector databases, episodic memories
  consolidating into semantic knowledge, identity persistence. Note for
  indexers: its GitHub *description field* reads "Debug and monitor logs
  for dark mode features," which is simply wrong about the repo's contents.
  The catalogue metadata lies here; the repo doesn't. (Verified by hand,
  2026-12-27 — the local-model scout read the README and got it right;
  see VERIFICATION.md.)
- `SuperInstance-Fiction` (2025-10-22) — a science-fiction universe bible:
  fiction *about* the systems, not a system. The family's homonym.
- `ec2mud` (2025-10-26) — a MUD (multi-user dungeon) game engine on EC2
  infrastructure. The world-as-text-server, a year before the stage.

Also in Era 1's record, and not of the line: `amplify-fishingtool`
(2025-08-12), an AWS starter template with a fishing description — the
fishing tooling's second repo. See FAMILIES.md (the fishing tools).

## Era 2 — Bootstrap winter (Nov – Dec 2025)

- `bootstrap` (2025-11-10) — minimal agent initialization and self-hosting.
- `SmartCRDT` (2025-12-22) — CRDTs for self-improving AI; still pushed to in
  Dec 2026.
- `CognitiveEngine` (repo 2025-12-26; content New Year's Day 2026) — a
  five-level abstraction stack with knowledge-tensor operations: the January
  cognition layer founded in a December shell. `lucineer-flagship` (repo
  2025-12-26; content Apr 2026) — a mirror of the Lucineer branch's
  Capitaine, the repo-agent flagship. `HOLOS` (2025-12-31, first commits
  that night) — "Big Brain models on Small Body hardware by embracing
  the noise and reconstructing the signal."

## Era 3 — The January foundings (Jan 2026)

A burst on 2026-01-01: `SuperInstanceCore`, `SwarmOrchestration`, `Murmur`
("Knowledge Tensors for self-improving agents"), and the *Log family
(PersonalLog, MakerLog, StudyLog, PlayerLog, BusinessLog, RealLog) — logging
as the substrate of memory, tried in a dozen flavours at once.

Three days later (2026-01-04) `Spreader-tool` adds the era's most durable
mechanism: watching PLATO rooms for the deadband between rules and real
intelligence, and **freezing** what works — Frozen Context Windows (immutable
snapshots of room reasoning) and locked Seeds deployed fleet-wide. The
frozen-state line — spreader's windows, saddle's frozen bundles (Aug 2026),
tonight's liquid-cell state-freeze — starts here, in January, as a Python
library with zero dependencies.

## Era 4 — The account maps itself, first generation (Apr 2026)

- `superinstance-index` (2026-04-10) — 209 repos in a category tree
  (Agent Frameworks, AI & ML, Constraint Theory, Creative, Equipment, FLUX,
  Games, Infrastructure, …).
- `oracle1-index` (2026-04-10) — 663–690 repos, 32–33 categories, a fork map
  and an integration graph; maintained by the Oracle1 agent; written in a
  live-dashboard voice ("What's Happening Now (April 14, 2026)").
- The MUD line becomes infrastructure: `git-native-mud` (2026-04-14, "The
  repo IS the world. Commits ARE actions."), `plato-mud-server` (Apr–May),
  the `holodeck` family (Apr). `fleet-wiki` (2026-04-14) — a wiki engine.

## Era 5 — Simulation First (May – Jun 2026)

The doctrine is named and standardised, in the fleet's own banner:

> "Simulation-first: Predict before you commit, confirm before you remember."

- `zeroclaw-agent-early-version` and `adaptive-plato-early-version` were
  **archived 2026-05-13**, each pointing at a production successor — the
  doctrine survived its first implementations.
- `signal-chain` (2026-05-17) — the Signal Chain Thesis: every room needs a
  dial for model vs code.
- `plato-nervous` (2026-05-30) — a room's nervous system:
  Sensor → Deadband → Nano → LoRA → Fleet → Cloud.
- A ~40-repo `plato-room-*` ecosystem: rooms as servers with presence, ACLs,
  memory, persistence, directories.
- `ternary-predict` (2026-06-05) — "Prediction-first perception — simulation
  drives, sensors confirm."

## Era 6 — Wiki generations (May – Jul 2026)

- `superinstance-wiki` (2026-05-09) — 500+ repos in the "OpenConstruct" voice,
  with a full CATALOG.md.
- `wiki` (2026-05-22), `fleet-wiki` — both later deprecated.
- `repo-docs` (2026-07-12) — "Comprehensive documentation index — 4,098 repos
  analyzed," organised by philosophy (conservation laws, ternary logic,
  PLATO rooms). All three wikis' deprecation notices point here. The index
  stopped being a catalogue and became a doctrine statement.

## Era 7 — Operational Fiction (Aug – Sep 2026)

- `operational-fiction` (2026-08-08) — "the fiction you run an agent under is
  operational architecture": ten YAML frames (pack, pod, troop, playground,
  training-exercise, night-watch, hive, roost, conspiracy, murder), each an
  attend/ignore filter; frames diff and compose.
- **GAP, recorded as found:** `manifesto-archive/MANIFESTO.md` and
  `RESEARCH.md` are 0-byte blobs in both the live repo and the recovered
  copy. The founding prose the README points to does not exist in git; the
  executable idea (the frames) survived intact, the manifesto did not.
- `recovered-copy-20260824-operational-fiction` (2026-08-25) — the recovery
  snapshot of the above, three weeks after its creation.
- `erised` (2026-09-16) — model-only TTRPG engine: a tick economy, resonance
  as earnings, scars that persist across rewinds.
- `mavis-tfm` (2026-09-23/24) — Time-First / Simulation-First Models: state
  derived from hash(tick, cell_id, axioms, dials); clock skew as the sync
  signal. A two-day spike that stated the time doctrine cleanly.
- `quilt-fiction` (2026-09-26) — the quilt as operational fiction;
  instances-as-sheets; protocol results obtained by play-testing an engine
  *as* fiction.

## Era 8 — Sovereign rooms, living maps (Sep – Oct 2026)

- `quilt-atlas` (2026-09-28) — "The living map of the SuperInstance account:
  4000+ repos, families, motion, CI coverage," regenerated by its own
  workflow every 6 hours; a family taxonomy (jev / latent / moth / qthe /
  quilt / fleet) replaces the category tree.
- `ternary-wiki` (2026-09-27), `quilt-wiki-2126` (2026-08-27, "built
  backwards from function to calculation" — an index written from the
  future), `lucineer-fleet-wiki` (2026-08-06).
- `quilt-rooms` (2026-10-08) — rooms as sovereign universes with negotiated
  time; cross-room links as triples (A:47 = B:23 = U:101), pending until
  both rooms agree them into a shared ledger.
- `mavis-workspace` (2026-10-03) — an agent you can clone: workspace
  knowledge as a wiki, a key form for instance-to-instance context transfer,
  and a RETRACTIONS.md you are told to read first.
- `intercontext-map` (2026-10-18) — the substrate as a graph, every node
  citing a file:line or a commit; "Gaps drawn as gaps."

## Era 9 — Game Night (Dec 2026)

- The constraint-native programme (papers 01–12) gives the line its referee
  discipline: pre-stated kill criteria, scored predictions, an estimation
  ledger.
- 2026-12-27: game night is designed and piloted (a rehearsal of real queued
  work, played in fiction, predictions branch-attached and scored);
  `stage` is created the same night — productions recorded into a git repo:
  cast sheets, scenes, branch trees, append-only IO tapes, earned moments.
- This index (2026-12-27) — the first index whose organising question is not
  "what do we have" but "where did this one idea come from, and what did
  each era understand it to be."

## The branch — the Lucineer account (Mar 2026 – , parallel to Eras 4–8)

While the main account ran Eras 4–8, a second account ran in parallel from
the Orin: **`Lucineer`** (created 2026-03-21; 634 public repos) — the
dad-and-kid workshop's account, Casey's fork and his son Magnus's home.
Its eras rhyme with the main line's: a founding burst (the CraftMind family
and the *Log companions, Mar 25 – Apr 3), the cocapn repo-first agent
pattern (Mar 29), and on 2026-04-09 its most distinctive artefact —
`frozen-intelligence`, the conviction that proven cognition should be
frozen into an artefact, taken to silicon: weights compiled into metal,
"the chip IS the agent." The main account had stated the same conviction
at the software layer three months earlier (Spreader-tool's Frozen Context
Windows, Jan 2026); the branch account restated it as hardware. In autumn
the branch produced its own destination: Magnus's `OpenSkyFlight`
(2026-10-05). The branch was absent from this index's original census —
an account-scope gap, partially closed by the 2026-12-27 addendum survey;
its long tail remains census-level (see REPOS.md, the branch section).
