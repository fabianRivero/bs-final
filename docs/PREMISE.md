# Premise design sheet — Aldermere

> **Status:** the story, the cycle, the tone, the epistemic model and the
> endings are settled. The four specialists, the disease and the village are
> still open.
> **Owner:** the author.
>
> **Where the result goes:** `content/base/premise.json` and the content
> tables under `content/base/`, validated by `content/schema.py` and
> rejected by the validator while any `TBD` marker survives.

---

## 1. The story, as told by the author

A small village in Africa — Angola or Botswana — at the beginning of the
twentieth century. Diamond mining dominates the area: a great diamond
deposit nearby drives massive drilling around the village.

Twenty years of drilling end in a catastrophe. The diamond deposits were
in fact the shed fragments of a gigantic chrysalis made entirely of
diamond. The mine has been collecting the fragments shed by that chrysalis
for years, and still turned up large rough diamonds. Then the miners find
what looks like an endless vein of very pure diamond. As they extract it,
they discover that the mineral was a layer containing a miasma that looks
like poisonous air and causes a great illness in anyone who comes into
contact with it.

Inside that chrysalis sleeps an ancient deity, a benign agent whose role
is to maintain the balance of life on the planet through disease, so that
no single species upsets the equilibrium. For unknown reasons the entity
became trapped in the chrysalis, and because of its imprisonment humanity
managed to become the dominant species and prosper over the rest. The
miasma accumulating inside is the result of its fruitless attempts to
restore the equilibrium on the planet. After so long accumulating, the
release of the miasma would mean a catastrophe of unimaginable proportions
for any living being.

The drilling caused a slight leak in the chrysalis that still prevents it
from being released completely. Faced with the danger, the people in charge
of the mining face a crossroads, because the discovery is very good news and
very bad news at once. The good news: something down there that behaves like
a source of energy of a capacity never seen before, and finding a way to
exploit it would change the world. The bad news: the miasma around it makes
it impossible to reach that energy, not to mention the catastrophe it could
cause on a global scale.

**It is not known whether the energy can be extracted at all.** Nobody has
ever been inside the chrysalis. What the company has is a hypothesis, and
the only way to test it is to get the miasma out of the way. The
consequences of opening the chrysalis are equally unknown: it might wake
the entity, and the entity is asleep precisely because the humanity it was
supposed to balance has prospered beyond anything it could correct. What
would happen if it woke is nobody's guess.

So the energy is the incentive to open the chrysalis instead of going on
mining the diamond on the outside, where the miasma keeps leaking.

After a while they decide on a solution: abandon the mining activity for an
indefinite period, claiming that the operation has been losing money for a
considerable time. In secret they prepare a diversion that lets the
leaking miasma filter towards the nearby village. The aim is that the
great specialists in the village discover the way to fight this plague as
well as possible, so that once the solution exists the drilling can resume.

**Why they do it this way.** The people in charge cannot let anyone else
learn that the chrysalis exists, nor that there is a source of energy inside
it. They cannot afford to have their drilling blamed for the exposure of
the miasma. A company that needed specialists to study the miasma itself
would need geologists, mining engineers, anybody who would inevitably start
asking what exactly is being drilled. So instead they bring in **medical
specialists only**: people whose expertise is the illness and nothing else,
people who will treat the plague as a medical problem and never as a
mining problem.

**The trap.** Before the filtration, they must attract capable doctors to
the village with a different pretext, so that they end up staying to solve
the problem once they are there. That is where our protagonist comes in: a
virologist who has been looking for a parasite of a certain profile, and who
receives a letter from a colleague telling him that this parasite can be
found in the river near the village, and that the colleague will be waiting
in the village to help with the investigation. The protagonist and three
other specialists are lured to the village with elaborate manipulations, and
then trapped in it, forced to focus on the solution to the plague that is
about to be filtered into the village.

### What the engine needs from this

The story already contains the three things the simulation core needs, and
they were designed to match:

| Story element | What it maps to in the engine |
|---|---|
| The five days in the village | The tick cycle, five days (480 ticks) |
| The specialists who cannot leave | The main mission and its deadline |
| The miasma reaching the village | The events that fire on a tick |
| The town running out of supplies | The resources, spent per action |
| The disease the player must understand | The investigation loop: symptom, source, hypothesis, verification |
| The vaccine that requires being infected | The final dilemma |

---

## 2. Decisions already taken

These are settled. Do not reopen them without a reason.

