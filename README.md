# Guide to Columbia

Independent local guide for Fort Jackson graduation families. Static Astro site, hosted free on Cloudflare Pages.

## Run it locally

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
```

## Where things live

| To change | Edit |
|---|---|
| Restaurants (hours, notes, stories) | `src/data/eats.json` |
| Hotels | `src/data/stays.json` |
| Day-by-day plan | `src/data/days.json` |
| Checklist | `src/data/checklist.json` |
| Gear, gifts, pets, shipping, accessibility | `src/data/needs.json` |
| Time-limited notices (December, block leave) | `src/data/notices.json` |
| Last-updated date, report email, official links | `src/data/site.json` |
| Page copy | `src/pages/` |
| Look and feel | `src/styles/global.css` |

Each restaurant and hotel has `"verified": false`. Flip it to `true` after you've checked it in person. A restaurant's `"story"` field shows as a highlighted note on its card.

Notices show only between `showFrom` and `showUntil`, checked at build time. Redeploy after a notice expires so it disappears.

Update `lastUpdated` in `site.json` whenever you change listings. It shows in every page footer.

## Deploy to Cloudflare Pages

1. Create a GitHub repo and push this folder (don't commit `node_modules` or `dist`; `.gitignore` handles it).
2. In Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**, and pick the repo.
3. Build settings: framework preset **Astro**, build command `npm run build`, output directory `dist`.
4. Deploy. You'll get a `*.pages.dev` URL to check before switching the domain.
5. **Custom domains → Set up a custom domain →** `guidetocolumbia.com` (and `www`). If the domain's DNS is already on Cloudflare this is one click; otherwise Cloudflare shows the records to add at your registrar.

Every push to `main` redeploys automatically.

## Before you switch off WordPress

1. **Back up.** Take a full backup and a WordPress export (Tools → Export) through Cloudways.
2. **Find what's worth keeping.** In Google Search Console, check Pages and Links for old URLs that still get clicks or backlinks.
3. **Redirect them.** Add each one to `public/_redirects`, one per line: `/old-path/ /fort-jackson/ 301`.
4. **Switch DNS** to Cloudflare Pages, then load a few old URLs to confirm they redirect.
5. **Submit the new sitemap** (`https://guidetocolumbia.com/sitemap-index.xml`) in Search Console.
6. Keep the Cloudways server for a week or two before deleting it, in case you need something from it.

## Before launch

- [ ] Set up the `hello@guidetocolumbia.com` address (used for "Tell us" corrections), or change it in `site.json`.
- [ ] Verify hours and details in person, and mark entries `verified`.
- [ ] Rewrite the About page in your own words, and add photos.
- [ ] Add analytics (Cloudflare Web Analytics is free and needs no cookie banner: Pages project → Metrics → enable).
