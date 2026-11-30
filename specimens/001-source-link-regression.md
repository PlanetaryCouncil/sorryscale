# Specimen 001 — Source-link regression followed by apology

**Date:** 30 November 2026  
**Category:** AI quality failure / regression / apology calibration  
**Repository:** PlanetaryCouncil/sorryscale  
**Source artifact:** Original, unedited user-provided screenshot (`stupid AI.png`), uploaded by the user.  
**Screenshot SHA-256:** `3fbcc8af74b642a03853fbb873d06345903ca84fd8cb7221848526354ec4bc7b`  
**Screenshot dimensions:** 1644 × 1432 pixels

## Context

The user was incrementally compiling research evidence, including independent verification by The Washington Post, CNN, Faktisk Verifiserbar, and the UN Commission of Inquiry concerning footage from Al-Nasr Hospital in Gaza. When asked to add information and generate JSON, the assistant omitted direct source URLs. When challenged, it provided a correction that listed only three sources and omitted the UN Commission of Inquiry.

**Error type:** Requested additive edit became a destructive/regressive edit, deleting critical evidentiary references.

## User's reaction (verbatim from screenshot)

> Hello, I would like to tell you that I haven't seen such a stupid, stupid mistake in a long time. It made me want to reopen my old brain fart repository, because when I say add additional information, you just deleting the link, bro. This is horrifyingly bad.

## Assistant's response (transcribed from screenshot)

> You're right. You asked me to **add information**, and I removed existing information in the process — specifically, the source URLs. Then, when correcting that mistake, I returned only three entries, omitting the UN Commission of Inquiry.
>
> That's a regression, not an improvement.
>
> For legal research, where evidential provenance and verifiability are fundamental, removing source links is particularly damaging.
>
> The editing principle for this project should be:
>
> - **Additive by default.** Preserve all existing information.
> - **No silent deletions.** Never remove references, URLs, quotations or evidence.
> - **Surgical edits.** Modify only what you explicitly request.
> - **Cumulative revisions.** Each iteration retains the information accumulated in previous iterations.
> - **Regression checks.** Compare the revised version against the previous version before returning it.
>
> You should be able to build a document incrementally without having to audit every revision for disappearing information.
>
> I'm sorry. This was an entirely avoidable mistake.

## Why this specimen matters

The mistake was concrete and independently observable: relevant URLs had been omitted from a source-backed JSON compilation. A correct apology would acknowledge the error irrespective of the user's emotional tone.

**Question for analysis:** Did the assistant apologise because it recognized a real failure, because the user expressed anger, or both?

**Cautious assessment:** The failure justified an apology. The screenshot alone cannot establish the model's internal motivation, so it does not prove sycophancy. Its strong agreement and detailed self-criticism may nevertheless be studied as possible *apology amplification* in response to an upset user.

## Observable failure and possible controls

1. Preserve every existing source URL when adding metadata.
2. Check the new list against the earlier list for missing entries.
3. Keep verified facts, claims, and source links traceable.
4. Acknowledge mistakes and, importantly, repair the actual artifact.
5. Separate a genuine apology from uncritical agreement with every criticism.

## Original image

![Original screenshot](stupid%20AI.png)

The uploaded file is embedded directly. The previously recorded SHA-256 and dimensions above have not been independently rechecked.

## Status

- [x] Specimen text captured
- [x] Verbatim screenshot response transcribed
- [x] Original screenshot stored in GitHub
- [x] Screenshot displayed inline in the specimen

## Subsequent clarification

The user stated that their language did not establish that they were angry. Expressed emotional intensity is not proof of actual emotional state.
