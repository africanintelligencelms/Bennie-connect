# Bennie Connect — Investment & Partnership Materials

Two PDFs, one narrative. Both are print-ready and use the Bennie Connect brand
palette (Forest Green `#135D39`, Warm Gold `#E7A13C`, Charcoal `#1A2421`,
Warm Cream `#FAF8F5`) and typefaces (Space Grotesk / Inter / JetBrains Mono)
taken from `src/index.css`.

| File | Format | Use |
|---|---|---|
| `Bennie-Connect-Investment-Deck.pdf` | 20 slides, 13.333in × 7.5in (16:9) | Presenting in the room; prints one slide per page on A4 landscape |
| `Bennie-Connect-Investment-Memorandum.pdf` | 20 pages, A4 portrait | Formal submission to ministries, agencies and international organisations |

## The narrative spine

The deck does not sell features. It sells a single reframing:

1. **You cannot finance what you cannot find.** Fifty years of agricultural
   intervention died at the last mile, not at the funding stage.
2. **Nigeria's farmers are not poor — they are unorganised.** Scale was always
   the answer; the machine that assembles it never existed.
3. **The trust layer already exists and is a century old.** Cooperatives,
   adashe, esusu. Trust is not missing. Software is.
4. **So: give the cooperative software.** We do not acquire customers, we
   inherit communities — which is the answer to the customer-acquisition cost
   that kills Nigerian consumer technology.
5. **The by-product is the asset.** A survey tells you what a farmer said; a
   ledger tells you what a farmer did. That dataset is what makes this a
   national institution rather than an application.

One platform, three mandates — venture returns, verified programme delivery for
government, and a living M&E instrument for international organisations — which
is why the ask is blended: equity + grant/programme funding + an asset-backed
machinery facility.

## Honesty constraints applied

- Bennie Connect is **pre-launch**. No user, revenue, machinery or partnership
  numbers are claimed anywhere, and Section 12 states this plainly.
- The only external statistics used are the Bank of Agriculture (June 2026)
  figures from the founding brief: **0.27 tractors per 100 km²** and
  **~600 farmers served per tractor annually**. Both are attributed on the page.
- All naira figures are the platform's **configured product parameters**, read
  from `src/data.ts` and `src/types.ts` — membership tiers (₦15k/35k/75k),
  savings rates (10–14.5% APY), share price (₦500), marketplace take (2.5%),
  booking range (₦25k–85k), 8 equipment classes, 13 service categories.
  They are labelled as parameters, not as revenue.

## What you still need to fill in

- **Leadership panels** (deck slide 19, memorandum page 17) are intentionally
  blank dashed boxes. Names, roles and one-line credentials.
- **Phase 1 target state and founding cooperatives** — currently written as
  "one state" and "a founding set of cooperatives".
- **Raise sizing.** The ask is structured as three instruments with a
  percentage allocation so each can be sized independently. Add figures once
  you have decided them per instrument.

## Regenerating

Both PDFs are rendered from the HTML sources in this folder with headless
Chromium. Fonts must be installed locally first (Inter, Space Grotesk,
JetBrains Mono) or the layout will reflow.

```bash
chrome --headless --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=Bennie-Connect-Investment-Deck.pdf bennie-connect-deck.html

chrome --headless --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=Bennie-Connect-Investment-Memorandum.pdf bennie-connect-memorandum.html
```

Edit the HTML, not the PDF. Page geometry is fixed per section, so after any
copy change re-render and check that no page overflows its footer.
