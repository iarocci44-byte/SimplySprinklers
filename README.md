# Simply Sprinklers LI — SEO files (built Nov 29, 2026; rebuilt same day to match the homepage)

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | Your homepage, with one change only: the Services panel items now link to the new pages. Upload it to replace the live homepage. |
| `robots.txt` | Tells search engines they may crawl the site, and points to the sitemap. Already live — no need to re-upload. |
| `sitemap.xml` | Lists every page for Google. Already live — no need to re-upload. |
| `sprinkler-installation.html` | Service page: underground sprinkler installation on Long Island. |
| `sprinkler-repair.html` | Service page: sprinkler repair on Long Island. |
| `spring-startup.html` | Service page: spring startup. |
| `winterization.html` | Service page: fall winterization / blowout. |
| `backflow-testing.html` | Service page: annual backflow testing. |
| `service-area.html` | Service-area page: Nassau County towns. |

## What the rebuild changed (Nov 29, final version)

The first version used a header, footer, and CSS I invented. This version uses the real thing, taken from the actual `index.html`:

- Every page links the site's own stylesheet: `<link rel="stylesheet" href="/style.css">`. That is the file that controls responsiveness (breakpoints at 768, 720, 560, and 520 px), so these pages are responsive exactly like the homepage — no separate CSS needed, and no style.css is included in this zip because the live one is already on the server.
- The header is the homepage's header, built with the homepage's exact markup: `<nav>` → `<div class="container__nav">` → `<figure class="nav__logo--container">` (the oval around the logo) and `<div class="nav__links"><ul><li><a>…` — so the responsive rules in `style.css` (links stacking at 720px, logo shrinking at 560px) apply to the new pages exactly as they do to the homepage. The only addition is a **Home** item as the first link in the list. The logo itself is not a link, same as the homepage — the Home link is the way back. The pages also load the same Font Awesome kit and Google Fonts import as the homepage, so the icons and type match.
- The footer is exactly the homepage's footer: logo (the `logo-w-contact.png` version), copyright, design credit — nothing added.
- The middle content is unchanged from the first version.
- The Services panel and the Contact & Location panel are the homepage's own panels, copied exactly. On every page the Services panel items link to the service pages; the Contact panel has the address, phone, and text links.
- Links get the site's green underline on hover: every link in the page content and the Services panel carries the `nav__link` class, which is what `style.css`'s hover rule targets (`border-bottom: 3px solid rgb(6, 100, 12)`). The logo link is the one exception — it has no class, so no underline appears under the logo image.
- A small inline script at the bottom of each page wires up the header controls: the promo banner's × button, Services, and About us. (The homepage itself uses its own `apps.js` for this; the new pages carry their own copy of the same behaviour so they work standalone.)
- The call-to-action boxes use the site's own `.homepage-message` card style, and bullet lists use its `.services-list` style, so everything looks like it belongs to the site.
- One thing to know: the promo banner text on the new pages is a snapshot of the homepage's current promo ("Ask us about our Installation packages!" / "Recommend your friends for a chance to get a Free 2027 Sprinkler Contract!"). The homepage loads its promo text dynamically, so if the promo changes, update the same two lines in the new pages to match.

## Step 1 — Upload

Upload the 6 service HTML files **and** `index.html` to the **root** of `simplysprinklersli.com` (the same folder the homepage lives in), overwriting the versions already there — same filenames. The `index.html` in this zip differs from the live one in exactly one place: the Services panel items are now links. Then open each URL in a browser and confirm it loads with the logo, the green banner, and the footer, and check it on a phone-width screen too. Click Services and About us in the nav on a new page to confirm both panels open.

## Step 2 — Homepage edits (done, in the included `index.html`)

The title and meta description are already applied in the `index.html` in this zip:

1. **Title tag** — now `Sprinkler Installation & Repair Long Island | Simply Sprinklers`
2. **Meta description** — `Underground sprinkler installation, repair, spring startup, winterization & backflow testing in Nassau County, Long Island. Licensed & insured. Free estimates. Call (516) 998-0788.`

Still optional:
3. **Service blurbs** — under the welcome paragraph, add one short paragraph per service with a link to its page (a sentence or two each is enough; it gives the homepage real text and links the new pages together).

## Step 3 — Google Search Console (free)

1. Go to https://search.google.com/search-console and add the property `https://www.simplysprinklersli.com` (verify ownership — DNS TXT record or HTML file upload, whichever the host makes easier).
2. Go to **Sitemaps** and submit `https://www.simplysprinklersli.com/sitemap.xml` (already live; re-submit after this upload so Google picks up the rebuilt pages).
3. Use **URL Inspection** to request indexing for the homepage and each new page.
4. Check back in a few days: **Pages** will show what Google indexed, and **Performance** will start showing which searches bring up the site.

