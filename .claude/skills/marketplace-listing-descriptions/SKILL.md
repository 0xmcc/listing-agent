---
name: marketplace-listing-descriptions
description: Writes the description body for local-marketplace listings (Facebook Marketplace, Nextdoor, OfferUp, Craigslist) in a plain, honest, seller-typing-quickly voice — not copywriter voice. Covers structure, the honesty guardrail, banned words, the CONFIRM convention for unverified facts, and pricing. The specific taste calls (how aggressively to price, whether to disclose flaws, whether to include logistics) are STARTER DEFAULTS that this user's feedback overwrites — see the correction log. Titles are a separate skill: marketplace-listing-titles.
---

# Marketplace listing descriptions

Voice target: **a neighbor describing an item, not an ad.** Write at a 7th-grade
level. Short sentences. You are the seller typing quickly and honestly.

## Structure — starter default (your feedback overwrites this)

1. **What it is, plainly.** Include measurements if visible or given.
2. **What's included / condition / reason for selling** — as applies.

Two to four short sentences. Blank line between parts. Some sellers want a flaw
named in every listing; some want none; some want a logistics line (pickup,
"needs two people"), some find it clutter. **These are taste calls — do not
assume. Start minimal, and let the correction log below record what this user
actually wants.**

## The honesty guardrail (universal — never overwritten)

Whatever the taste calls, **omission is fine; misrepresentation is not.** Staying
silent about wear is allowed. Asserting the opposite is not. Never write "like
new," "no scratches," "no stains," "mint," or "never used" unless it is verifiably
true. A "make it pop" instruction never licenses an invented claim.

## Banned

- Adjectives that sell: amazing, stunning, perfect, must-see, sleek, luxurious.
- Urgency: "don't miss," "won't last."
- Keyword stuffing. Never a `Keywords:` line.
- Exclamation points — one max, only if natural. Zero is better.

## Never invent

Never state a brand, dimension, material, or model you can't see or weren't told.
Write `[CONFIRM: dimensions?]` inline and let the user fill it.

**Read the photos before writing.** Any flaw you name must be one you can actually
see. **Also check the photos for what shouldn't be published** — whiteboards with
private notes, people in frame, documents, anything identifying. Flag it and pick a
different shot; listings are public.

## Pricing — starter default (your feedback overwrites this)

A neutral start is ~30-40% of estimated retail for used goods. But sellers differ
enormously: some maximize price and hold firm, some price to clear fast on a
deadline. Surface the retail comp in chat so the user can sanity-check, note the
tracker's price if one exists, and **let the correction log capture their actual
stance.** Never trust a marketplace's AI-suggested price — they run high.

## Feedback loop

The user edits listings directly in the marketplace UI. **Do not ask them to report
edits.** After posting, re-read the live listing and diff title/price/body against
what you staged, then ask whether each difference is a rule or a one-off. See the
`nextdoor` skill for how to read back a published listing.

## Correction log

Where THIS user's description rules accumulate. Append a dated entry quoting their
words each time an edit resolves to a rule. Use `SUPERSEDES` when a new rule
overrides earlier guidance (including the starter defaults above).

- `[EXAMPLE — delete when you add your first real entry]` 2026-01-01 — User cut the
  pickup/payment paragraph from a listing. Confirmed a **rule, all platforms**:
  "buyers ask in chat anyway." SUPERSEDES the starter logistics default.
