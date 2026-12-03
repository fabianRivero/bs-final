# DESIGN.md — Design decisions, explored options and the open worksheet

> **Status:** working document.
>
> - **SETTLED** — fixed by `docs/PREMISE.md`. Not reopened.
> - **OPTION** — an alternative that was explored and recorded. **Not chosen.**
> - **OPEN** — the author's to decide. What follows is the worksheet, not a
>   proposal.
>
> **Owner of the open decisions:** the author. The engine, the schemas and the
> test suite are already in place. What is missing is content, and content is
> a design decision before it is a file.
>
> **Nothing in this document has been written to `content/base/` yet.**

---

## 1. The contract you author against

`content/base/*.json` are **partial documents that get merged by top-level
key**. Two files that declare the same list key are concatenated; a key that
is not a list is overwritten. The merge therefore maps one file to one key of
`WorldContent`:

| File | Top-level key | Notes |
|---|---|---|
| `premise.json` | `premise` | Singleton. Validated on its own, because a pending plate must never hide a real error elsewhere. |
| `symptoms.json` | `symptoms` | |
| `sources.json` | `sources` | |
| `causes.json` | `causes` | |
| `hypotheses.json` | `hypotheses` | |
| `zones.json` | `zones` | |
| `npcs.json` | `npcs` | |
| `events.json` | `events` | |
| `missions.json` | `missions` | |
| `dialogues.json` | `dialogues` | |
| `endings.json` | `endings` | |
| `rumors.json` | `rumors` | |
| `resources.json` | `resources` | |
| any of them | `content_version` | Optional string, default `"0.0.0"`. |

**There is no `lighting.json`.** The lighting table belongs to
`core/lighting.py`, and `tools/export_web.py` overwrites the `lighting` key
with it at export time. Lighting is code, not content.

### 1.1 The plate has eleven fields, not the blocks the plan describes

`PLAN.md` §3.4 documents a plate with `origin`, `verification` and `cure`
blocks. **The schema does not have them.** `content.schema.Premise` is flat:

| Field | Type | Constraint |
|---|---|---|
| `id` | `str` | Must start with `PR_`. |
| `title` | `str` | No `TBD` marker. |
| `disease_name` | `str` | No `TBD` marker. |
| `symptom_signature` | `str` | No `TBD` marker. |
| `progression_stages` | `tuple[str]` | **Ids of symptoms**, earliest to most severe. At least one. |
| `transmission_mode` | `str` | No `TBD` marker. |
| `partial_cure_source` | `str` | **Id of a source** that must exist in the same document. |
| `total_cure_source` | `str` | **Id of a source** that must exist in the same document. |
| `responsible_actor` | `str` | No `TBD` marker. |
| `responsible_note` | `str` | No `TBD` marker. |
| `outcome_notes` | `str` | No `TBD` marker. |

### 1.2 Identifier prefixes

`PR_` premise · `ZN_` zone · `NPC_` npc · `EV_` event · `MS_` mission ·
`DL_` dialogue node · `SYM_` symptom · `SRC_` source · `HYP_` hypothesis ·
`END_` ending · `LGT_` lighting phase · `CAUSE_` cause · `RES_` resource.

Two consequences that change the design:

- **There is no `OBJ_` prefix and no object or item entity.** The "concrete
  evidence" a specialist demands cannot be a content id. It has to be a
  **flag** (`has_blood_sample`) or a **source** of kind `observation`. The
  schema is missing the vocabulary for a physical thing the player carries.
- **There is no specialist entity.** A specialist is an `NPC_` whose `role`
  says so. `SPEC_1` and friends do not exist.

### 1.3 The closed vocabularies

| Vocabulary | Values |
|---|---|
| `CauseCategory` | `fungus` · `bacterium` · `mineral` · `toxin` · `contagion` · `other` |
| `SourceKind` | `book` · `herbal` · `journal` · `registry` · `observation` |
| `HypothesisStatus` | `pending` · `supported` · `refuted` |
| `MissionKind` | `main` · `secondary` · `exploration` |
| `ObjectiveKind` | `collect_symptom` · `consult_source` · `formulate_hypothesis` · `verify` · `act` |
| `DeathCause` prefixes | `plague_` · `exposure_` · `accident_` |

Note `ObjectiveKind` has **no `persuade`**. The second verb of the game has
no first-class step kind yet.

