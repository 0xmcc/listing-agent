# Posting a listing (detail)

Create-item flow, driven via the `computer` and `browser_batch` tools. Post as the
account Chrome is logged into.

## Step 1: open the form
Navigate to `https://www.facebook.com/marketplace/create/item`, wait ~3s. Confirm
the seller name shown is the intended account. Ensure **"Draft listings with Meta
AI"** is OFF (so it uses your copy, not AI-generated).

## Step 2: fill required fields
Scroll to reveal Title, Price, Category, Condition, Description.
- **Title / Price / Description:** click the field, then `type`.
- **Category:** click the dropdown → scroll to the option → confirm position in a
  screenshot → click it in a separate action. The list shifts under fast clicks, so
  a batched open-and-click often lands one row off. Verify via the Preview pane.
- **Condition:** dropdown → `New` / `Used - Like New` / `Used - Good` / `Used - Fair`.

The right-hand Preview pane updates live — use it to confirm each field landed.

## Step 3: add photos
Disk upload does NOT work (see SKILL.md). Either the user drags files onto the "Add
photos — or drag and drop" box, or uses "Upload photos directly from your phone".
Fill all text fields regardless; the listing holds while photos resolve. After
photos attach, the counter shows "N / 10" and **Next** activates.

## Step 4: delivery + publish
- **Next** → Delivery method. Check **Door pickup** (good for large items) or
  **Public meetup**; set the neighborhood from `profile.md`.
- **Next** → "List in more places" (Marketplace checked; optionally add groups).
- **Publish** — confirm the full listing with the user first; publishing is public.

## Step 5: capture the live URL
After publishing, the item appears on the account's Marketplace profile. Scrape it
(see `listings.md`), match your title, record
`https://www.facebook.com/marketplace/item/<id>/` in `data/tracker.md`. "This
listing is being reviewed" is routine and usually clears quickly.
