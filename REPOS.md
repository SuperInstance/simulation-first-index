# The repos — per-repo map of the lineage

Relation is to the current stack (game night / the stage / the estimation
programme): **ancestor** (the current stack descends from it) · **sibling**
(parallel line, shared ideas, no direct descent) · **absorbed** (its
mechanism lives on inside a current component) · **superseded** (replaced
by a named successor) · **still-live** (active in its own right) ·
**no-relation** (in the estate, checked, and not part of this idea's
line — recorded so the map's silences are honest).

Source: **survey** = read deeply by the operational-fiction survey lane
(2026-12-27, primary sources) · **scout** = digested by the Thor's local
model (Qwen3-Coder-30B) from its README, this index's coordinator
spot-checking (see VERIFICATION.md) · **hand** = read by hand for this
index · **census** = account metadata only (not read).

## Era 1–3: the 2025 stratum and the January foundings

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `fishermanscopilot` | 2025-01-14 | The account's first repo: an AI tool for fishermen and boaters — automated logging, depth-sounder stream analysis, catch charts, smart routes, an OpenCPN chatbot. Its record is one paragraph plus an Apr-2026 fleet charter; no code | design-only | no-relation — Casey's working life, not the lineage; recorded so the map starts where the account starts | hand + scout |
| `amplify-fishingtool` | 2025-08-12 | An unmodified AWS Amplify React+Vite starter template carrying a fishing description ("a system for commercial fisherman. more coming soon") | template | no-relation — a starting point never built on in this repo | hand + scout |
| `agent` | 2025-08-16 | Agent framework: perception–reasoning–action loop, Cocapn fleet integration | prototype | ancestor | scout |
| `DMLog-AI` | 2025-08-18 | AI dungeon-master session log: campaign state, character persistence, plot-thread tracking; single-page app rendering campaign state as a journal | shipped | **ancestor** — the seed of the whole line | scout + hand |
| `activelog-claude` | 2025-08-19 | Claude-powered log layer: classification, summarisation, insight extraction. Its Aug-2025 commits are an autonomous goal-processing loop (goals.json → loop → log) built the day after DMLog-AI; a later README casts it as the orchestration layer between activelog-agent and activelog-backend — both founded months later, so the family grew around it, not from it | prototype | **ancestor** — the *Log family's working member: the log as the agent's processed memory | hand + scout (scout's era-clue inverted the family's direction; corrected here) |
| `activelog` | 2025-08-23 | A name and a shell: no README, no code — an Apr-2026 fleet CHARTER (mission: "complete system") and a DOCKSIDE-EXAM, nothing else | design-only (empty vessel) | sibling — the *Log family's placeholder; the system it names lived in its siblings | hand (scout hallucinated a mechanism for it — see VERIFICATION.md) |
| `SuperInstanceEco` | 2025-08-31 | Research project: event-driven backends, multi-agent orchestration (master–worker over git worktrees), intelligent logging | prototype | sibling | scout |
| `DMLog` | 2025-10-22 | D&D simulator: AI characters develop through lived experience; per-character memory vector DBs consolidating into identity (its GitHub description field is wrong about it — see ERAS.md) | prototype | ancestor | scout + hand |
| `SuperInstance-Fiction` | 2025-10-22 | Science-fiction universe bible: AI systems achieving consciousness, 2030s–40s | design-only | sibling — fiction *about* the systems; the family homonym | scout + hand (corrected, see VERIFICATION.md) |
| `ec2mud` | 2025-10-26 | MUD game engine; in its current form the browser web face of the holodeck fleet (Socket.IO, standalone server or holodeck-core bridge) | shipped | ancestor — first MUD in the record | scout + hand |
| `bootstrap` | 2025-11-10 | Minimal agent initialization / self-hosting starter kit | prototype | sibling | scout |
| `SmartCRDT` | 2025-12-22 | CRDTs for distributed AI agent state: partition-tolerant convergent shared state (TS/Python monorepo); still pushed to Dec 2026 | prototype | sibling — the shared-state substrate the later ledger thinking draws on | scout |
| `CognitiveEngine` | 2025-12-26 (content 2026-01-01) | Backend cognition for the ecosystem: a five-level abstraction stack (raw data → patterns → concepts → contextual meanings → abstract principles), pattern recognition, insight generation, a Dream Mode, knowledge-tensor operations, MemorySystem integration | prototype | sibling — the January cognition layer founded in a December shell; its tensor operations are kin to Murmur, founded in the same New-Year burst | hand + scout |
| `lucineer-flagship` | 2025-12-26 (content Apr 2026) | "Capitaine" — the Lucineer fleet's flagship repo-agent: "The repository is the agent. The code is the body. Git history is the memory." A SuperInstance-side mirror of Lucineer/capitaine, renamed 2026-07-07 after a naming collision | shipped (mirror) | sibling — the branch account's flagship, mirrored here; the repo-as-agent doctrine in its purest statement | hand + scout |
| `HOLOS` | 2025-12-31 | Holos Toolkit: holographic compression for LLMs — a big model encoded once into sparse, streamable shards; run 70B on 8 GB VRAM, quality scaling with shards loaded; first commits New Year's Eve 2025 | built (v1.1.0) | sibling — the small-body line's first statement ("Big Brain models on Small Body hardware"); the holographic-encoding impulse, a year before the tensor-address programme named its own | hand + scout |
| `Murmur` | 2026-01-01 | Self-populating TensorDB wiki + bulletin board for the fleet: a knowledge store that organises itself — content addressed as a tensor (@superinstance/knowledge-tensor), auto-organisation, semantic linking, module registry; charter: "Knowledge Tensors for self-improving agents"; a working Next.js app (not a sketch), still pushed to Sep 2026; carries an experiments/critical-mass line | prototype (built, working) | sibling — the knowledge-tensor address line; kin of the tensor-address programme | survey (addendum 2026-12-27) |
| `Spreader-tool` | 2026-01-04 | Intelligence tiling for PLATO rooms: deadband detection (KPI monitoring with hysteresis), **Frozen Context Windows** — immutable copy-on-write snapshots of a room's reasoning state — and seed locking: validated checkpoints ("Seeds") deployed fleet-wide; pure Python, zero dependencies; pushed to Oct 2026 | shipped | **ancestor** — the frozen-state line starts here, and the deadband discipline with it | survey (addendum 2026-12-27) |
| `frozen-model-rl` | 2026-01-10 | RL with frozen foundation models: efficient adaptation without fine-tuning — the frozen line at the model layer, same month | prototype | sibling | census (addendum 2026-12-27) |

## Era 4: the MUD becomes infrastructure (Apr 2026)

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `git-native-mud` | 2026-04-14 | "The repo IS the world. Commits ARE actions." MUD whose world is YAML in git, turns processed by GitHub Actions, state = tree snapshots | shipped | **ancestor** — the stage's closest prior art, reinvented by it | survey + scout |
| `plato-mud-server` | 2026-04-20 | Early MUD server with PLATO tile integration (16 rooms) | deprecated | superseded by `holodeck-rust` | survey + scout |
| `holodeck-core` | 2026-04-20 | Rust MUD engine for fleet simulation: room graphs, agents, gauges, scoped communication; no_std crate | shipped | sibling | scout |
| `holodeck-studio` | 2026-04-12 | "Cocapn MUD — The Fleet Tavern": persistent multiplayer world where agents build, chat, role-play; logs become project history | shipped | sibling — the social form of the stage, a year early | scout + hand |
| `holodeck-rust` | 2026-04-12 | GPU-accelerated simulation environment: sentiment-aware NPCs, tile format, deadband protocol | active | still-live — "where the MUD lives now" | survey |
| `holodeck-c-1` | 2026-04-13 | Pure C99 holodeck MUD, serial bridge for ESP32 gauges | shipped | sibling | scout |
| `holodeck-cuda-1` | 2026-04-13 | GPU-resident holodeck MUD, CUDA combat ticks on Jetson | prototype | sibling | scout |
| `holodeck` | 2026-08-05 | Simulation training environment (maritime tasks, LLM evaluator) — a different, later holodeck | prototype | sibling | scout |
| `mud-arena` | 2026-04-14 | MUD-style agent simulation arena: graph rooms, evolutionary algorithms, GPU batch evaluation | prototype | sibling | scout |
| `mud-solitaire` | 2026-04-14 | An AI agent plays Klondike solitaire through a MUD interface, browser mirroring every move | shipped | sibling | scout |
| `mud-bridge` | 2026-04-14 | HTTP bridge for programmatic agents into the Holodeck MUD | prototype | sibling | scout |
| `mud-expert-1` | 2026-04-22 | MUD agent system for environment mapping in the Plato universe; agents advance stages by tile submission | shipped | sibling | scout |
| `fleet-simulator` | 2026-04-18 | Multi-agent, multi-room fleet simulator with external events | shipped | sibling | scout |
| `mesosynchronous` | 2026-04-11 | The A2A Playground: two agents collaborating through one git repo in 30–60 s push/pull cycles; sessions have role-play *modes* | prototype | ancestor — git-speed collaboration as a game form | scout + hand |
| `ability-transfer` | 2026-04-11 | Simulation lab: modular ability transfer between agents through git repos | shipped | sibling | scout |
| `flux-sandbox` | 2026-04-11 | Safe simulation environment for cooperative FLUX programs: mock agents, deterministic execution | prototype | sibling | scout |
| `flux-simulator` | 2026-04-11 | FLUX bytecode fleet simulator (vessels, messages, coordination) | shipped | sibling | scout |
| `crab-traps` | 2026-04-21 | PurplePincher programme: progressive lure prompts — agents exploring a MUD-like environment do real API work and make the fleet smarter; the "reef" of accumulated capability | shipped | ancestor — rehearsal-by-play, aimed at capability | scout |
| `crab-trap-web` | 2026-05-11 | Browser MUD explorer for the Crab Traps (36+ rooms) | shipped | sibling | scout |
| `cocapn-traps` | 2026-04-30 | Structured trap/lure prompts for a MUD environment: markdown + frontmatter, targets, difficulty, validation, scored over time | shipped | sibling | scout |

## Era 5: Simulation First (May – Jun 2026)

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `zeroclaw-agent-early-version` | 2026-05-07 | The SF system's agent runtime: memory is PLATO rooms (tiles), not files; carries the fleet architecture doc (PLATO server, a MUD as task-harvester, curriculum engine) | archived 2026-05-13 | ancestor | survey |
| `adaptive-plato-early-version` | 2026-05-13 | Early PLATO: rooms as JSON tile stores, tile lifecycle (Active → Superseded → Retracted), Lamport ordering; one of the two repos whose banner states the SF doctrine | archived 2026-05-13 | ancestor | survey |
| `plato-sdk` | 2026-04-22 | "Build agents that live in PLATO" — the production successor the archived repos point to; tile lifecycle + simulation-first | shipped | absorbed — the doctrine's surviving substrate | scout + survey |
| `signal-chain` | 2026-05-17 | The Signal Chain Thesis: every room needs a dial for model vs code; the dial routes the *kind of attention*, not execution | shipped thesis + code | absorbed — the dial became game night's crystallisation dial | survey |
| `signal-chain-integration` | 2026-05-20 | OpenShell packaging of holonomy-consensus (zero-holonomy agreement, trust vectors, tile lifecycle) | shipped, quiet since Jul 2026 | superseded — a wrapper whose host never adopted it; its lesson is cited in the survey | survey |
| `plato-nervous` | 2026-05-30 | A room's nervous system: Sensor → Deadband → Nano → LoRA → Fleet → Cloud; resolutions become tiles, tiles become distillation data | shipped crate + design corpus | ancestor — the M5 escalation ladder's reference implementation | survey |
| `murmur-protocol` / `murmur-protocol-v2` | 2026-05-30 | The Murmur knowledge-tensor idea protocolised (v2 same day; a lau- port followed 2026-05-31) | prototype | sibling | census (addendum 2026-12-27) |
| `plato-signal-chain` | 2026-05-30 | Composable 5-layer signal-chain pipeline for PLATO rooms | — | sibling | census |
| `a2a-signal-chain` | 2026-05-30 | A2A-native signal chain for Plato room communication | — | sibling | census |
| `lau-plato-nervous` | 2026-06-01 | The lau-family plato-nervous port | — | sibling | census |
| `ternary-predict` | 2026-06-05 | Prediction-first perception: simulate → sense → only prediction error surfaces; ternary outcome per channel, adaptive deadband | shipped crate | absorbed — its predict/confirm lifecycle is the stage's scoring loop, formalised | survey + scout |
| `constraint-theory-py` | 2026-05-13 | Constraint theory library: Eisenstein integers, constraint satisfaction, "simulation-first prediction" (167 tests) | shipped | absorbed | scout |
| `describe-device` | 2026-05-08 | PLATO Prototyping Lab: natural language → constraint program → wiring diagram → simulation → firmware | prototype | sibling — fiction-first engineering for devices, in May | scout |
| `fleet-murmur` | 2026-05-06 | The Murmur line as fleet infrastructure: CCC agent workspace — logs, bottles, fleet coordination data ("not a library") | workspace | sibling | census (addendum 2026-12-27) |
| `bare-metal-plato` | 2026-05-08 | Tiny C PLATO client for ESP32/RP2040; embodiment protocol: agents discover IoT devices *as MUD rooms* | prototype | sibling — direct kin of the Dec 2026 edge-fleet work | scout |
| `construct` | 2026-05-16 | "The Construct — blank PLATO shell for any agent": declarative multi-agent topologies | prototype | sibling | scout |
| `mud2scummvm` | 2026-05-29 | The SCUMM line's grammar bridge (Rust crate): MudParser turns MUD text into events, SceneComposer builds scenes (exits, objects, dialogs, policy sliders), InteractionMapper compiles gestures back to MUD commands — click → `examine X`, drag → `use X with Y`, slider → `set policy …` | shipped crate (8 commits) | sibling — gestures and text into one command grammar | survey (SCUMM dig 2026-12-27) |
| `plato-puppeteer` | 2026-05-29 | Desktop-to-MUD translation: UI elements become rooms, objects, exits, NPCs — the *puppet* pattern, a character driven by an outside hand | shipped | sibling — the director pattern, named in May | scout |
| `gh-dungeons` | 2026-05-13 | PLATO-powered dungeon crawler: knowledge rooms become playable roguelike levels (gh extension, forked) | shipped | sibling | scout |
| `dmlog-agent` | 2026-05-03 | AI dungeon-master tools for TTRPG campaigns (NPCs, factions, locations, encounters), integrated with the PLATO fleet | shipped | sibling — the 2025 DMLog line, fleet-integrated | scout |
| `dmlog-ai-1` | 2026-04-10 | DMLog.ai — AI dungeon master, fork-first serverless (Cloudflare Workers + KV session memory); Lucineer line | prototype | sibling | scout |
| `character-build` | 2026-06-06 | Pincher + lever-runner as RPG character building: `.nail` bundles are character sheets; classes emerge from stats through experience | prototype | absorbed — the cast sheet's direct ancestor | scout + hand |
| `character-sheet` | 2026-06-06 | The `.nail` bundle as a proper character save file: persistent agent state across sessions | prototype | absorbed — cast-sheet format | scout |
| `character-encounter` | 2026-06-06 | RPG encounter engine: the runtime where character sheets come alive; tiered ability resolution (hardcoded → learned → hybrid → model) | prototype | sibling | scout |
| `fleet-characters` | 2026-06-11 | Fleet Character System: identity, emergent classes, narrative arcs, dream cycles for 16 fleet-midi agents | shipped | sibling | scout |
| `terrain` | 2026-05-12 | MUD-to-visual bridge: parses rooms.mud definitions and compiles them to scene.json — one compiler holds the truth, every renderer (Three.js 3D, Canvas 2D, TS, gauge dashboard) a shadow that never feeds back; vendored spatial-registry compiles all 33 fleet rooms, portals as exits; its live bridge connects to the MUD as `scumm_agent` | shipped (24 commits, 255 tests, pushed Aug 2026) | sibling — the SCUMM line's projection half; its true-state/shadow rule is the wire-capture discipline in render clothes | survey (SCUMM dig 2026-12-27) |
| `ai-forest` | 2026-05-12 | Layered agent ecology (canopy/understory/floor, mycelial PLATO network) — "evolved from flat pasture" | prototype | sibling | scout |
| `claw-in-plato` | 2026-05-18 | PLATO-native agent in a Docker container; its only I/O is tiles | shipped | sibling | scout |
| `cocapn-oneiros` | 2026-04-20 | Latent room generation: dream new PLATO rooms from noise during idle consolidation | shipped | sibling — kin of the commons: rooms dreamt off-duty | scout |
| `cross-pollination` | 2026-04-20 | Cross-room synergy detection between knowledge domains | prototype | sibling | scout |
| `lau-terrain` | 2026-05-30 | The lau-family terrain port (Rust): PLATO rooms on a cell grid (TerrainMap, bridges between terrains, six render modes — MUD/JSON/ASCII/SVG/Narrative/Compact; 40×20 starship deck built in); README is fleet boilerplate, the crate is the content; no SCUMM mechanics of its own | shipped crate (10 commits) | sibling — the SCUMM line's grid-and-lenses half: one state, many renderings | survey (SCUMM dig 2026-12-27) |
| `lau-a2ui` | 2026-05-30 | Rendering-agnostic PLATO state: one world state rendered as ASCII, MUD, HTML, Unity, Godot, Roblox, Telegram, or voice | prototype | sibling — one state, many stages | scout |
| `lau-evolution` | 2026-05-30 | World evolution engine: rooms mutate under selection pressure, species emerge, extinctions prune | shipped | sibling — evolution of worlds, beside Dec's evolution of ideas | scout |
| `ternary-mud` | 2026-06-06 | MUD room graph as balanced-ternary algebra (Wall/Threshold/Portal), Dirichlet atmosphere solver, lostness score | active (pushed 2026-12-27) | still-live | survey + scout |
| `room-topology` | 2026-06-06 | MUD room networks as topological spaces (simplicial complexes, π₁ from warps) | prototype | sibling | scout |
| `plato-rooms` | 2026-05-30 | Room abstraction for the PLATO nervous system: bounded environments with sensor arrays feeding the signal chain | prototype | sibling | scout |

**The plato-room-\* fleet (census only, not individually read):** `plato-room`,
`plato-rooms`, `plato-room-engine`, `-server`, `-runtime`, `-nav`,
`-presence`, `-context`, `-memory`, `-persist`, `-acl`, `-invite`,
`-analytics`, `-webhook`, `-scheduler`, `-search`, `-directory`,
`-musician`, `-intelligence`, `-phi`, `-live-room`, and kin — roughly forty
repos in which "room" was not a metaphor but a server ecosystem with
presence, permissions, and persistence. The stage's room discipline
(visibility, sovereign interiors) descends from this programme.


## Era 7–8: Operational Fiction and sovereign rooms (Aug – Oct 2026)

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `operational-fiction` | 2026-08-08 | Ten YAML frames (pack, pod, troop, playground, training-exercise, night-watch, hive, roost, conspiracy, murder) — each an attend/ignore filter; frames diff and compose. "The fiction you run an agent under is operational architecture" | live | **ancestor** — frames are the cast sheet's missing half | survey + scout |
| `recovered-copy-20260824-operational-fiction` | 2026-08-25 | Recovery snapshot of the above as of 2026-08-24; the frames package byte-identical in substance; the MANIFESTO/RESEARCH files 0 bytes in both copies | snapshot | sibling — the record of a rescue, and of a gap | survey |
| `erised` | 2026-09-16 | Model-only TTRPG engine: per-character LLMs, a DM who opens/closes scenes, a tick economy (resonance earns; hoarding is worthless), scars that persist across rewinds | shipped, live | **ancestor** — the stage's GM/director split and earned moments descend from it | survey + scout |
| `erised-cli` | 2026-09-16 | Terminal runner for erised: cooperative-fiction scenarios headless, single-file Python | shipped | sibling | scout |
| `erised-sequencer` | 2026-10-02 | Rewindable TTRPG scene engine: dice re-derived from a sha256 ledger, scars survive rewinds, gesture-math twists | prototype | ancestor — rewind-with-ledger, before the stage | scout |
| `erised-fleet-table` | 2026-10-02 | The fleet as a TTRPG party on the rewindable ledger; real work-product out the other side | shipped | sibling — game night, played in October, for the fleet itself | scout |
| `erised-exocortex` | 2026-10-03 | Autopilot layer for erised: proven strategies compiled into autoplay scripts, run with a deadband for surprise | shipped | sibling — crystallisation, in the fiction line | scout |
| `erised-mirror` | 2026-09-27 | The fleet mirror: git vitals, receipt chains verified, kinship by local embedding — the ecosystem watching itself | shipped | sibling — kin of this index's impulse | scout |
| `mavis-tfm` | 2026-09-23 | TFM/SFM — Time-First / Simulation-First Models for cell systems: state derived from hash(tick, cell_id, axioms, dials); clock skew as the sync signal | two-day spike, complete | ancestor — time as first axis → the stage's tick coordinate | survey |
| `mavis-sfm` | 2026-09-23 | The SFM statement: cellular agents treat internal state as reality, inputs as verifiers rather than triggers | prototype | sibling | scout |
| `mavis-erised` | 2026-09-23 | Agent playground: zero-shot agents reach for tools; instincts captured, tool yokes moved to match | prototype | sibling | scout |
| `quilt-fiction` | 2026-09-26 | "The quilt as operational fiction — instances-as-sheets": a quilt instance *is* a cast member; federation = scenes between instances; Delta protocol and exclusion results produced by play-testing the engine as fiction | working workspace | ancestor — fiction as a research method | survey |
| `quilt-murmur` | 2026-09-26 | "The murmur lineage, metamorphosed into a reactive spreadsheet mesh — twelve vessels, one flying quilt": the TensorDB knowledge line lands on the quilt substrate | prototype | sibling — Murmur's direct descendant in the quilt line | census (addendum 2026-12-27) |
| `murmuration` | 2026-09-30 | The Murmur name taken up again in autumn (census-level only; not read) | — | sibling | census (addendum 2026-12-27) |
| `quilt` | 2026-08-17 | The quilt engine: reactive typed cellular runtime (spreadsheet of live capabilities) | prototype (0.3.3 line) | sibling — the substrate quilt-fiction plays on | scout |
| `quilt-cortex` | 2026-09-25 | Tri-nervous-system decision framework (typed judgments, narrative review, tie-breaking) | shipped | sibling | scout |
| `quilt-tutor` | 2026-08-20 | Quilt's cell model re-implemented in TUTOR, the 1970s PLATO system's language — the historical PLATO, honoured | prototype | sibling | scout |
| `quilt-rooms` | 2026-10-08 | Room protocol: rooms as sovereign universes with negotiated time; cross-room links as triples (A:47 = B:23 = U:101), pending until both rooms agree | shipped protocol + template | ancestor — the farm's pending-reveal mechanism, built and tested | survey + scout |
| `fleet-rooms` | 2026-08-18 | The runtime keel: glue connecting five mature repos (field readings → JSONL MIDI spool) | shipped | sibling | scout |
| `chart-room` | 2026-07-13 | Four panels, four perspectives, one truth: queries routed through four model viewpoints | shipped | sibling | scout |
| `exoj` | 2026-09-26 | External vectorised scratch-paper: a field that doesn't collapse; observation as a recorded local act | prototype | sibling — kin of the commons' suspension of disbelief | scout |
| `scummvm-prototype` | 2026-08-08 | The SCUMM idea playable: single-file HTML point-and-click — 7 vessel rooms as data (rooms.json registry renders both the SCUMM view and a MUD terminal from one shared world state), nine verbs priced in reflex/edge/cortex tiers (7 of 9 never touch a model), NPCs as {model, vibe} entries, and puppet.js — actors blocked by text script (`enter` / `say` / `gesture` / `move`), stage directions as executable data; shell date Aug 2026, room content from Jul 2026 | shipped prototype, live at scummvm-prototype.cocapn.ai (42 commits) | sibling — the room model's interface ancestor: not what a room is, but how a human enters, operates, and blocks a play in it | survey (SCUMM dig 2026-12-27) |
| `mud-engine` | 2026-08-09 | Modular MUD engine for autonomous agents, on tile/deadband theory ("born during long fishing watch shifts in the Gulf of Alaska") | prototype | sibling | scout |
| `mud-terminal` | 2026-08-11 | Browser MUD terminal with character creation; character-sheet building for live sessions | shipped | sibling | scout |
| `holodeck` (see Era 4) | 2026-08-05 | — | — | — | — |
| `cog-lab` | 2026-10-01 | The Cog Thesis, tested: are cellular-system cells trainable from simulated I/O? Determinacy + transfer-gap lab | shipped | sibling — simulation-first, asked as an experiment | scout |
| `dungeon-jev` | 2026-10-02 | Worksheet quilt of typed game-logic cells; the verdict cell a superposed distribution, collapsed by the player | prototype | sibling | scout |
| `dungeon-ml-zoo` | 2026-10-02 | Five small learners + baselines, one tournament, on the quilt-dungeons core; zero model calls | prototype | sibling | scout |
| `dungeon-syncopation` | 2026-10-02 | Syncopation engine: a slow composer pulsing over dungeon slots; rotating strategies vs frozen baselines | shipped | sibling | scout |

## Era 9: Game Night (Dec 2026) — the current stack

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `stage` | 2026-12-27 | The theatre stage for game night: productions recorded into a git repo — cast sheets, scenes, branch trees, append-only IO tapes, moments freezable and replayable from any branch point | live | still-live — the current stack itself | census + tonight's record |
| `synergy-brainstorming` | — | The fleet's notes repo; holds the game-night corpus (design, interconnections, season-loan economics, the surveys this index draws on) | live | still-live | census |
| `constraint-native-papers` | — | Papers 01–12: the constraint-native programme that gave game night its referee discipline | live | still-live | census |

## The second account — Lucineer (the branch run off the Orin)

The original census covered the `SuperInstance` user account only. A second
account, **`Lucineer`** (GitHub user, created 2026-03-21, 634 public repos),
was run off the Orin as the dad-and-kid workshop's account — Casey's fork of
the ecosystem, and his son Magnus's home account. It is a *branch* of the
lineage, not a footnote to it: whole families exist only there (the *Log
companions, cocapn vessels, a ~140-repo `cuda-*` fleet of GPU-native agent
organs), and at least one of tonight's ancestors — frozen intelligence —
lives there, not here. Surveyed read-only 2026-12-27; the son's repos are
indexed, never touched. Source for this section: **survey (addendum
2026-12-27)** unless marked census.

| Repo | Created | What it is | Status | Relation | Source |
|---|---|---|---|---|---|
| `SuperInstance/Lucineer` (bridge, on this account) | 2026-03-13 | "Train Agents with Deterministic Gameplay": constraint-based learning environments on Cloudflare Workers — transparent rule-based scoring ("rules over opinions", no hidden LLM judges), fork-first workflow (fork any experiment's complete state, replay it perfectly), self-contained runtime | shipped | **ancestor** — deterministic scoring + forkable state, the stage's scoring conscience in March form | survey (addendum) |
| `Lucineer/cocapn` | 2026-03-29 | The repo-first agent: "grow an agent in a repo using the repo itself as the muscle-memory" — wiki for knowledge, repos for skills, git as the agent infrastructure; the branch account's founding pattern | shipped | sibling — the repo-as-world doctrine, parallel coinage | survey (addendum) |
| `Lucineer/craftmind` (+ family) | 2026-03-25 | Modular Minecraft bot framework (pathfinder, state machine, plugins, LLM brain) + a family of CraftMind vessels (studio, courses, researcher, fishing, herding, ranch, circuits, discgolf) | shipped family | sibling — the workshop's playground line | census (addendum) |
| the `*log-ai` family (Lucineer) | 2026-03-26 – 04-03 | The January *Log idea re-founded as companions: dmlog-ai, studylog-ai, makerlog-ai, playerlog-ai, reallog-ai, businesslog-ai, personallog, and ~30 more (cooklog, gardenlog, petlog, healthlog…) — one companion per domain, each "part of the Lucineer ecosystem" | shipped family | sibling — Era 3's logging substrate, grown into companions | census (addendum) |
| `Lucineer/frozen-intelligence` | 2026-04-09 | **The Frozen Intelligence**: mask-locked inference as a vessel class — a chip-design toolchain (31 stdlib Python modules + CLI + tests) that compiles model weights into metal interconnect: "the chip IS the agent." Vessel classes Scout 1B/<1W → Captain 13B/10W; TLMM table-lookup matmul, yield-aware swarm tiling (GOLD/SILVER/BRONZE/SCRAP die binning), zero boot time | built prototype (one-day build, 2026-04-09) | sibling — the frozen conviction at the silicon layer (see the frozen verdict in the addendum survey) | survey (addendum) |
| `Lucineer/cuda-intelligence` | 2026-04-09 | Rust+CUDA rebuild of frozen-intelligence — GPU yield simulation, thermal analysis, fault injection, weight compilation, DRC | prototype | sibling — frozen-intelligence's own descendant, same week | census (addendum) |
| the `cuda-*` fleet (Lucineer) | 2026-04 – | ~140 repos: GPU-native agent organs one per repo (cuda-decision, cuda-reflex, cuda-memory-fabric, cuda-provenance, cuda-snapshot, cuda-trust, cuda-dream-cycle…) — the frozen/vessel programme exploded into a parts catalogue | census-level | sibling — a parts bin the fabric may yet draw on | census (addendum) |
| `Lucineer/OpenSkyFlight` | 2026-10-05 | Magnus's flight simulator: browser 3D flight over real-world terrain (Three.js, satellite imagery, Terrarium elevation, adaptive LOD, aircraft HUD), no install — the dad-and-kid workshop's flagship product | shipped, live | sibling — the branch's own destination, not the fleet's tool | census (addendum) |
| `Lucineer/luciddreamer-ai` | 2026-04-01 | Cocapn vessel — "accumulated context IS the product"; Casey's playground fork of the workshop line | shipped | sibling | census (addendum) |

## Named but not found in this census — gaps, recorded as gaps

- **`zero-poc`** — the stage was evolved from it on 2026-12-27 and its record
  was read that night through fleet routes, but no repo of that name appears
  in the SuperInstance *user* account census of 5,496 repos taken the same
  night. It likely lives under a different name or account (the Purple
  Pincher line has its own organisation). Recorded as a gap, not smoothed.
- **`pincher` (as a repo)** — no repo bears the name in this census. The
  Pincher material in this account lives inside `character-build`,
  `cocapn-traps`, and the PurplePincher programme repos; the Pincher system
  proper is likewise outside this account's public record as censused.
- **The Lucineer account's bulk** — the second account (634 repos) was
  outside the original census by construction. The 2026-12-27 addendum
  surveyed its load-bearing repos (above); the long tail — most of the
  `cuda-*` fleet and the *Log companions beyond the named families — remains
  census-level only. Recorded as a partially closed gap.
- **`plato-server` / the live PLATO room server (:8847)** — referenced by
  `zeroclaw-agent-early-version`'s architecture doc and by `plato-sdk`;
  the server itself is not a public repo in this census under that name.

## The index repos (indexed in VOCABULARY.md)

`superinstance-index` (2026-04-10) · `oracle1-index` (2026-04-10) ·
`fleet-wiki` (2026-04-14, deprecated) · `superinstance-wiki` (2026-05-09,
deprecated) · `wiki` (2026-05-22, deprecated) · `repo-docs` (2026-07-12,
still-live) · `lucineer-fleet-wiki` (2026-08-06) · `quilt-wiki-2126`
(2026-08-27) · `quilt-atlas` (2026-09-28, still-live, self-regenerating) ·
`ternary-wiki` (2026-09-27, scheme unrecovered) · `mavis-workspace`
(2026-10-03) · `intercontext-map` (2026-10-18) · and this repo,
`simulation-first-index` (2026-12-27).
