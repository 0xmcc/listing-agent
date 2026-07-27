---
name: nextdoor
description: Drives Nextdoor For Sale & Free in Chrome to post listings, scrape your live listing URLs/prices/status in one call, and sync them into data/tracker.md. Encodes the working create-listing flow, the verified one-shot JS scraper, and the key fact that disk photo upload WORKS here (unlike Facebook). Use when posting or crossposting a Nextdoor listing, collecting Nextdoor listing URLs, or refreshing the Nextdoor state in the tracker.
---

# Nextdoor — For Sale & Free

Operate Nextdoor through the `mcp__claude-in-chrome__*` tools in a Chrome session
already logged in. This is the **recommended first platform**: unlike Facebook,
disk photo upload works, so the whole flow can be driven end to end.

## Prerequisites

- Claude-in-Chrome connected. If the tools are missing, relaunch Claude Code with
  Chrome integration enabled.
- Call `mcp__claude-in-chrome__tabs_context_mcp` once before anything else.
- Chrome logged into the user's Nextdoor account.

## The headline fact

> **Disk photo upload WORKS on Nextdoor.** `file_upload` with absolute local paths
> succeeds. Point it at the photos in `data/photos/`. (Facebook blocks this — see
> the facebook-marketplace skill. Do not carry that workaround over here.)

## Scrape all my listings — one call, no screenshots

The my-listings page has real anchors, so a single `javascript_tool` call gets
everything. Never screenshot-and-read this page.

1. `navigate` to `https://nextdoor.com/for_sale_and_free/your_items/`
2. Wait ~3s for React to hydrate (a `browser_batch` with a `wait` works)
3. Run:

```js
const scrape = () => [...document.querySelectorAll('a[href*="/for_sale_and_free/"]')]
  .map(a => {
    const m = a.getAttribute('href').match(/for_sale_and_free\/([0-9a-f-]{36})/);
    if (!m) return null;
    const card = a.closest('div[class]')?.parentElement || a.parentElement;
    const text = (card?.innerText || a.innerText || '').split('\n').map(s=>s.trim()).filter(Boolean);
    const price = text.find(t => /^\$[\d,]+$/.test(t) || /^Free$/i.test(t)) || '';
    const title = text.find(t => t !== price && !/^(Mark sold|Share|Selling|Expired|Sold)$/i.test(t)) || '';
    return { id: m[1], title, price, url: `https://nextdoor.com/for_sale_and_free/${m[1]}/` };
  })
  .filter(Boolean)
  .filter((r,i,arr) => arr.findIndex(x=>x.id===r.id)===i);
JSON.stringify(scrape(), null, 1);
```

Listing URL shape: `https://nextdoor.com/for_sale_and_free/<uuid>/` (strip any
`?source_tab=...`). Selling / Expired / Sold are separate tabs — the scrape only
sees the active tab; click each to see all.

To read back a published listing's full body (for the feedback diff), open the
listing URL and click the "… see more" link before reading `document.body.innerText`.

## Create a listing

`Post` button in the left sidebar → "New listing" modal.

1. **Photos first.** `find` the file input (matches "Add photos", `type="file"`),
   then `file_upload` with absolute paths from `data/photos/`. Don't *click* it —
   that opens a native picker you can't see.
2. Nextdoor **auto-fills title, description, price, and category** from the photo
   via its "Suggestion" AI. It's generic and usually mispriced — overwrite all of it.
3. **`form_input` silently fails on these React inputs** — it reports success and
   leaves the old value. Use `triple_click` → `cmd+a` → `computer:type` instead.
4. **Verify price in the field before advancing.** The layout shifts after upload
   and a mis-aimed click leaves the AI's suggested price in place. Read the field
   value (or a `zoom`) before clicking Next. (Learned the hard way — a listing once
   went live at the AI's price because the edit silently missed.)
5. `Next` → preview with author, audience selector, and **Post**.
6. **Audience defaults to "Anyone"** (public, beyond the immediate neighborhood).
   Confirm with the user before posting.

**Stop at Post and get explicit confirmation.** Publishing is public, under the
user's real name and neighborhood.

## Gotchas

- **The user's own edits win.** After a manual publish, re-scrape rather than
  assuming your staged values stuck. This re-scrape IS the feedback loop's input.
- **Don't fight the user for a tab.** If the shared tab navigates to something
  unrelated mid-task, they're using it — open your own with `tabs_create_mcp`. Never
  screenshot or scrape a tab showing private content (DMs, email, banking).
- Pickup neighborhood comes from the account's registered address; confirm it
  matches the pickup location in `profile.md`.

## Syncing to the tracker

`data/tracker.md` — one row per item. Record the Nextdoor URL in its column, and
flag any **price mismatch** between platforms for the same item (buyers cross-check;
a gap costs the negotiation).