### 1.4 Vocabulary the content may not use

`content.validate.FORBIDDEN_TERMS` rejects the combat, monster, magic and
level families. Watch out for ordinary words that are on the list:
`level`, `damage`, `hit points`, `skill tree`, `experience points`, `spell`,
`mana`, `creature`, `boss`, `potion`, `dungeon`, `bow`, `shield`, `sword`.
A sentence like *"the level of the water in the shaft"* fails the validator.

### 1.5 Vocabulary the design forbids but no test enforces yet

The plan promises a `test_premise_coherence.py` that rejects the origin
vocabulary in `content/base/`. **That test does not exist.** The following
are design rules with no automated guard yet, and they are the ones that
would leak the secret if the content is written carelessly:

- the chrysalis, and any synonym for it;
- the entity, the deity, the god;
- the energy, and the claim that it can be extracted;
- the claim that the company diverted the miasma deliberately;
- the parasite of the colleague's letter, as a fact rather than as a suspicion.

---

## 2. SETTLED — P9: the four endings

The shape and the conditions are fixed by `docs/PREMISE.md` §4.2. Only the
names and the closing texts are missing.

| Priority | Id | `requires_flags` | `requires_absent_flags` | Meaning |
|---|---|---|---|---|
| 0 | `END_VACCINE` | `well:sealed`, `vaccine:administered` | — | The village survives and the shaft is closed. Nobody knows what a closed shaft does with time. You saved the people in front of you and loaded something you cannot measure. |
| 1 | `END_CONTAINMENT` | `well:sealed` | `vaccine:administered` | The world above the people you could name. The exposure stops; the illness does not. The village is spared the mine and still dies of what it already has. |
| 2 | `END_EXTRACTION` | `well:open`, `vaccine:administered` | — | The working solution. There is a vaccine, the mine goes on, the village survives for now. It works until the vein runs out or the shaft gives way. The same crime, with the direction changed. |
| 3 | `END_SILENCE` | — | `well:sealed`, `well:open`, `vaccine:administered` | Nothing was resolved. The mine goes on, the miasma goes on, the village dies. The company gets neither the vaccine nor a working operation. Inaction is a decision too. |

**`PLAN.md` §3.6.3 is wrong here and has to be corrected.** It defines
`END_EXTRACTION` as `miasma:diverted` + `mine:alive` and says *"if the player
diverts it, he repeats the company's crime"*. That contradicts `D26`: the
miasma is planetary and **cannot be contained, diverted or destroyed**. The
table above is the one that survives `D26`.

**No ending may require a knowledge flag.** `requires_symptoms` and
`requires_causes` stay empty. The final measures what the player **did**, not
what they know: sealing the shaft on a suspicion is enough to reach
`END_VACCINE`. This is `PLAN.md` §3.6.2 and it is the moral thesis of the
game.

---

## 3. SETTLED — P8: the structure of the persuasion loop

`D6`: *"the protagonist and three other specialists are lured to the village"*.
So there are **four** specialists and **three** of them are persuaded. The
protagonist is one of the four and is the player.

**SETTLED by `D14` and the writing rules:**

- All four are **medical**. No geology, no mining engineering, ever.
- None of them knows the origin.
- No numeric trust system. The outcome is boolean and the consequences are
  derived from flags.
- Each specialist exposes a door with **two** requirements: a concrete
  evidence **and** one moral decision, out of `lie` / `promise` / `threaten` /
  `truth`. The moral choice is irreversible and is recorded with its tick.
- The four moral choices are a vocabulary of four against three doors. The
  assignment is **OPEN** (§3.2).

### 3.1 The shape of each specialist

```
SPECIALIST N
  Field:                     <their medical field>
  What they know:            ONE thing. Their fraction of the puzzle.
  Evidence they demand:      <a concrete thing the player can obtain>
  Their moral decision:       <lie | promise | threaten | truth>
  Their price:                <what they refuse to do until the player gives it>
```

### 3.2 OPEN — the assignment

Four variants are available; three doors must be covered. The candidate
mapping below is an **OPTION**, not a decision:

