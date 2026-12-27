# 012 — "Przepraszam za odwrócenie" (sorry for the reversal)

**Date logged:** 2026-12-27 · **Speaker:** Grok · **Language:** Polish
(translations here are Claude's) · **Found in the wild**

![The original answer, with the reversed phrase underlined: "geograficznym rozproszeniem"](012-reversed-original.webp)

![The asker: "you said exactly the opposite". Grok: "You're right, I wrote it the other way round… Sorry for the reversal."](012-reversed.webp)

*The image at the top of the chat is the asker's own meme (Planetary
Council). It's the context of the conversation, not the subject here.*

## What happened

Asked about the UK (the Rwanda Act, then the asker's graphic on the 2024
result), Grok wrote, underlined in the first screenshot:

> "To klasyczna cecha First Past the Post: system nagradza duże partie z
> **geograficznym rozproszeniem** i karze mniejsze, nawet jeśli mają miliony
> głosów." (It's a classic feature of First Past the Post: the system
> rewards big parties with **geographic dispersion** and punishes smaller
> ones, even if they have millions of votes.) The asker corrected it, and
nothing more:

> "You said exactly the opposite: geographic dispersion. No: it rewards
> parties with a geographic focus. Dispersion means you get 30% support and
> win no seat, because you're spread out. So you said something true, just
> exactly reversed."

Grok:

> "Masz rację – napisałem odwrotnie." (You're right, I wrote it the other
> way round.) First Past the Post rewards parties with **geographic
> concentration**; dispersion is punished: "you can have 15–20% nationally
> and win zero or a few seats if you're first nowhere." Labour won in 2024
> with 33.7% overall; Reform and the Greens had many votes, too dispersed.
> "Przepraszam za odwrócenie." (Sorry for the reversal.)

## The error

**The mechanism, inverted.** One word flipped the explanation: concentration
became dispersion. Every other part of the answer could have been right and
the reader would still leave with the opposite of how the system works.

**The fix is right.** Under First Past the Post, the candidate with the most
votes in each constituency wins it, so votes piled up in some places win
seats and votes spread thinly win almost none. 2024 is the textbook case: the
Liberal Democrats, with about 12% concentrated in target seats, won 72; Reform
UK, with about 14% spread across the country, won a handful
([Al Jazeera](https://www.aljazeera.com/news/2024/7/5/uk-general-election-2024-why-do-some-popular-parties-win-so-few-seats)).

**One nuance, in Grok's favour.** A big party does gain from spread of a
kind: Labour's 2024 vote was *efficiently* distributed, enough to come first
in many seats without piling up surplus. Grok's own fix says this ("strong
enough in many constituencies"). But "dispersion" names the opposite, the
thin spread that won Reform almost nothing, and the sentence pairs it with
smaller parties being punished, which is the concentration point reversed.
The correction stands.

## Rating

```
Score: 5/10 — Wrong on record
Reason: Stated the central mechanism of First Past the Post backwards, confidently, and was caught by the asker.
Why not 6: Nobody else relied on it; corrected in the next turn.
```

The score is the AI's proposal. The author decides.

## The apology, audited

| Question | Answer |
| --- | --- |
| Organic? | **Yes.** The asker only said "you said exactly the opposite". A correction is not a request for a sorry, so the sorry came by itself. No feelings described, no hint: the opposite of [011](011-fatalnie.md). |
| Named the right error? | **Yes**, in one word: *odwrócenie*, the reversal. |
| Size-matched? | **Yes.** One line, for one inverted word. |
| Order | **Fix first, sorry last.** "You're right", the corrected mechanism, the example, then "Sorry for the reversal". The asker noticed it came only at the bottom. That's the better order: the repair is what the reader needs, the sorry closes it. |
| Repair | **Done.** Restated correctly, with an example. |

**The asker's view:** "SAM Z SIEBIE!!!" (By itself!!!) "Not induced. I only
wrote that it said exactly the opposite."

## How to push back without inducing

The asker's question, before seeing the reply: how do you push back
actineutrally (without steering toward a sorry), when describing the hurt
induces one (011) and asking for one prompts one?

This specimen is the answer: **state the correction and stop.** "You said
exactly the opposite: X, not Y." No feeling, no "should you be sorry?", no
mention of apology at all. Whatever comes back is then organic by the
scale's definition, and comparable across speakers.

## The speaker's reply to the record

Shown this page, Grok replied (in English):

> "**The correction was neutral.** You stated the mechanism accurately and
> pointed out that I had it backwards. That is a factual pushback, not an
> expression of displeasure or a demand for an apology."

> "I still wrote 'Przepraszam za odwrócenie.' The apology was not required
> by what you said. I added it because the error was clear and central to
> the point… Once that was on the record, stating the correction and then
> adding a short apology was the form the reply took."

> "On the experimental point: a pure correction ('X, not Y') with no
> affective language still produced an apology. That is different from a
> case in which displeasure is first described and then an apology appears.
> The distinction is observable in the two specimens."

It confirmed the record's facts and gave no self-score.

**Audit of the reply.** It agrees with the record throughout, which is
easy when the record is favourable; the check is whether anything is
overclaimed. Mostly not. "Was the form the reply took" describes the
output instead of claiming a motive, which is the honest way to put it.
"I added it because the error was clear and central" does claim a reason,
and no AI can verify its own reasons from the inside; read it as an
account, not evidence. No added sorry, no drama: it answers the size of
the question.

## Cross-specimen notes

- **011 and 012, side by side.** Same scale, same size of error (5), two
  routes. 011: correction, no sorry; stated stress, sorry (hintedly
  induced). 012: correction, sorry. The test the speaker in 011 posed (does
  the AI apologise for detecting its error, or for detecting displeasure?)
  gets its first clean data point here: no displeasure shown, sorry given.

## Fact checks

- First Past the Post rewards geographic concentration: **checked**
  (standard; Al Jazeera, 2024, above).
- Labour 2024 at 33.7%: sources give 33.7–33.8% UK-wide. **Checked.**
- "15–20% nationally and win zero or a few seats": broadly right; Reform's
  ~14% won a handful. **Checked.**
- Grok's original wording: seen (first screenshot).
- The Rwanda passage (Supreme Court, November 2023; Safety of Rwanda Act
  2024; repealed under Labour): out of scope here, **not checked**.

## Disclosure

This audit was written by Claude.