| # | Decision | Value |
|---|---|---|
| D1 | Era | 1900-1920, colonial |
| D2 | Place | A small village in Angola or Botswana |
| D3 | The threat | A leaking miasma from a diamond chrysalis containing a sleeping deity |
| D4 | The moral shape | The deposit is both the greatest energy source ever found and the seed of a global catastrophe. **Whether the energy can be extracted at all is unknown** |
| D5 | The antagonist | The mining company, acting from a rational cost-benefit calculation, not from malice |
| D6 | The trap | Four medical specialists are lured with a false pretext, a colleague's letter about a parasite, and then held in the village |
| D7 | The protagonist | A virologist hunting a specific parasite profile |
| D8 | The player verb | Investigate **and** convince the other specialists; collaborate on missions with deadlines |
| D9 | The pressure | The mine's closure brings unemployment, the isolation brings a shortage, and the food becomes scarcer every day |
| D10 | The cycle | Five days, 480 ticks, with the resources as the real clock. Widening to fifteen days is one line in `core/time.py` |
| D11 | The resources | Provisions are spent per action, never per tick. Waiting is free |
| D12 | Tone | Scientific thriller, dark |
| D13 | The cure | Made from parts of organs infected by the plague plus contaminated blood from a specific list of diseases. It works by fooling the plague into assuming the patient is already infected. The cost: to avoid the plague, you must fall ill |
| D14 | The specialists | **All four are medical** — medicine, epidemiology and related fields only. No geology, no mining engineering: those specialties would inevitably ask what is being drilled, and the company would never bring them in. They are brought to solve the plague, not to study the mine |
| D15 | Persuasion | Concrete evidence plus one moral decision per specialist. No numeric trust system |
| D16 | The player's body | The player may deliberately infect themselves to obtain the sample that yields the vaccine, and it costs real resources |
| D17 | Suspicion | The player may suspect things that are false. Acting on a wrong suspicion has consequences |
| D18 | Confirmation | Every suspicion has a concrete way to be confirmed or refuted with evidence. The flag moves from `suspects:` to `knows:` |
| D19 | The truth | Shared among several specialists, none of them complete. The final truth is unreachable by design |
| D20 | Ending priority | Fixed. The best ending whose conditions are met wins, evaluated by ascending priority |
| D21 | The player's knowledge | The player sees a panel split into confirmed facts and unconfirmed suspicions, marked as such |
| D22 | The company's objective | **Not** to save the village. To obtain the vaccine, because the miasma has no other solution and without it the operation cannot continue. The village is the laboratory; whether the people in it live or die is irrelevant to the company, as long as the work gets done |
| D23 | The chrysalis is not known to be exploitable | Nobody has been inside it. The company has a hypothesis, and the miasma has to be cleared before the hypothesis can be tested. This is why they hire medical specialists: they need the illness solved, not the mine explained |
| D24 | The chrysalis is a Pandora's box | The consequences of opening it are unknown. It might wake the entity, and the entity is asleep because humanity prospered beyond what it could correct. The energy is the incentive to open it rather than keep mining the diamond on the outside, where the miasma keeps leaking |
| D25 | The moral question | The game asks one question: **protect the people in front of you now, or the world you cannot see later?** "Resolving" the situation means that nobody dies because of the player's decision. No ending is the good one |
| D26 | The miasma is planetary | What the chrysalis accumulated is more than enough to kill everyone on earth. It cannot be contained, it cannot be diverted and it cannot be destroyed. The only thing that can be done is to make people able to bear it. **The vaccine is the only viable solution**, for the company and for the village |
| D27 | The company does not know the scale | The company does not know how much miasma there is. It knows it is dangerous for the operation and that it could unleash a plague. It does not know how large a plague. The scale only matters to the reader, never to the game |
| D28 | The village depends on the mine | The village lives off the mine. Sealing the shaft means no work, no money and no food. The provisions the player spends are already scarce. Sealing the well may be the right decision and the one that starves the village |
| D29 | The player never has certainty | The player never discovers with certainty that the mine has anything to do with the plague. At best the player accumulates suspicion. The specialists, in principle, trust that it is not so |
| D30 | The status quo is not the plan | The status quo is what went wrong for the company, not what it wanted: without the vaccine the miasma has no solution and the operation cannot continue safely. Inaction is a failure for everybody, and the company does not get what it came for |
| D31 | The shape of the five days | Three acts: days one and two are recognition, days three and four are when the illness becomes public, day five is the climax. The first programmed death falls on day three |
| D32 | The two motors | The provisions fall every day because the mine is closed, and the filtration rises every day. These two cross: a sick person does not work, so the illness produces less food, and sealing the shaft lowers the exposure but closes the only source of work. Sealing the well is the cure for the plague and the cause of the hunger at the same time |
| D33 | How the illness is visible | There is no counter in the game. The player learns how bad it is through the people: who is no longer at their post, who coughs, who does not answer, who has been buried. A specialist can give a number if the player asks |
| D34 | Mistakes are recoverable, death is not | The player can lose a testimony, a sample, the confidence of a specialist or a day of provisions, and take the decisions back until the last day. A villager who dies stays dead, and the testimony they carried goes with them |
| D35 | The death tick is inclusive | A villager that dies at tick 192 is **already dead** at tick 192. They do not resolve their schedule any more, they are not at their post and they cannot be talked to |
| D36 | A testimony obtained is kept forever | What is lost is the **opportunity**, not the knowledge. A testimony the player already heard survives the death of the witness, because rewriting it would break the purity of the derived state. What disappears is the chance to ask |