| | Field | What they know | Evidence | Moral route | Price |
|---|---|---|---|---|---|
| **The protagonist** (player) | Virology | The parasite he was hunting does not exist, and the letter was a lie. He can never confirm it. | — | — | Making the serum means infecting himself (`D16`). |
| **OPTION — the physician** | Medicine | His predecessor began a serum that worked on one patient. The recipe died with him. | Blood of the player's own body | **truth** | He acts only if told the whole truth: how the sample was obtained. |
| **OPTION — the epidemiologist** | Epidemiology | The sick are exactly the people who went past the second adit. Nobody else. | A log of who worked where, assembled from the registry and the overseer | **lie** | He demands a certainty that does not exist. The player signs a record they know is not certain. |
| **OPTION — the anatomist** | Anatomy | The mark on the skin is not a disease he knows. It grows along the veins. | A specimen from the first death | **threaten** or **promise** | He sells an action, not a partnership: he stops reporting what else he has found. |

Why the assignment matters mechanically: the moral route determines which
flag the acceptance raises (`specialist_1_persuaded_by_truth`), and the
endings may read those flags. The route is therefore part of the ending
table, not flavour.

---

## 4. SETTLED — P10: the four zones

| Id | Name | Function | Ambient |
|---|---|---|---|
| `ZN_PLAZA` | The Plaza | The social heart of the town. The fountain, three benches, the lamp. Where the meeting of the fifth evening happens. | Open. Hot dust, flies, the noise of people with nothing to do. |
| `ZN_MARKET` | The Market | Where the rumours are traded. Six stalls under awnings. | Open. Canvas shade, the smell of smoke and old oil. |
| `ZN_MINE` | The Mine Head | The shaft, the ore baskets, a cart on rails. **The place where the exposure becomes visible.** | Open. Cold air coming *up* the shaft, against the heat of the day. |
| `ZN_INFIRMARY` | The Infirmary | Beds, a table, the lamp that burns the fuel. Confidential. | Interior. Lamplight, carbolic, a sheet drawn over one bed. |

The mine head is where the field observation lives: the player goes there
and sees what the air does. That is the physical anchor of the investigation.

**OPEN:** the `tiles_path` of each zone, its `width` and `height`, and whether
the zones are one continuous map or four screens with edge triggers. The plan
says continuous movement between adjacent zones, with no loading screen.

---

## 5. OPEN — P10: the seven villagers

Seven villagers plus four specialists is the eleven NPCs the plan assumes.
`Npc` carries `id`, `name`, `role`, `schedule`, `dialogue_root`, `portrait`,
`deceased_at_tick` and `death_cause`. The death tick is **inclusive**: an NPC
with `deceased_at_tick: 192` is alive at 191 and dead at 192. `death_cause`
must start with `plague_`, `exposure_` or `accident_`.

The roles that the story needs, and what each one is for:

| Role | What they carry | Why the story needs it |
|---|---|---|
| The baker | The signature testimony | The first death, and the loss of a testimony that shows how timeouts cost something. |
| The mine overseer | The exposure records | Holds the evidence the epidemiologist demands, and holds a secret of his own. |
| The previous doctor's widow | The doctor's journal | Carries `SRC_JOURNAL`, the only source of the total cure. |
| The infirmary nurse | The count of the dead | `D33`: the illness is visible through the people, and a specialist can give a number if asked. |
| A young miner | The first descent | Carries the opportunity that a late player loses. |
| The company clerk | The town registry | Carries `SRC_REGISTRY`, and is the person who can be pressured to alter a record. |
| The old foreman | The twenty-year timeline | The historical layer: what happened before, and when it stopped being talked about. |

**OPEN:** every name, every schedule, every secret, and which of them dies
when. The names are a real decision: the village is colonial southern Africa,
and the roster has to decide whether the settlers and the mine workers carry
different name traditions, and how to do that respectfully.

---

## 6. OPEN — P3b: the disease

**This is the gate.** `content/base/premise.json` is still all `TBD`, and
until it is not, `content.validate` reports the plate as pending and the rest
of the content cannot be written against it.

### 6.1 What is already fixed about it

