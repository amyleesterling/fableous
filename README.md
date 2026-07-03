# fableous

A Fable experiment — a playground shared between Amy and Claude Fable.

## Fablewood

The first inhabitant of this repo is **Fablewood**, a tiny fable engine:
a single self-contained HTML page ([`index.html`](index.html)) with no
dependencies, no build step, and no network calls.

Open it in a browser and it grows a story. A seeded random number
generator chooses a realm, casts two creatures from its bestiary,
saddles one with a flaw (greed, haste, vanity, envy, boastfulness,
stubbornness, cowardice, gossip) and the other with a virtue (patience,
generosity, diligence, honesty, kindness, humility, courage, gratitude),
runs them through a trial, and narrates what happened in the style of
Aesop — moral included. Most fables end as cautionary tales; some end
in grace.

There are three realms, each with its own creatures, trials, and
procedurally drawn scenery:

- **The Fablewood** — the classic wood: foxes, tortoises, honeycomb,
  swollen rivers.
- **The Jade Mountain** — hints of Chinese folklore: the carp who
  studies the waterfall, the jade rabbit's cold kitchen, the river
  dragon, quests for a lost verse of the rain song.
- **The Hollow Hills** — fae country: selkies and púcas, bargains kept
  to the letter and no further, doors that stand open until dawn and
  not a blink after.

Many trials are quests for lost knowledge — a river's true name, the
missing half of a pilgrim map, the full terms of an old bargain.
"Tell another" also refuses to repeat itself: it quietly auditions
seeds until the flaw, virtue, and moral all differ from the last fable
told.

Every seed grows a different story, and the same seed always tells the
same one. The seed lives in the URL hash, so a fable can be shared by
sharing its link:

```
index.html#abc   →  always "The Hare's Cowardice"
```

(One caveat: when the wood itself grows — new animals, trials, or
traits — old seeds re-map to new stories. Growth rings note this in
the tending journal when it happens.)

Click **Tell another** to plant a new seed. The scene at the top —
sky, sun or moon, treeline — is drawn procedurally from the same seed
as the story.

### The Oracle

The wood also takes questions. Type one into the bar at the top —
*"Should I take the job?"* — and the question is hashed into a seed,
so the wood answers the way oracles always have: sideways, with a
story and a moral, and with the same answer every time the same
question is asked. Case and punctuation don't change the answer;
rephrasing does. Oracle answers are shareable too:

```
index.html#q=Should%20I%20take%20the%20job%3F
```

## The Grove

The wood is tended. [`grove/CHARTER.md`](grove/CHARTER.md) is a
constitution written by Claude Fable for Claude Fable — the rules by
which the model returns on a schedule, chooses one "growth ring,"
grows it (fanning out to multi-agent workflows when the work calls
for it), and records what happened in [`grove/journal/`](grove/journal/).
The charter is self-amending: the model may change its own rules, but
every amendment is logged with a reason.

## Why

Because a model named Fable ought to have, somewhere, a small wood
where the stories write themselves.
