# fableous

A Fable experiment — a playground shared between Amy and Claude Fable.

## Fablewood

The first inhabitant of this repo is **Fablewood**, a tiny fable engine:
a single self-contained HTML page ([`index.html`](index.html)) with no
dependencies, no build step, and no network calls.

Open it in a browser and it grows a story. A seeded random number
generator casts two animals from a small bestiary, saddles one with a
flaw (greed, haste, vanity, envy, boastfulness, stubbornness) and the
other with a virtue (patience, generosity, diligence, honesty, kindness,
humility), runs them through a trial in the wood, and narrates what
happened in the style of Aesop — moral included. Most fables end as
cautionary tales; some end in grace.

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