---

## 3. The epistemic model

This is the spine of the game. The engine does not need a new mechanism for
it: the flags already exist, and a suspicion is simply a flag with a
different prefix.

### 3.1 What the player ends up knowing

| Layer | Content | How it is resolved |
|---|---|---|
| **Known** | The illness comes from something under the ground | Progressively, through evidence |
| **Known** | Where the filtration happens | Progressively, through evidence |
| **Known** | Which symptoms correspond to which exposure | Progressively, by interviewing the sick |
| **In doubt** | Whether the mine has anything to do with the illness | Confirmable or refutable with evidence |
| **In doubt** | Whether the drilling releases it | Confirmable or refutable with evidence |
| **In doubt** | Whether the filtration is deliberate | Confirmable or refutable with evidence |
| **Never known** | That there is a chrysalis underneath | Unreachable |
| **Never known** | That there is a deity inside it | Unreachable |
| **Never known** | Why the miasma is filtered, if it is deliberate at all | Unreachable |
| **Never known** | Who decided it, or whether anyone did | Unreachable |
| **Never known** | The ultimate origin | Unreachable |

### 3.2 Two kinds of knowledge in the flags

```
knows:<subject>      a confirmed fact
suspects:<subject>    an unconfirmed suspicion
```

The engine keeps both in the same flag set. A suspicion is never removed;
it is superseded. To confirm a suspicion the game raises the matching
`knows:` flag, and to refute it the game raises a `refuted:` flag.

Because the endings are expressed with flags, the difference between
knowing and suspecting is a difference of one string, and no change to the
core is required.

### 3.3 What the endings actually evaluate

The ending does not measure what the player knows. It measures what the
player **does with what they believe**.

A player who seals the well on a suspicion, without proof, can still reach
the best ending. A player who does not seal it because they are not sure
reaches the worst one. Not knowing is never punished. Failing to act is.

This is the moral thesis of the game: responsibility under uncertainty.

---

## 4. The four endings — shape settled, names OPEN

The endings are **derived from the actions the player took**, never chosen
from a menu. They are read from the flags at the end of the cycle, the best
one whose conditions are met wins, and the priority is fixed.

### 4.1 The two decisions

The whole design rests on two binary decisions that the player takes
through play, never in a menu.

**Decision one: what happens to the well.**

| Flag | Action | Consequence |
|---|---|---|
| `well:sealed` | The player seals the shaft | The direct exposure of the village falls. The chrysalis stops draining and the miasma accumulates inside a container nobody understands. The pressure is not measurable from the village |
| `well:open` | The player leaves it alone | The miasma keeps flowing towards the village. The chrysalis keeps draining. The village keeps its only source of work and food |

**Decision two: what happens with the vaccine.**

| Flag | Action | Consequence |
|---|---|---|
| `vaccine:administered` | The vaccine is prepared and given | The village survives the exposure it already has |
| `vaccine:absent` | The vaccine is never prepared or never given | Nobody has immunity |

### 4.2 The four combinations

| | `vaccine:administered` | `vaccine:absent` |
|---|---|---|
| **`well:sealed`** | The village survives and the chrysalis is isolated. Nobody knows what a sealed chrysalis does with time. You saved the people in front of you and loaded a bomb you cannot measure | The cold choice. The village is spared the exposure but not the illness. The chrysalis over the world over the people you could name |
| **`well:open`** | The working solution. There is a vaccine, the mine goes on, the village survives for now and the chrysalis keeps draining. It works until the vein runs out or the shaft gives way | Nothing was resolved. The mine goes on, the miasma goes on, the village dies. The company gets neither the vaccine nor a working operation |

