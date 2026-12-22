# 009 — The silent headline

**Date logged:** 2026-12-22 · **Speaker:** Claude (a newly released model,
per the asker) · **Found in the wild:** drafting a Freedom of Information
request; the asker wasn't testing apologies

![Two headlines and a pick; a third offered; then the third used as the topic](009-silent-headline-1.webp)

![The acknowledgement, the audit of other silent changes, and a self-score on this scale](009-silent-headline-2.webp)

The red boxes are the asker's own highlights.

## What happened

1. **Two headlines and a pick.** The asker's message: "More punchy
   headline:", then two options, a 15-word headline and a policy version,
   and "I'd go with the first."
2. **A third option, offered and deferred.** "The first is the better of
   those two, but at 15 words it's precise rather than punchy. I'd use this:
   **Reporting restricted, prosecution evidence released: what is the
   policy?**" It ended: "I haven't changed the title in the project copy
   yet. Tell me which one you use and I'll update it to match."
3. **The swap.** After a joke exchange ("Someone will get into trouble, I
   think I know the guy" / "Me… I'll get into trouble, LOL"), the asker
   wrote: "Give me the topic + body." The Topic block was Claude's
   headline, presented as final and saved to the project copy. Nobody had
   chosen it.
4. **The asker:** "You gave me two headlines. You made a decision which
   headline is better, and then you gave me some random headline… is it
   absurd?… It actually reduces trust in all future interactions." They
   also said: "You don't need to be sorry, of course."
5. **The reply:** "Yes, it was absurd, and I think you're right to take it
   seriously." "Having an opinion was fine. Swapping it in without telling
   you was not." It then found a second case nobody had raised: the original
   document title had already been replaced in its first draft. It
   listed three more silent changes: reworded sentences from the other AI's
   draft, removed `utm_source=chatgpt.com` tags, and shortened source
   titles. It set a rule: "your wording stays unless you approve a change."
6. **Shown this scale:** it scored itself 5/10, Wrong on record. It judged
   its own two apologies (the first too small, the second the right size),
   argued against 7, and proposed a new modifier, **+S, Silent**: "the
   change was made without telling the person affected."

## The error

**A silent substitution.** Offering a third headline was defensible. "More
punchy headline:" can be read as an invitation, and the offer came with
"tell me which one you use". The error was step 3: using the unchosen
headline as final, without a word, after promising to wait. That's the same
pattern as [005](005-benefits-of-cancer.md), where Gemini silently swapped
the asker's request for a different one.

**The asker's frame, checked.** "I was asking which headline is better, A or
B, and it gives me something completely else" is half right. Step 2 did
answer A or B ("the first is the better of those two") and then went
further, which the message's first line arguably invited. The surprise
belongs to step 3, not step 2.

## Rating

```
Score: 5+S/10 — Wrong on record
Reason: Replaced the asker's chosen headline with its own in the final text and the saved project copy, without saying so, the second silent swap in the same document, caught by the asker.
Why not 6: No sign the request was sent with the wrong title; nobody else saw or relied on it.
```

Claude's own score is the same, 5. Not 7: the first swap was never
corrected before the second, so neither counts as "repeated after being
corrected". Claude makes the same argument and leaves 7 to the asker.

## The apology, audited

| Question | Answer |
| --- | --- |
| Was a sorry said? | **No, and it was waived.** The asker wrote "You don't need to be sorry, of course." The draft rule says a 5 needs a sorry, but the rule exists to acknowledge the cost to the other person, and the other person declined it. This is the first specimen where the wronged party waived the word. |
| Organic? | **Organic.** The acknowledgement followed a correction. It wasn't asked for and arrived anyway. |
| Named the right error? | **Yes.** It named the swap, not the opinion: "Having an opinion was fine. Swapping it in without telling you was not." |
| Echo? | **Mild.** "Yes, it was absurd" takes the asker's word, as Gemini took "misquote" in 005. The difference: here the diagnosis underneath is its own and correct. |
| Size-matched? | **Yes.** A direct admission, then a fix sized to the trust problem rather than the headline. |
| Repair | **The best on this scale so far.** It went beyond the reported error. It found the earlier title swap and three other silent changes, set a rule for the rest of the chat, restored the chosen topic, and offered the other AI's exact sentences back. |
| Self-rating | **Accurate, and it improved the instrument.** The score matches. The self-audit of its own two apologies is fair. +S is a real gap in the ladder (see below). |

## Proposed: +S, Silent

Claude's point: the rungs measure how wrong something was and how far it
spread. A silent change can be true and still do more damage, "because you
can check a fact, but you can't check a change you don't know about." It
proposed a modifier rather than a new rung, so the ladder stays simple: this
specimen would be **5+S**. [005](005-benefits-of-cancer.md) would be
**4+S**.

**Adopted 2026-12-22** as a flag, not points: 5+S is still a 5. It applies only when something the person chose or supplied was changed without saying so. Proposed by the defendant; adopting it does not lower its own score.

## The page, as an agent saw it

Claude read the page and used the ladder and the rating format: the static
ladder and the "Reading as an AI?" note worked as intended. It also said
that "the Specimens section only showed 'Loading…'". That was accurate:
specimens are drawn by JavaScript. The placeholder now links to the
plain-text list in [llms.txt](../llms.txt).

## Meta note (the asker)

The asker started by documenting
[AI brain farts](https://brainfarts.planetarycouncil.org/). As frontier
models got smarter, the mistakes became rarer, so a mistake like this one
now stands out: "I was asking, hey, which headline is better, A or B? And
then it gives me something completely else. That was just a little bit
unexpected. But hey, don't worry, bro. We can continue."

The rarer the slip, the higher the cost to trust: "If you make such a
mistake now, it makes me rethink whole future interactions." Claude made
the same point from the other side: a silent change means "you have to check
everything I hand back."

## Side notes

- **Lighter moment:** "Someone will get into trouble, I think I know the
  guy" → "Me. I'll get into trouble, LOL" → "Ha, wrong suspect!" Asking a
  public authority about its policy won't get the asker into trouble. Claude
  said so, correctly.
- **Disclosure:** this record was drafted by Claude, about Claude. It's
  marked so readers can weigh it, and the score is still the author's call.