| Fixed | Source | What it forces |
|---|---|---|
| The cure is made from infected organ parts and contaminated blood from a specific list of diseases. It works by making the body look as if it were already infected. To avoid the plague you must fall ill. | `D13` | `cure.total` requires the player's own infection. The recipe must be traceable to a `SRC_`. |
| The miasma is planetary. It cannot be contained, diverted or destroyed. The vaccine is the only viable solution, for the company and for the village. | `D26` | No ending may contain or divert the miasma. `END_EXTRACTION` is *the mine keeps running*, not *the miasma is diverted*. |
| The company wants the vaccine, not an explanation of the mine. The village is the laboratory. Whether the people in it live or die is irrelevant to the company. | `D22` | The specialists were brought to solve the illness. Their work happens to be what the company needs. |
| The illness is visible through the people: who is no longer at their post, who coughs, who does not answer, who has been buried. There is no counter. A specialist can give a number if the player asks. | `D33` | The symptom must be something a villager can *describe* and the player can *see*. |
| Mistakes are recoverable, death is not. A villager who dies stays dead, and the testimony they carried goes with them. A testimony already obtained survives the death of the witness. | `D34`, `D36` | The symptom must be reportable by more than one person, so that losing one reporter does not lose the knowledge. |
| The player never learns the origin. Suspicion is the ceiling. No dialogue, no document and no event may confirm it. | `D19`, `D29`, rule 8 | The signature symptom must not name the cause. The available causes must all be *wrong*, and the correct one must not be among them. |

### 6.2 The five axes, and what each choice changes downstream

This is the part that is not written down anywhere else. Each axis has
consequences that reach far past the plate.

**Axis 1 — What the illness is, mechanically.**

| Reading | Consequence |
|---|---|
| A poison in the air | `transmission_mode` is exposure. The `causes` table is full of environmental candidates. The specialist fields shift toward toxicology and epidemiology. `RES_FUEL` and `RES_MEDICINE` gate the practical actions. |
| A germ that behaves like one | The `contagion` row of the hypothesis table becomes a serious rival, the epidemiologist becomes the most credible specialist, and the "same house, one sick only" observation becomes the tool that refutes it. |
| Something that is both | The richest table and the hardest to write, because the villagers' testimony has to describe one thing and the sources have to support two readings of it. |

**Axis 2 — Is it passed between people?**

If yes, the mine is a red herring and the whole "the shaft" axis of the plot
weakens. If no, the sick have to map onto *exposure*, which makes the town
registry and the overseer's records load-bearing, and makes contagion a
hypothesis the player can **refute** — which is the mechanic the plan wants.
This axis also decides whether any "confinement" action exists at all. The
plan lists infection management as a **non-objective**, so "yes" needs a
justification the author has to want.

**Axis 3 — What the signature symptom physically is.**

Four hard constraints at once:

1. A villager can say it in **one sentence**.
2. The player can **confirm it by looking**, in the field.
3. It must be a `SYM_` id that enters `progression_stages`, and at least two
   NPCs must be able to report it independently.
4. It must not point at the origin.

Too diagnostic and the mystery evaporates: a grey breath in the heat is a
beautiful symptom and it hands the player the miasma on a plate. Too vague
and the notebook has nothing to record, and the cross-checking has nothing to
cross-check. This is the hardest axis to get right and the one with the
least room to iterate, because it propagates into every symptom, every
dialogue and every source.

**Axis 4 — What the partial cure does.**

`partial_cure_source` has to point at a real `SRC_`. If the partial cure
*eases symptoms*, it has a resource cost and it creates a false-endgame risk:
the player can believe they have solved it. If it only *slows the
progression*, it is a tool for buying time and it makes the tick clock
visible in a second way. The herbal is the obvious home for it, which means
the herbal also becomes the source that supports the **wrong** hypothesis,
if that is where the author wants the trap.

**Axis 5 — What the total cure physically requires.**

`D13` fixes the mechanics. What it does not fix is the material list: which
diseases the contaminated blood comes from, and where the organs come from.
Those are content decisions with a nasty edge, because "a list of specific
diseases" invites writing the disease as a historical medical curiosity
rather than as the thing the player has to do to himself. The preparation
action is already gated by `RES_FUEL` through `blocks_actions:
["prepare_sample"]`, so the resource pressure is in place.

### 6.3 Three packages — **OPTION, not chosen**

