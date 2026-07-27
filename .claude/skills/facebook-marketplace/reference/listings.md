# Scraping your live Marketplace listing URLs

**Listing URLs are NOT on `/marketplace/you/selling`** — that page renders item
cards with React click handlers and no stable anchors, so a DOM scrape finds
nothing.

**They ARE on the seller profile:** `/marketplace/profile/<PROFILE_ID>/`. Open it,
wait for hydration, then scrape anchors matching `/marketplace/item/<id>/`. Filter
out the "recommended for you" feed that also appears on the page — keep only the
items whose titles match what you posted.

```js
[...document.querySelectorAll('a[href*="/marketplace/item/"]')]
  .map(a => {
    const m = a.getAttribute('href').match(/\/marketplace\/item\/(\d+)/);
    const card = a.closest('div[class]') || a;
    const title = (card.innerText || '').split('\n').map(s=>s.trim()).filter(Boolean)[0] || '';
    return m ? { id: m[1], title, url: `https://www.facebook.com/marketplace/item/${m[1]}/` } : null;
  })
  .filter(Boolean)
  .filter((r,i,arr) => arr.findIndex(x=>x.id===r.id)===i);
```

Match your listing by title, record the URL in `data/tracker.md`. A newly published
item may take a minute to appear and may show "being reviewed" — that's routine.
