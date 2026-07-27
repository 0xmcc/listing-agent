---
name: marketplace-listing-titles
description: Writes titles for local-marketplace listings (Facebook Marketplace, Nextdoor, OfferUp, Craigslist). Encodes the short-title house style — recognition over specification, one spec only when the spec IS the identity — plus the grid-truncation constraint that drives it. Use when drafting or editing a listing title, reviewing listing copy, or bulk-renaming items in a tracker. Companion skills: marketplace-listing-descriptions (body copy), nextdoor / facebook-marketplace (posting mechanics).
---

# Marketplace listing titles

The title is **recognition, not specification.** Its one job: let someone
scrolling a grid of thumbnails know what the thing is. It is not where specs go.

## The rule (universal — true for every seller)

> **Color/brand + the plain noun. Stop.**
> Add at most one spec, and only if that spec is the thing a buyer searches for
> or the thing that separates this item from a near-identical one you're selling.

Target **under 25 characters.** Hard ceiling 30.

## Why: the grid truncates

Marketplace browse views render titles in a narrow card and clip them at roughly
20–25 characters. A spec you appended past that point is not "extra info" — it is
info you paid for and never displayed. The photo already shows size and shape, and
the platform's own structured fields (Condition, Size, Color, Category) carry specs
without competing for title space.

**Corollary: never put the category in the title.** Both FB and Nextdoor have a
Category field you fill separately. "Sofa — Dark Gray Couch" is the category twice
and the item once.

## The one-spec test

Include a spec only if a buyer would **type it into search**, or if you're selling
two similar things and need to tell them apart.

| Spec | In the title? | Why |
|---|---|---|
| `24"` on a monitor | Yes | People search "24 inch monitor". Size is the identity. |
| `Full` on a mattress | Yes | Wrong size = useless. Size is the identity. |
| `4-Tier` on a shoe rack | Only if you also list a 3-tier | Pure disambiguation. |
| dimensions on a couch | Usually no | Nobody searches couches by inches; the photo shows size. |
| a second real spec | No | One slot. Spend it once. |
| feature lists | No | Belongs in the description. |

## Word choice

- **Plain everyday word over the showroom word.** Couch, not sofa. Fridge, not
  refrigerator. Match how a neighbor talks — which is also how they search.
- **Front-load the identifying words.** The first three words are the only ones
  guaranteed to render.
- No adjectives that sell, no ALL CAPS, no emoji, no `!!!`, no keyword stuffing.

## Condition tags in the title — only when genuinely true

A parenthetical like `(Like New)` is allowed **only for items that honestly
warrant it** — clean, barely used, no visible wear. Never attach it to something
with visible wear: buyers cross-check on pickup and a false tag gets you reported.
When in doubt, leave it off and let the photos + structured Condition field speak.

## Existing inventory is the source of truth

If `data/items.json` already carries a short `name` for the item, **use that as the
title** rather than composing a new one. If a name there is too long, shorten it in
`items.json` too, so every channel stays in sync.

## Correction log

This is where THIS user's title rules accumulate. Each time they edit a title you
drafted, decide whether it's a **rule** (applies to all future titles) or a
**one-off**, and if it's a rule, append a dated entry here quoting their words. Mark
a `SUPERSEDES` note when a new rule overrides earlier guidance — without it, a future
agent reading both will split the difference and reintroduce the problem.

- `[EXAMPLE — delete when you add your first real entry]` 2026-01-01 — User shortened
  "Solid Oak 3-Drawer Dresser 30x18" to "Oak Dresser". Confirmed as a **rule**: "too
  much detail, it gets cut off anyway." This is the grid-truncation rule in action.
