# Aldermere

[![CI](https://github.com/fabianRivero/bs-final/actions/workflows/ci.yml/badge.svg)](https://github.com/fabianRivero/bs-final/actions/workflows/ci.yml)

> **Repository:** https://github.com/fabianRivero/bs-final

> **Note on language.** The assignment brief for this project is written in
> Spanish, but the project itself is developed entirely in English: the game
> content, the source code, the documentation and this README. Only the
> planning document (`docs/PLAN.md`) and the premise design sheet
> (`docs/PREMISE.md`) are in Spanish; both are versioned here so that the
> project survives the loss of the machine.
> The section headings below are the English equivalents of the six literal
> sub-points required by the assignment, so that the correspondence stays
> unambiguous for the reviewer.

A top-down investigation RPG about understanding a disease before it becomes
an epidemic.

---

## Description

**Aldermere** is a tile-based, top-down role-playing game with no combat, no
levels and no experience points. The player arrives at a small mining village
in colonial southern Africa, in the second decade of the twentieth century,
where a deadly illness has already taken its first victims. The village
lives off a diamond mine, and the mine has just stopped. The only way out is
to understand what the disease is, how it spreads and what can be done about
it before the food runs out. The game is deliberately about *investigation*,
not about fighting: the core verb is **asking questions**, and the
progression system is **knowledge**.

Time is the protagonist. The world advances in discrete **ticks of 15
minutes** of in-game time, and every single valid action — walking one tile,
talking to a neighbour, reading a book, examining the river — costs exactly
one tick. A full day is 96 ticks and the entire playable cycle is **5 days =
480 ticks**, which maps to a real playtime of roughly 25 to 40 minutes. The
tick is discrete and strictly monotonic: it never moves backwards, and there
is no explicit "wait" button, because waiting *is* doing something else.

The length of the cycle is **data, not code**: it is the number of days the
cycle lasts, and the clock derives every bound from it. Widening the cycle to
fifteen days is a one-line change (`CYCLE_DAYS = 15` in `core/time.py`) that
leaves the daily pattern of the schedules and the lighting untouched.

The town lives on a schedule. Every NPC in Aldermere — the baker, the
fisher, the mine overseer, the widow of the previous doctor — follows a daily
routine of schedule blocks that place them in a zone, at a tile, doing an
activity, with a matching dialogue variant. If the player speaks to the
fisher Marta at 11:00 she is selling fish and tells a certain story; at 16:00
she is repairing her boat and tells a different one. If the player misses the
baker's window before 09:30, that testimony is simply gone for this run. This
creates pressure without a single combat encounter.

**The game does not give the player the truth.** The illness is real, the
answers are partial, and the player never learns where it comes from. What
the player accumulates is split in two: confirmed facts and unconfirmed
suspicions, both shown in a knowledge panel. A suspicion can be confirmed or
refuted with concrete evidence, and it can also be wrong. The endings are
derived from what the player *does* with what they believe, not from what
they know: closing the shaft on a suspicion is enough to reach the best
ending, and refusing to act because nothing is certain is how you reach the
worst one.

The disease leaves behind symptoms. Talking to the sick neighbours yields
symptoms with their origin and the tick at which they were reported; reading
the medical handbook, the herbalist's notes, the previous doctor's journal and
the town registry yields sources that support or refute those symptoms. From
that evidence the player formulates hypotheses in the notebook and then
verifies them in the field. The engine only knows about a generic
`symptom -> candidate causes` table and a generic
`cause -> sources that confirm or refute` table: it never hardcodes what the
disease actually is. That is what makes it possible to change the premise
without touching a line of Python.

The game has **four final endings**, evaluated deterministically by priority
from the actions the player took. They are answers to one question, and
none of them is the good one: *do you protect the people in front of you now,
or the world you cannot see later?* Resolving the situation means that nobody
dies because of the player's decision. The run ends on the ending that was
reached. The cycle is never restarted.

The technical rule that shapes everything is a single sentence: **Python is
the source of truth. Godot presents and captures input.** The entire
simulation — clock, schedules, events, missions, hypotheses, lighting and
endings — lives in pure Python with no dependency on the game engine, and is
covered by tests. Godot 4.7 renders the state that Python derives and sends
player actions back. Godot never decides anything: if a rule is not in the
exported JSON, the rule does not exist in the game.

AI is used where it genuinely earns its place, and always at **build time**.
Prompts plus the authored content are fed to an LLM during the content
pipeline; the response is validated against a schema and written to
`content/generated/` with its version, prompt and SHA-256 checksum, and that
generated content is committed to the repository. The result is a reproducible
game whose narrative richness does not depend on an API call at runtime. The
one runtime AI feature under consideration — an assistant that proposes
hypotheses with its reasoning — is strictly bounded: it may only propose
candidates from the game's own table, it never writes flags, and the game
defaults to **offline mode** so that the whole demo is playable without an API
key.

---

## Tech Stack

| Layer | Technology | Version | Why |
|---|---|---|---|
| Game engine | Godot Engine | 4.7.2-stable | Mature 2D tilemap rendering, frictionless HTML5 export, typed GDScript. |
| Game scripting | GDScript | 4.7 | Pairs natively with the engine, no extra build chain. |
| Simulation core | Python | 3.14 | Business logic that is testable independently of the engine. |
| Data validation | Pydantic | 2.x | Typed models that validate content JSON in CI and in the generator. |
| Schema validation | jsonschema | 4.x | Second, independent layer that validates the JSON Godot consumes. |
| Tests | pytest | 8.x | De-facto standard; coverage reporting through `pytest-cov`. |
| Environment manager | uv | 0.13.x | Modern replacement for `pip` + `venv`: `uv sync`, `uv run`. |
| Linting / formatting | Ruff | 0.8+ | Fast, single binary, `ruff check` plus `ruff format`. |
| Build-time LLM | OpenAI or Anthropic API | gpt-4o-mini / claude-sonnet | Punctual use in the content pipeline, hidden behind `content/llm.py`. |
| CI | GitHub Actions | — | Tests, coverage, lint and content validation on every push. |
| Deployment | GitHub Pages | — | Static HTML5 build of the Godot project, publicly playable. |
| Assets | Kenney.nl / LPC (CC0) + Google Fonts (OFL) | — | Licences allow commercial use and redistribution without friction. |
| Lighting | Tile palettes + tint overlay | — | ~80 % of the day/night effect for ~20 % of the work. |
| Version control | Git | 2.55+ | Tracked in the project; the public remote lives at https://github.com/fabianRivero/bs-final |

---

## Getting Started

### Prerequisites

| Tool | Version | Required | Notes |
|---|---|---|---|
| Python | 3.14+ | Yes | The simulation core targets 3.14. |
| uv | 0.13+ | Yes | Manages the virtualenv and dependencies. |
| Godot Engine | 4.7.2-stable | Optional | Only needed to run the playable client. |
| Node.js | 20+ | Optional | Only needed if the HTML5 export template is regenerated. |
| Make | any | Optional | `make` is not installed by default on Windows; see below. |

### Install

```bash
uv sync --dev
```

This creates `.venv/`, installs the runtime dependencies (`pydantic`,
`jsonschema`) and the development group (`pytest`, `pytest-cov`, `ruff`), and
writes the resolved `uv.lock` (which is committed on purpose, so that CI and
local installs resolve identically).

### Run the tests

```bash
uv run pytest --cov --cov-report=term-missing
```

Coverage is enforced at **90 %** (`[tool.coverage.report] fail_under = 90`),
and the same threshold is a blocking gate in CI.

### Run the simulation CLI

```bash
uv run python -m tools.simulate --from 0 --to 480
```

It prints the day/hour table for every tick of the cycle and is the reference
output for the tick arithmetic. `--format csv` emits the same data as CSV.

### Run the game

```bash
godot --path game/
```

If Godot is not on your `PATH`, the project expects the portable binary in the
sibling `tools/godot/` directory, which is what the `Makefile` points at:

```powershell
& "..\tools\godot\Godot_v4.7.2-stable_win64_console.exe" --headless --path game --script res://tests/smoke_test.gd
```

The playable client reads `build/game_content.json`, produced by
`python -m tools.export_web`. The committed `game/data/game_content.json` is a
fixture export (`0.1.0-fixture`), not the authored content of the game.

### Run the Godot tests

The Godot layer has its own headless test suites, written in GDScript:

```bash
godot --headless --path game --script res://tests/smoke_test.gd
godot --headless --path game --script res://tests/integration_test.gd
godot --headless --path game --script res://tests/scenes_test.gd
```

They cover the calendar, the local derivation, the lighting table, the
content contract and the flow from input to tick. The `Makefile` wraps them
as `make godot-test`.

The screenshots need a real display driver; `--headless` does not render:

```bash
godot --path game --script res://tests/capture_screens.gd
```

They are written to `user://screenshots`, one per lighting phase.

### Regenerate the AI content

The build-time pipeline turns the prompt templates and the authored content
into validated JSON under `content/generated/`. It needs an API key; without
one it refuses to run and writes nothing.

```bash
export OPENAI_API_KEY="sk-..."        # or ANTHROPIC_API_KEY
export ALDERMERE_LLM_MODEL="gpt-4o-mini"   # optional, this is the default

uv run python -m content.generate --all            # the four targets
uv run python -m content.generate --only rumors    # a single target
uv run python -m content.generate --all --seed 20260514   # reproducible run
uv run python -m content.generate --all --dry-run  # show what it would do
```

Two properties are guaranteed by the pipeline and asserted by the test suite:

- **Reproducible.** The seed, the model, the temperature and the prompt take
  part in the request, so the same seed over the same authored content
  produces byte-identical files. The seed is also part of the cache key, so a
  different seed never reuses a cached answer.
- **Free to re-run.** Answers are cached on disk under `.cache/llm/`, keyed by
  a digest of the request. Regenerating without changing anything makes no
  API call at all.

Every written file is recorded in `content/generated/manifest.json` together
with the prompt, the model, the seed and the SHA-256 of the input and the
output, so `content.validate` can prove that the committed content is exactly
what the pipeline produced.

### Windows notes

`make` is not available by default on Windows, and the `Makefile` is not a
requirement of any tool in the project. Every target has a direct equivalent
that works in any shell:

| Makefile target | Direct command (Windows / PowerShell / bash) |
|---|---|
| `make setup` | `uv sync --dev` |
| `make test` | `uv run pytest --cov --cov-report=term-missing` |
| `make lint` | `uv run ruff check .` then `uv run ruff format --check .` |
| `make format` | `uv run ruff format .` |
| `make validate` | `uv run python -m content.validate` |
| `make sim` | `uv run python -m tools.simulate --from 0 --to 480` |
| `make generate` | `uv run python -m content.generate --all` |
| `make export` | `uv run python -m tools.export_web` |
| `make clean` | `uv run python -c "import shutil,pathlib; [shutil.rmtree(p, ignore_errors=True) for p in ['build','.pytest_cache']]"` |

If `uv` is installed but the shell has not picked it up yet, refresh `PATH` in
PowerShell:

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

---

## Project Structure

```
final-project-aldermere/
├── core/                  # Simulation core: the single source of truth for world state
│   ├── time.py            # Deterministic tick arithmetic, clock formatting, deadlines, cycle length
│   ├── resources.py       # The provisions of the town: finite stock spent by every action
│   ├── state.py           # Derived world state: WorldState = derive(tick, decisions, resources)
│   ├── schedule.py        # NPC daily routines: where each villager is at a given tick
│   ├── lighting.py        # Day/night cycle: phase, tint colour and overlay opacity
│   ├── world.py           # Composition root: WorldSim, the player-facing API
│   └── __init__.py        # Public exports of the core constants and helpers
├── content/               # Game content: authored data, generated data, prompts
│   ├── base/              # Hand-authored content JSON (premise, zones, npcs, events, ...)
│   ├── generated/         # LLM-generated content, versioned and committed
│   ├── prompts/           # Plain-text prompt templates for the build-time pipeline
│   ├── schema.py          # Pydantic models for the whole content document
│   ├── generated_schema.py# Narrower models: what the LLM is allowed to write
│   ├── llm.py             # Abstracted LLM client with an on-disk cache
│   ├── validate.py        # CLI: validate authored and generated content
│   └── generate.py        # CLI: run the build-time LLM content pipeline
├── tools/                 # Command line tools that drive the project
│   ├── simulate.py        # CLI: simulate a tick range and print the day/hour table
│   ├── export_web.py      # CLI: export the content contract to Godot and build for web
│   └── parity_check.py    # CLI: compare the Python state with what Godot renders
├── game/                  # Godot 4.7 project: scenes, tilesets, GDScript (presentation only)
│   ├── autoload/          # GameState, ContentDB, Lighting, SceneRouter
│   ├── scenes/            # title, game, ending
│   ├── world/ player/ npc/ ui/
│   ├── data/              # game_content.json, exported from Python
│   └── tests/             # Headless GDScript test suites
├── tests/                 # pytest suite for the simulation core and the tooling
│   ├── test_time.py       # Exhaustive tick arithmetic tests (all 480 ticks)
│   ├── test_cycle.py      # The configurable cycle length and the fifteen-day cycle
│   ├── test_resources.py  # The provisions of the town: consumption, crisis, purity
│   ├── test_state.py      # Derived state, flag vocabulary and purity guarantees
│   ├── test_schedule.py   # NPC routines, availability and schedule validation
│   ├── test_lighting.py   # The seven lighting phases cover the day without gaps
│   ├── test_world.py      # WorldSim: advance, invalid actions, determinism
│   ├── test_schema.py     # Content schema validation and its failure modes
│   ├── test_content_consistency.py # Cross references between content collections
│   ├── test_llm.py        # LLM client, provider selection and cache behaviour
│   ├── test_generate.py   # The build-time pipeline and its reproducibility
│   ├── test_validate.py   # The validator CLI and the manifest checks
│   ├── test_vocabulary.py # Generated content cannot mention out-of-scope features
│   ├── test_determinism.py# The same input sequence always yields the same state
│   ├── test_tools_cli.py  # Contract tests for the command line entry points
│   └── fixtures/          # Sample JSON fixtures used by the test suite
├── game/                  # Godot 4.7.2 project: scenes, tilesets, GDScript (presentation only)
├── docs/                  # Project documentation (architecture, prompts, walkthrough)
├── build/                 # Build artefacts, including the game_content.json contract
├── .github/workflows/     # Continuous integration definition
├── pyproject.toml         # Project metadata, dependencies and tool configuration
├── Makefile               # Convenience targets (see the command table above)
└── uv.lock                # Resolved dependency versions, committed on purpose
```

| Folder | Responsibility |
|---|---|
| `core/` | The simulation: tick arithmetic, schedules, events, missions, investigation, endings. Pure Python, no engine dependency. |
| `content/` | The data: the premise plate, symptoms, sources, zones, NPCs, events, missions, dialogues, lighting phases. |
| `tools/` | The command line entry points: simulate, validate, generate, export and parity-check the content. |
| `tests/` | The pytest suite that proves the simulation is deterministic and correct. |
| `game/` | The Godot 4.7.2 client: scenes, tilesets and GDScript that present state and capture input. |
| `docs/` | Written documentation: architecture, prompt catalogue, reference walkthrough. |
| `build/` | Generated artefacts, including the `game_content.json` contract read by Godot. |

---

## Main Features

- **Deterministic time engine.** A monotonic tick counter of 15-minute steps,
  96 ticks per day and 480 ticks per cycle, with pure conversion helpers
  between ticks and calendar instants, inclusive deadline comparisons and an
  explicit `ClockOverflowError` instead of silent wrap-around.
- **A finite stock of provisions.** The town lives off a mine that is closed,
  so nothing comes in and the stores fall on their own. Three provisions are
  spent **per action**, never per tick: waiting is free, but the town eats
  every day that passes. A provision below its critical threshold doubles
  the price of the actions it gates, and a provision that ran out refuses
  them outright.
- **Derived world state.** The world is never stored. `WorldState` is a pure
  function of `(tick, decisions)`, so a save file only needs the tick, the
  player's decisions and the position, and reloading reconstructs exactly the
  same world. The derivation is guaranteed side-effect free: the same inputs
  always produce an equal state.
- **NPC schedules.** Every villager owns a list of schedule blocks that
  resolve to a zone, a tile, an activity and an interactable flag as a pure
  function of the current tick, so the town genuinely follows a daily routine.
  The routine repeats every in-game day, and an NPC outside their schedule is
  simply not interactable.
- **Scheduled events.** World-changing events fire exactly once when the
  clock reaches their activation tick and their precondition holds: the first
  death becoming known, the outbreak being acknowledged, the mine shaft flooding,
  the public meeting on the plaza.
- **Day/night lighting cycle.** Seven lighting phases cover the 96 ticks of a
  day with no gaps and no overlaps. The phase, the tint colour and the
  overlay opacity are derived in Python and exported as data; Godot only
  applies them. Opacity is interpolated between phases so the light never
  pops.
- **Two implementations, one vocabulary.** The derivation of the world state
  exists twice: once in Python, where it is covered by the test suite, and
  once in GDScript, where the client needs it to answer the player
  immediately. Both produce exactly the same flags from the same decisions,
  and `tools/parity_check.py` compares them tick by tick. The duplication is
  deliberately small and mechanically verified instead of hidden.
- **A playable client.** The Godot layer boots into a title screen, renders
  the town on a tile grid, moves the character one cell at a time, advances
  the clock on every step, and drives the HUD, the NPC placement and the
  lighting from a single `tick_changed` signal. It has its own headless
  test suites and a screenshot harness that captures the seven lighting
  phases.
- **Investigation loop.** Symptoms are reported by neighbours with their
  origin and tick, sources are consulted and can support or refute candidate
  causes, hypotheses are written in the notebook with a
  `pending / supported / refuted` state, and the field verification step
  closes the loop against the premise plate.
- **Four final endings.** The cure, the containment, the well-meant mistake
  and the silent village, evaluated by deterministic priority rules. Failure
  is a designed ending, not an absence of one, and the run never restarts.
- **Save/load by tick and decisions.** A save file stores only the tick, the
  player's decisions and the position, because the world state is derived
  rather than stored. Reloading reconstructs the exact same world.
- **Build-time AI for content.** The pipeline reads the prompt templates and
  the authored content, queries the configured LLM provider, validates the
  response against the content schemas and writes the result to
  `content/generated/` together with a manifest recording the prompt, the
  model, the seed and the SHA-256 checksum of every file. Regenerating with
  the same seed reproduces byte-identical files, and all generated content
  is committed to the repository.
- **Offline AI mode by default.** The game is fully playable without an API
  key. Live diagnosis, if enabled, is an opt-in toggle that may only propose
  candidates from the game's own table and can never write flags or
  conditions; the API key stays in the Python process and never reaches the
  client.

---

## The Provisions of the Town

The mine of Aldermere is **closed**. That single fact drives the whole
second half of the game: nothing enters the town, the people eat every day,
and the food goes down whether the player acts or not. The provisions are
the real clock of the run, more than the 480 ticks are.

### The three resources

| id | Label | `initial` | `per_action` | `critical_at` | `daily_decay` | Gates |
|---|---|---|---|---|---|---|
| `RES_FOOD` | Food | 24 | 1 | 6 | 2 | — |
| `RES_MEDICINE` | Medicine | 10 | 1 | 3 | 1 | `treat_sick` |
| `RES_FUEL` | Fuel | 8 | 1 | 2 | 1 | `prepare_sample` |

Every number is derived from the arithmetic of the cycle: **480 ticks, 5
days, 96 ticks per day**.

**`RES_FOOD` — 24 units, 1 per action, critical below 6, 2 per day.**
Nothing enters the town, so the food only goes down: `24 - 4 × 2 = 16`
after the four day boundaries inside the cycle (ticks 96, 192, 288 and 384),
and `24 - 5 × 2 = 14` once the closing tick 480 opens Day 6. A player who
acts 40 to 60 times spends 40 to 60 units on top of that, so the food ends
the run **low but not empty** for a careful player and **gone** for an
explorer who wanders. The threshold of 6 is roughly three days of decay: the
player is warned before the town starts to starve, but the warning arrives
exactly when the player has already spent the margin.

**`RES_MEDICINE` — 10 units, 1 per action, critical below 3, 1 per day.**
The mine stores hold the only stock of medicine and antitoxin, and the mine
is closed. Ten units at one per action is ten treatments: enough to see the
illness through, not enough to treat everybody. Below 3 the remaining doses
cannot cover the sick, which is the point where the cure path becomes a
race against the decay.

**`RES_FUEL` — 8 units, 1 per action, critical below 2, 1 per day.**
The oil of the mine drives the **calcination furnace where the vaccine
sample is prepared** and the **gas lamp of the hospital** where the sick
are kept. It is not a generic expense: it is the provision that *enables a
concrete action*, the `"prepare_sample"` one. Eight units is eight
preparations, so the sample can be prepared twice over before the stores
run dry, and below 2 the furnace cannot be kept alight. Because the oil
comes out of the mine, sealing the shaft does not only close the source of
food: it closes the source of the cure as well.

### The rules

| Rule | Behaviour |
|---|---|
| **Cost** | A resource is charged `per_action` per action. Waiting is free. |
| **Daily decay** | Every resource loses `daily_decay` when the clock **crosses a day boundary** — from tick 95 to 96, from 191 to 192, and so on. Never per tick, so one crossing is always one day. The closing tick 480 opens Day 6 and applies the fifth decay. |
| **Critical** | A resource is critical when its amount falls **strictly below** `critical_at`. The actions it gates then cost **double** (`CRITICAL_COST_MULTIPLIER = 2`): the town is short of everything and has to make do with worse material, walk further and work longer. |
| **Depleted** | A resource that reached **0** refuses the actions it gates outright: the action fails with `InsufficientResourcesError`, and **neither the tick nor the provisions are consumed**. |
| **Clamping** | An amount never goes negative. It is clamped to 0. |
| **Daily spending** | `ResourceState.spent_today` records what the player spent today, so the HUD can show "food 24 → 18 (−6 today)". It is **reset** when the day crosses. The decay is not counted in it: the town eating is not the player spending. |

### Where the code lives

| Piece | Module |
|---|---|
| The specifications, the state and the rules | `core/resources.py` |
| The application of the decay and the spending | `core/world.py` (`WorldSim._apply_day_crossing`) |
| The content model and its validators | `content/schema.py` (`ResourceSpec`) |
| The authored numbers | `content/base/resources.json` |
| The GDScript mirror | `game/autoload/game_state.gd` |

---

## Test Credentials

**N/A (no authentication system).**

Aldermere is a single-player, offline game. There is no login screen, no user
account, no password and no server-side session. The game runs entirely
locally from the exported client, and the save file lives on the player's own
machine (`user://savegame.json`).

This is stated explicitly here so that a reviewer does not read the absence of
credentials as an oversight: there is genuinely nothing to authenticate
against. The only credentials that exist anywhere in the project are the
optional API keys used at **build time** by the content generator
(`OPENAI_API_KEY` / `ANTHROPIC_API_KEY`, declared in `.env.example` and
excluded from version control by `.gitignore`). Those keys are not required to
install, test, build or play the game.

---

## License

MIT. The full text lives in the `LICENSE` file at the root of the repository.

## Acknowledgements

- **Kenney.nl** and the **LPC** asset libraries for the tile and sprite art
  used by the Godot client (CC0).
- **Google Fonts** for the UI typeface (SIL Open Font License).
- The **Python**, **uv**, **pytest** and **Ruff** open-source communities, and
  the **Godot Engine** contributors.
- The reviewers of the "Máster de Desarrollo con IA" programme, whose brief
  defined the six points this README is structured around.