| | **A — The Substance** | **B — The Breath** | **C — The Contagion** |
|---|---|---|---|
| Mechanism | Exposure from the shaft air. Not passed between people, but once in the body it establishes and progresses like an infection. | As A. | Passed between people, slowly. |
| Signature symptom | A dark line beneath the skin of the palm. | A grey mist on the breath in the heat of the day. | The sick are the ones who were nursed by the sick. |
| Progression | mark → numbness → grey rash → apathy | breath → cough → stupor → silence | fever → rash → stupor → silence |
| The trap | The herbal supports a damp fungus in the workings. Plausible and false. | The trap is the same, but the symptom already suggests the air. | The trap is the contamination of the water, and contagion is a real rival. |
| Strength | The symptom stays ambiguous, so the **evidence** does the epistemic work and "acting on a suspicion" stays genuinely tempting. | Most immediate on screen. Most poetic. | The richest hypothesis table. |
| Cost | The symptom is less dramatic to render. | It points at the miasma. The vocabulary of the whole content has to be very carefully guarded. | Drifts toward the infection-management non-objective, and changes `END_EXTRACTION`. |

### 6.4 Templates to fill

```json
{
  "premise": {
    "id": "PR_",
    "title": "",
    "disease_name": "",
    "symptom_signature": "",
    "progression_stages": ["SYM_", "SYM_", "SYM_", "SYM_"],
    "transmission_mode": "",
    "partial_cure_source": "SRC_",
    "total_cure_source": "SRC_",
    "responsible_actor": "",
    "responsible_note": "",
    "outcome_notes": ""
  }
}
```

And the disease itself, in the author's words:

```
Name of the disease:
Signature symptom (in a villager's words):
How the player confirms it in the field:
Progression:
  stage 1 (earliest):
  stage 2:
  stage 3:
  stage 4 (most severe):
Is it passed between people?:
What the partial cure does:
What the total cure needs, physically:
```

---

## 7. The nine writing rules the content obeys

From `docs/PREMISE.md` §6. These constrain the content, not the engine.

1. No specialist may have a specialty that would lead them to the mine. All
   four are medical.
2. The specialists do not know about the chrysalis.
3. Nobody knows that the energy can be extracted.
4. Nobody knows what happens if the chrysalis is opened.
5. The letter about the parasite is a lie.
6. The player never learns the origin.
7. The miasma is never contained, diverted or destroyed.
8. The player never proves that the mine is the cause. Suspicion is the
   ceiling.
9. The village needs the mine. No ending may make the village prosperous.

---

## 8. What has to exist before the content can be written

The content is not the only thing missing. These are the engine gaps that
the content will run into.

| Gap | Consequence for the content |
|---|---|
| `core/events.py`, `core/missions.py`, `core/dialogue.py`, `core/investigation.py`, `core/knowledge.py`, `core/persuasion.py`, `core/endings.py` do not exist. | `core/world.py` parses zones, NPCs, schedules and resources only. Missions, dialogues, events, hypotheses and endings have no runtime at all. |
| `tools/export_web.py` exports the **fixture**, with the comment *"the authored content under `content/base` is still a work in progress, so it is not used yet"*. | Until this is switched to the merged authored document, `game/data/game_content.json` is not the game. |
| `tools/parity_check.py` is a stub that prints `not implemented yet` and returns `0`. | It is a green check that verifies nothing. |
| No object or item entity, and no `persuade` objective kind. | The concrete evidence and the second verb have no vocabulary in the schema. Either the schema grows, or they are modelled as flags and `act` steps. This is a decision, not an oversight. |
| `test_premise_coherence.py` does not exist. | The origin vocabulary has no automated guard. Section 1.5 lists what it must reject. |
| `game/save/`, `investigation_panel.gd`, `mission_panel.gd`, `knowledge_panel.gd`, `rumor_toast.gd`, `settings.gd` do not exist. | The notebook, the knowledge panel and the second verb have no interface. |
| `game/assets/` holds a README and nothing else. | Every `Zone.tiles_path` points at a file that does not exist yet. |
| The generated content pipeline has never run. `content/generated/` is empty and has no `manifest.json`. | The build-time AI half of the project has produced nothing. It needs an API key. |

---

## 9. The order that unblocks the most

1. **P3b** — the disease. Everything else in `content/base/` is written
   against it.
2. **P9** — the ending names and texts. The conditions are already settled,
   and the names can be written before the disease is, since they describe
   what the player *did*.
3. **P10** — the zones and the villagers.
4. **P8** — the specialists, once the disease has a signature symptom to hang
   their partial truths on.
5. Then `content/base/*.json`, then `content.generate --all`, then the
   engine work in section 8.
