# Listing Agent

A tiny [Claude Code](https://claude.com/claude-code) setup for selling your stuff on
local marketplaces (Nextdoor, Facebook Marketplace; extends to OfferUp/Craigslist).
It drafts your listings, drives the browser to post them, and **learns your voice
from every edit you make** — your corrections become durable rules, so listing #10
sounds like you and listing #1 didn't have to.

There's no app and no server. It's a handful of Claude Code *skills* plus a place
for your inventory and your accumulated feedback to live. That's the whole thing.

## What's inside

```
.claude/skills/
  nextdoor/                       # fully drivable end to end (photos upload from disk)
  facebook-marketplace/           # optional 2nd platform (photos are a manual drag)
  marketplace-listing-titles/     # how to title + YOUR title rules (correction log)
  marketplace-listing-descriptions/  # how to describe + YOUR rules (correction log)
CLAUDE.md                         # the operating manual + the feedback workflow
profile.md                        # your facts (pickup location, accounts, pricing stance)
data/
  items.example.json              # inventory schema — copy to items.json
  tracker.md                      # cross-platform state + live URLs
  photos/                         # drop your photos here
```

## Prerequisites

- **Claude Code** with the **Claude-in-Chrome** browser integration enabled.
- **Chrome logged into your own Nextdoor / Facebook account.** The agent drives your
  real session — it never handles your password, creates accounts, or solves
  CAPTCHAs. Those are always yours.

## Install & first run

```bash
git clone https://github.com/<you>/listing-agent my-sale
cd my-sale
cp data/items.example.json data/items.json
claude
```

The skills and `CLAUDE.md` load automatically. Then, in Claude Code:

1. **`set me up`** — the agent interviews you for a few facts and writes `profile.md`
   (pickup neighborhood, which marketplaces, posting name, pricing stance).
2. Drop a photo in `data/photos/` (or just paste one in chat) and say
   **`list my dresser on Nextdoor`**.
3. The agent drafts the title + description, drives the Nextdoor form, and **stops at
   Publish** for you to review and post.
4. Change anything you like before/after publishing. The agent notices the diff,
   asks *"rule or one-off?"*, and writes the rule into the matching skill's
   **correction log**. From your next listing on, it applies automatically.

Start with **Nextdoor** — it's the one the agent can drive completely (disk photo
upload works). Facebook is included but its photos are a manual drag (Facebook blocks
automated upload); the agent fills everything else and hands you just that step.

## How it learns (the point)

Every skill carries a **correction log**. It ships empty — the rules in it are
*yours*, accumulated from your edits, each quoting what you actually said. This is
why the repo is small and still useful: the value isn't pre-baked copy, it's a loop
that fills itself for whoever runs it.

## Privacy

`.gitignore` keeps your real inventory and photos out of your fork by default. If you
start logging buyer names in `data/tracker.md`, uncomment the line that ignores it
too. Listings are public — the agent flags photos with private info (whiteboards,
documents, people) before anything goes up.

## License

MIT.
