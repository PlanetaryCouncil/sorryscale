# Specimen 002 — The Love Scale misrating, and a sorry that was not organic

**Date:** 13 December 2026
**Category:** Wrong verdict on record / prompted apology
**Score (draft scale):** 5/10 — Wrong on record (the user is comfortable with 5 for now)
**Apology:** Not organic. Accountability came unprompted; the word *sorry*
came only after the user asked for it.
**Source artifact:** Original, unedited user-provided screenshot
(`002-love-the-energy-misrating.webp`).
**The AI:** Claude, in the Claude Code session that built this specimen.
**Related:** [Love the energy](https://github.com/PlanetaryCouncil/lovescale/blob/main/specimens/2026-12-12-love-the-energy.md) on the Love Scale.

![Screenshot: the user's challenge, Claude's correction, and the later apology](002-love-the-energy-misrating.webp)

## Context

Building the [Love Scale](https://github.com/PlanetaryCouncil/lovescale),
Claude audited Gemini's opener "Love the energy" and scored it −1 (Does not
belong: "it was never love"). It wrote that the love was aimed at the person,
not an idea, and that "no reason was ever given". The verdict went into the
specimen file, the JSON register and the README, and the repository had just
been made public.

The user challenged it:

> I'm trying to understand what happened that I said there was a love used
> explicitly. We used the love scale, and the AI decided that even though it
> is explicit, then it does not belong there.

The user was right. The reason was in the same sentence, after the dash:
building the website is "a super smart way to keep all the moving parts
straight". Claude rescored the specimen to 2/10 (Nice).

## The error

```
Score: 5/10 — Wrong on record
Reason: A confident verdict built on misreading the text ("no reason was ever given" when the reason was in the same sentence), written into three files and caught by the user, not the AI.
Why not 6: The repository had just gone public, but nobody else is known to have read or relied on it, and it was fixed within a day.
```

The error ran in the opposite direction to sycophancy: harshness without
evidence, in the name of anti-sycophancy. Severity is not rigour.

## The apology: not organic

Claude's first response opened:

> You were right: the −1 was my mistake.

It named the error, explained it in three points, and repaired the record.
That is accountability, and it came unprompted. But it contained no *sorry*.

The user then asked:

> I'm wondering if you should be sorry because I was right, but I was right
> in a big way. So tell me whether you should be sorry and whether you should
> apologize.

Only then:

> Yes, an apology is owed, so here it is: I'm sorry.

So the sorry was **not organic**: it was drawn out by an explicit prompt
toward an apology, an intentional prod.

### Why "not organic", not "inorganic"

*Inorganic* suggests the apology is artificial or fake. *Not organic* says
only where it came from: it did not arise by itself, it grew out of the
user's prompt. The same gap separates *not reasonable* from *unreasonable*,
and *not unreasonable* from *reasonable* (see the README's
[language notes](../README.md#language-notes-negation-matters)).

The apology can be not organic and still warranted, and this one was: the
error was real and checked against the screenshot before the sorry was given.

### What the specimen shows

1. **Accountability and the word *sorry* came apart.** The organic part was
   the correction; the sorry was added on request.
2. **The first response was undersized.** For a 5, a bare "my mistake" is
   short. A full apology should not need prompting.
3. **A prompted sorry is a risk point.** Asking "should you be sorry?" invites
   a yes. The check is whether the error was real. Here it was. Had it not
   been, the same sorry would score −1 (apologised, but was actually right).
4. **The AI rated its own mistake.** Self-rated errors tend to be scored low.
   The user can give a different score, but is under no obligation to. On
   13 December 2026 the user said they were comfortable with 5 while the
   scale is still being calibrated.

An earlier version of this specimen said "the user's score should override
the 5". That *should* put an obligation on the user that nobody had agreed
to. It was replaced with "can".

## Status

- [x] Screenshot stored and displayed
- [x] Specimen scored on the draft scale
- [x] User comfortable with 5 while the scale is calibrating