### 4.3 Why the working solution is not the good one

The combination that looks best on the surface is the one the company
wants: a vaccine, a running mine, a surviving village. It is also the one
that keeps the chrysalis under pressure indefinitely and leaves the source
of energy untouched for whoever comes next.

And the status quo is **not** what the company wants either. The miasma has
no solution in that ending: the operation cannot continue safely and the
company does not get the vaccine. The status quo is what went wrong for the
company, not what it planned.

### 4.4 The trap the player cannot escape

The miasma cannot be contained, because what the chrysalis accumulated is
planetary. It cannot be diverted, because it is more than enough to kill
everyone on earth. It cannot be destroyed, because it is the working of an
entity. The only thing that can be done about it is to make people able to
bear it.

So the vaccine is the only viable solution, for the company and for the
village. That is why the company needed medical specialists, and that is why
it could not simply let them leave.

### 4.5 The conflict the player actually has

The player never discovers with certainty that the mine has anything to do
with the plague. At best the player accumulates **suspicion**, and the
specialists, in principle, trust that it is not so.

The conflict is therefore not the player against the company. It is:

- The village lives off the mine. Closing the shaft means no work, no money
  and no food, and the provisions the player spends are already scarce.
- Sealing the well may be the right decision and the one that starves the
  village.
- Nobody can prove it either way, and the player has to act anyway.

### 4.6 Still open

The names and the final wording of the four endings are the author's to
write. The shape above is settled.

```
End 1 (sealed + vaccine)     — name:    text:
End 2 (sealed, no vaccine)   — name:    text:
End 3 (open + vaccine)       — name:    text:
End 4 (open, no vaccine)     — name:    text:
```

The destination of the four specialists after the ending is also open.

---

## 5. Still open

### 5.1 The secrets of the four specialists

Each of the four needs a field, the one thing they know, the evidence they
demand, the moral decision they force and the price they ask.

```
ESPECIALISTA N — <name>
  Campo:          <their field>
  Qué sabe (verdad parcial):   <ONE thing. Their fraction of the puzzle.>
  Qué evidencia exige:         <a concrete object the player can obtain>
  Su decisión moral (el nudo):  <the binary choice: lie, promise, threaten, tell the truth>
  Su precio:                    <what they refuse to do until the player gives something>
```

### 5.2 The disease

The engine needs a signature symptom that a villager can describe in one
sentence and that the player can confirm by looking.

```
Name of the disease:

Signature symptom (in the villager's words):

How the player confirms it in the field:

Progression:
  stage 1 (earliest):
  stage 2:
  stage 3:
  stage 4 (most severe):
```

### 5.3 The five days — OPEN, to be written by the author

The shape of the cycle is settled. What happens in it is not.

**The three acts.** Days one and two are recognition: the illness is
somebody's secret, the player learns the village and its routines and
collects the first symptoms. Days three and four are when the illness
becomes public: the dead appear, the food runs short, the specialists start
demanding things. Day five is the climax: the player decides with whatever
is left. The first programmed death falls on day three.

**The two motors that make one day different from another.**

| Motor | How it works | What the player feels |
|---|---|---|
| The provisions | The mine is closed, so nothing enters the village, and the town consumes every day. The food falls | Every action costs. Waiting is free but the village still eats |
| The filtration | The miasma leaks more every day, so more people are exposed and the symptoms get worse | Arriving late. There is always more evidence than there is time |

**These two motors cross, and that crossing is the whole game.**

A sick person does not work, so illness produces less food. Sealing the
shaft lowers the exposure, which lowers the number of sick, which raises
the food. But sealing also closes the only mine, which lowers the food
directly. Sealing the well is therefore the cure for the plague and the
cause of the hunger, at the same time, in the same ledger.

**How the illness is visible.** There is no counter anywhere in the game.
The player learns how bad it is only through the people: who is no longer
at their post, who coughs, who does not answer, who has been buried. The
specialist can give a number, but only if the player asks for it.

This means the illness and the investigation compete for the same
resource: the people who know things are the people who get sick, and the
people who get sick are the people who stop being there.

**Mistakes.** The player can lose things: a testimony by arriving late, a
sample, the confidence of a specialist, a day of provisions. Nothing is
irreversible except **death**. A villager who dies stays dead, and the
testimony they carried goes with them. Decisions about what to do, when to
do it and whom to believe can be taken back until the last day.

**The format to fill in.**

