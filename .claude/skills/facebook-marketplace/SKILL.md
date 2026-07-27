---
name: facebook-marketplace
description: Drives Facebook Marketplace in Chrome to post listings and read your live listing URLs. Encodes the working create-listing flow and the critical gotcha that disk photo upload does NOT work — photos are a manual drag/phone-upload step. Use when posting or crossposting a Marketplace listing, or collecting Marketplace listing URLs. This is the OPTIONAL second platform; nextdoor is the recommended first one because it can be driven end to end.
---

# Facebook Marketplace

Operate Marketplace through `mcp__claude-in-chrome__*` in a Chrome session already
logged in. Post as the account Chrome is signed into — confirm the seller name
shown matches the intended account before filling anything.

## Photo reality (read first)

> **Disk photo upload does NOT work on Facebook.** `file_upload` with disk paths is
> rejected, chat-image upload fails, and a local server is blocked by FB's CSP. Do
> not attempt those — they waste a full round of turns each.

The two working paths, decide before filling the form:
- **Desktop drag:** the user drags image files from Finder/Explorer onto the "Add
  photos — or drag and drop" box, or clicks "Add photos" and picks them.
- **Phone upload:** the Photos section's "Upload photos directly from your phone →
  Try it" pushes a notification to the phone signed into that account.

**Fill all the text fields regardless** — the listing holds while photos resolve.
So the fast division of labor is: the agent fills title/price/category/condition/
description, the user does the one photo step, the agent finishes delivery, the user
publishes.

## Flow

1. Navigate to `https://www.facebook.com/marketplace/create/item`, wait ~3s.
   Confirm the seller account. Ensure **"Draft listings with Meta AI"** is toggled
   OFF so it uses your copy, not AI-generated.
2. `read_page` (interactive) to get field refs; fill **Title / Price / Description**
   by clicking the field and `type`.
3. **Category** and **Condition** are dropdowns — click to open, then pick. FB's
   dropdown list re-renders and shifts under fast clicks: open it, scroll to the
   option, screenshot to confirm its position, then click it in a *separate* action.
   Verify the Preview pane shows the right category (it's easy to land one row off).
4. User adds photos (see above). When the counter shows "N / 10", **Next** activates.
5. **Next** → Delivery: set Door pickup or Public meetup + the neighborhood from
   `profile.md`. **Next** → optionally add buy/sell groups. **Publish** — confirm
   the full listing with the user first; publishing is public.
6. Capture the live URL from the account's Marketplace profile (see
   `reference/listings.md`); new listings may show "being reviewed" — routine.

## Gotcha

- **Manual publish can revert your title.** If the user finishes/publishes by hand,
  FB sometimes falls back to an earlier title — verify the live title after, and
  feed any difference into the description-skill correction log.

## Reference
- `reference/posting.md` — the create-item flow in detail
- `reference/listings.md` — scraping your live listing URLs off the profile page
