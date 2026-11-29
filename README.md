# Simply Sprinklers LI — SEO files (built Nov 29, 2026)

## What is in this folder

| File | What it is |
|---|---|
| `robots.txt` | Tells search engines they may crawl the site, and points to the sitemap. |
| `sitemap.xml` | Lists every page for Google. Submit it in Search Console (step 3 below). |
| `sprinkler-installation.html` | Service page: underground sprinkler installation on Long Island. |
| `sprinkler-repair.html` | Service page: sprinkler repair on Long Island. |
| `spring-startup.html` | Service page: spring startup. |
| `winterization.html` | Service page: fall winterization / blowout. |
| `backflow-testing.html` | Service page: annual backflow testing. |
| `service-area.html` | Service-area page: Nassau County towns. |

Every HTML page is a complete standalone page in the same style as the current site: same logo (`/assets/logo-w-contact.png`), same address/phone/email, same nav, and LocalBusiness schema markup so Google understands the business. Each page has a keyword-first title, a meta description, one H1, and internal links to the other service pages.

## Step 1 — Upload

Upload all 8 files to the **root** of `simplysprinklersli.com` (the same folder the homepage `index.html` lives in), so the pages are live at e.g. `https://www.simplysprinklersli.com/sprinkler-repair.html`. Then open each URL in a browser and confirm it loads with the logo and styling.

## Step 2 — Homepage edits (in your existing `index.html`)

1. **Title tag** — change it to:
   `Sprinkler Installation & Repair Long Island | Simply Sprinklers`
2. **Meta description** — add this inside `<head>` if there isn't one:
   `Underground sprinkler installation, repair, spring startup, winterization & backflow testing in Nassau County, Long Island. Licensed & insured. Free estimates. Call (516) 998-0788.`
3. **Navigation** — add links to the new pages (Installation, Repair, Spring Startup, Winterization, Backflow Testing, Service Area). The nav block in the new pages shows the exact links to copy.
4. **Service blurbs** — under the welcome paragraph, add one short paragraph per service with a link to its page (a sentence or two each is enough; it gives the homepage real text and links the new pages together).

## Step 3 — Google Search Console (free)

1. Go to https://search.google.com/search-console and add the property `https://www.simplysprinklersli.com` (verify ownership — DNS TXT record or HTML file upload, whichever the host makes easier).
2. Go to **Sitemaps** and submit `https://www.simplysprinklersli.com/sitemap.xml`.
3. Use **URL Inspection** to request indexing for the homepage and each new page.
4. Check back in a few days: **Pages** will show what Google indexed, and **Performance** will start showing which searches bring up the site.

## Step 4 — Fix the two-domain problem (important)

`simplysprinklerslongisland.com` serves the exact same site with no redirect. Google sees two identical sites and splits the ranking signals between them. Pick `simplysprinklersli.com` as the one real domain and 301-redirect the other one to it.

- If the host has a **domain redirect / domain forwarding** setting, point `simplysprinklerslongisland.com` (both `www` and non-`www`) at `https://www.simplysprinklersli.com` with a permanent (301) redirect.
- If the site runs on Apache, this `.htaccess` rule in the long domain's root does the same thing:
  ```
  RewriteEngine On
  RewriteCond %{HTTP_HOST} ^(www\.)?simplysprinklerslongisland\.com$ [NC]
  RewriteRule ^(.*)$ https://www.simplysprinklersli.com/$1 [R=301,L]
  ```
- After the redirect is live, the long domain should never show the site itself again — every URL on it should land on the matching `simplysprinklersli.com` page.