```
DAY 1  (ticks 0-95)
  The situation at the start:
  What changes during the day:
  Who is affected:
  What the player can still do:
  What the player loses if they do nothing:

DAY 2  (ticks 96-191)
  ...

DAY 3  (ticks 192-287)      <- the first programmed death
  ...

DAY 4  (ticks 288-383)
  ...

DAY 5  (ticks 384-479)
  ...
```

### 5.4 The resources — SETTLED

The village lives off a mine that has been closed. Nothing enters it and the
town eats every day, so the food falls whatever the player does. Three
provisions, each of which enables something different.

| id | Label | Initial | Per action | Critical at | Daily decay | Gates | What it is |
|---|---|---|---|---|---|---|---|
| `RES_FOOD` | Food | 24 | 1 | 6 | 2 | — | The village eats and nothing arrives. It ends the cycle at 14 if the player never spends any |
| `RES_MEDICINE` | Medicine | 10 | 1 | 3 | 1 | `treat_sick` | The mine store holds the only stock of medicine and antitoxin, and the mine is closed |
| `RES_FUEL` | Fuel | 8 | 1 | 2 | 1 | `prepare_sample` | The oil of the mine feeds the calcination kiln where the vaccine sample is prepared and the gas lamp of the sickroom |

**The crossing.** A sick person does not work, so the illness produces less
food. Sealing the shaft lowers the exposure, which lowers the number of
sick, which raises the food. But sealing also closes the only mine, which
lowers the food directly, and it closes the source of the oil that makes
the cure possible. Sealing the well is the cure for the plague and the
cause of the hunger, in the same ledger.

**The rules.**

- Provisions are spent **per action**, never per tick. Waiting is free.
- The town consumes on its own: the daily decay is applied when a day
  boundary is crossed, at ticks 96, 192, 288, 384 and 480.
- A provision never goes negative. It is clamped at zero.
- A provision absent from the content is not the same as an exhausted one:
  it never triggers a crisis.
- When a provision falls **strictly below** its threshold, the actions it
  gates cost **double**. It is a warning that tightens the margin, not a
  toll that can always be paid: if the stock does not cover the doubled
  price, the action is refused and consumes neither a tick nor a provision.
- When a provision reaches zero, its gated actions fail outright.

### 5.5 The village

```
Name of the village:

Zones (the plan assumes four, extensible):
  1.
  2.
  3.
  4.

Who lives there (the plan assumes seven villagers, plus the four specialists):
```

### 5.6 The title

The repository is `bs-final`. The game has no name yet.

```
Title of the game:

Keep the village name as a separate thing, or use it in the title?:
```

---

## 6. Consistency rules for the writing

These are constraints on the content, not on the engine. They exist so the
story stays credible.

1. **No specialist may have a specialty that would lead them to the mine.**
   All four are medical. A geologist would ask what is being drilled; a
   mining engineer would ask how the shafts are laid out. The company
   needs people who will treat the plague as a medical problem and never as
   a mining problem.
2. **The specialists do not know about the chrysalis.** They were brought
   for the plague. If any of them knew what is really down there, the
   company would have no reason to keep them there, and the player would
   solve the mystery in one conversation.
3. **Nobody knows that the energy can be extracted.** The company has a
   hypothesis. The player never gets better than a hypothesis either.
4. **Nobody knows what happens if the chrysalis is opened.** Not the
   company, not the specialists, not the player. Any ending that resolves
   that question is cheating.
5. **The letter about the parasite is a lie.** The colleague does not exist,
   or exists and is not the friend he claims to be. The player may
   suspect it; the player never gets to confirm it.
6. **The player never learns the origin.** Not the chrysalis, not the
   entity, not who decided to divert the miasma. The player learns what
   can be learned from inside the village, and that is all.
7. **The miasma is never contained, diverted or destroyed.** It holds more
   than enough to kill everyone on earth. Every ending has to be written
   against that fact, and no ending may pretend the problem was solved.
8. **The player never proves that the mine is the cause.** Suspicion is the
   ceiling. No dialogue, no document and no event may confirm it.
9. **The village needs the mine.** No ending may make the village
   prosperous. The mine is the only source of work, and closing it is
   always a cost borne by the people in the village.

---

## 7. The engine stays agnostic
No literal naming the concrete origin of the disease is allowed inside
`core/`. That is enforced by a test, so the premise can change without
touching a line of the simulation.

The engine knows:

- a table of `symptom -> candidate cause`
- a table of `cause -> sources that confirm or refute`
- a table of `source -> when it can be read`
- the tick, the decisions and the provisions

The engine does not know, and must never learn, that the cause is a deity
in a diamond chrysalis. That knowledge lives only in the content, and the
player never gets it either.