## Step 4 — Fix the two-domain problem (important)

`simplysprinklerslongisland.com` serves the exact same site with no redirect. Google sees two identical sites and splits the ranking signals between them. Pick `simplysprinklersli.com` as the one real domain and 301-redirect the other one to it.

**Do it with GoDaddy domain forwarding** (both domains are registered and hosted at GoDaddy; verified against GoDaddy's help page, Nov 29, 2026):

1. Sign in to GoDaddy and open the **Domain Portfolio**.
2. Select `simplysprinklerslongisland.com` to open its Domain Settings page.
3. Select **DNS**, then select **Forwarding**.
4. Select **Add Forwarding**, then choose **Domain** (the root domain, not a subdomain).
5. Choose **https://** and enter the destination: `www.simplysprinklersli.com`.
6. Choose the forwarding type **Permanent (301)** — not Temporary (302).
7. Choose **Forward only** — do NOT choose "Forward with masking" (masking keeps the old address in the browser bar and hides the redirect from Google, which defeats the purpose).
8. Select **Save**. If the domain has Domain Protection, GoDaddy will ask you to verify your identity first.

Notes:
- GoDaddy applies HTTPS to the forward automatically; nothing extra to do.
- The forward covers the bare domain. To make `www.simplysprinklerslongisland.com` forward too, check in the same DNS settings that the **www CNAME record points to @**.
- Everything on the long domain lands on the `simplysprinklersli.com` homepage (GoDaddy forwarding does not preserve page paths). That is fine here — the long domain never had its own links or rankings.
- It usually takes effect within an hour, but can take up to 48 hours. Test in a private browser window: `simplysprinklerslongisland.com` and `www.simplysprinklerslongisland.com` should both end up at `https://www.simplysprinklersli.com/`.
- After the redirect is live, the long domain should never show the site itself again.

**Fallback if GoDaddy won't let you forward it** (can happen if the domain is attached to the hosting account as an addon domain): do the redirect on the hosting side instead. In GoDaddy's hosting File Manager, dotfiles like `.htaccess` are hidden by default — turn on "Show Hidden Files" in the File Manager settings first; if there is still no `.htaccess` file in the long domain's root, create one with this in it:

```
RewriteEngine On
RewriteCond %{HTTP_HOST} ^(www\.)?simplysprinklerslongisland\.com$ [NC]
RewriteRule ^(.*)$ https://www.simplysprinklersli.com/$1 [R=301,L]
```

That version preserves page paths (a visitor to a page on the long domain lands on the same page on the main domain).

## Step 5 — Google Business Profile (decides "sprinklers near me")

This is the fastest path to calls and the website barely affects it:

1. Claim/verify the profile for 1745 Merrick Ave Suite 3A, Merrick, NY 11566 if it isn't already managed.
2. Set the primary category to an irrigation/sprinkler category (not "Landscape Company"), add "sprinkler repair" and "sprinkler installation" as services, and set the service area to Nassau County.
3. Add photos (trucks, jobs, crew), the logo, hours (Mon–Fri 8–3, Sat 8–12), and the website link.
4. Ask happy customers for Google reviews. The top competitor has 328 reviews at 4.9 stars — reviews are the biggest gap here, and every one helps the map ranking.

## What to expect

- New pages usually take **days to a few weeks** to get indexed after the sitemap is submitted.
- Ranking for "sprinklers long island" and town/service terms is realistic over **1–3 months** as the pages get indexed and the Business Profile gathers reviews.
- "Sprinklers" and "sprinkler repair" with no location are national terms owned by This Old House, Wikipedia, and Angi — not realistic targets and not worth chasing; the local versions of those terms are the ones that bring customers.
- Next step after these pages settle: one page per top town (Merrick, Bellmore, Wantagh, Massapequa, etc.) — the same pattern the competitors use — plus a short seasonal guide post (e.g. when to winterize) to earn links.

## Sources used for facts in the pages

- Business details (address, phone, hours, services, BBB A- rating, Angi 4.6/5) from the live site and business listings, Nov 29, 2026. Service area is Nassau County only — the business is licensed in Nassau County.
- Long Island watering rules (odd/even schedules and no midday watering); NOAA Islip freeze dates (median last freeze ~Apr 10, median first hard freeze ~Nov 14); typical Long Island install range $1,800–$2,800 for a ~4-zone system; Angi 2026 repair range $137–$422 (avg ~$278) — all from competitor/guide pages found Nov 29, 2026, labeled in the pages as typical/market ranges, not the client's prices. The client's own prices are deliberately not stated anywhere; the call to action is the free estimate.
