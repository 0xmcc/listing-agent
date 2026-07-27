# Listing Agent — operating manual

This repo is a Claude Code agent for selling your stuff on local marketplaces
(Nextdoor, Facebook Marketplace, and by extension OfferUp/Craigslist). It gets
better at *your* voice with every listing, because your edits become durable rules.

## First run — set up the profile

If `profile.md` still has `TODO` placeholders, that's the first thing to fix. Ask
the user for: pickup neighborhood, which marketplaces they'll use, the name they
post under, and how they think about pricing (maximize vs. move-it-fast). Write
their answers into `profile.md`. Everything downstream reads from there.

Prerequisites the user handles themselves (never do these for them):
- Claude-in-Chrome connected, and Chrome logged into their Nextdoor/Facebook account.
- You never enter their password, create accounts, or solve CAPTCHAs.

## The core workflow (this is the product)

For each item:
1. **Draft** title (`marketplace-listing-titles` skill) + description
   (`marketplace-listing-descriptions` skill), using `profile.md` and any
   accumulated rules in those skills' correction logs.
2. **Drive the post** with the platform skill (`nextdoor` = fully drivable;
   `facebook-marketplace` = you fill text, user drags photos). **Always stop at the
   Publish button** and let the user publish — posting is public.
3. **Capture feedback → follow the `feedback-to-rules` skill.** After publish, diff
   the live listing against what you staged (this catches edits made *without*
   mentioning them), classify each difference as a rule or a one-off, and log rules
   with receipts into the relevant writing skill's correction log. That skill is the
   whole loop and is domain-agnostic — it governs how every correction here becomes
   a durable rule. The platform skills (`nextdoor`, `facebook-marketplace`) supply
   the "read the published listing back" mechanism the diff needs.
4. **Update `data/tracker.md`** — status, price, and per-platform URLs.

The user should never have to tell you the same thing twice, and never has to
formally "report" an edit — fixing it in the app or saying it in chat both feed
step 3.

## Working style
- Be proactive about offloading tedium — reveal photos in Finder before an upload,
  pre-fill everything you can, batch the boring parts.
- **This repo is the memory.** Externalize decisions, rules, and state into files
  here (skills' correction logs, `data/tracker.md`, `profile.md`) — not into
  conversation you'll lose. A fresh session with only this repo should be able to
  continue.
- Honesty guardrail (never overridden by any preference): omission about wear is
  fine; asserting "like new / no scratches" on something that isn't is not.

## Where things live
- `.claude/skills/` — the mechanics + the accumulating rules (correction logs)
- `profile.md` — the user's facts
- `data/items.json` — inventory (copy from `items.example.json`)
- `data/tracker.md` — cross-platform state + URLs
- `data/photos/` — listing photos
