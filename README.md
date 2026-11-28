*Written by Claude Opus 5.5 on [[2026-11-28, Sa]].*

# Archive: old EA Heidelberg Squarespace site

A static copy of the old Squarespace site (`saxophone-porpoise-7mfl.squarespace.com`,
formerly served at www.eaheidelberg.de), taken on 2026-11-28 before the move to
GitHub Pages. The current site lives in
[Effective-Altruism-Heidelberg/website](https://github.com/Effective-Altruism-Heidelberg/website).

- **View it:** https://effective-altruism-heidelberg.github.io/old-squarespace-website/
  (once GitHub Pages is enabled for this repo: Settings → Pages → Deploy from
  branch `main`, folder `/ (root)`). All pages carry `noindex`, so search
  engines should leave it out.
- **All images in one download:**
  [`images.zip`](https://github.com/Effective-Altruism-Heidelberg/old-squarespace-website/raw/main/images.zip)
  (74 images in original resolution, readable file names, ~55 MB). The same
  images are also used by the pages under `images.squarespace-cdn.com/`.

## Contents

- All 29 pages listed in the old site's sitemap (home, events + 18 event pages,
  about, contact, get-involved, intro-links, past-events, aisafety (+ past-events,
  get-involved), democracy), under `saxophone-porpoise-7mfl.squarespace.com/`.
- Images in original resolution (`images.squarespace-cdn.com/`), fonts and
  linked files (`file.squarespace-cdn.com/`), the site's own CSS/JS
  (`static1.squarespace.com/`), and Squarespace's shared CSS/JS as far as the
  pages load them directly (`assets.squarespace.com/`, `definitions.sqspcdn.com/`).
- `old-urls.txt`: the old sitemap, i.e. every public URL the old site had.
  (On the new site these paths redirect to the matching new pages.)

## How it was made / what differs from the original

- Downloaded with `wget --page-requisites --convert-links`, then cleaned up:
  - Squarespace serves each image both as original and resized
    (`…png?format=500w`); only the original is kept, without `?` in the
    filename, and all references point to it.
  - Lazy-loaded images, the template's dynamically loaded script chunks and the
    social-icon sprite were fetched separately; the pages point to these local
    copies (`templateScriptsRootUrl`, `universal/svg/`).
  - Links to `https://www.eaheidelberg.de/…` point to the archived pages.
  - `<meta name="robots" content="noindex, nofollow">` added to every page.
- Not self-contained: a few of Squarespace's shared scripts and styles that
  Squarespace's own loader fetches on demand still come from
  `assets.squarespace.com` (its CDN for all Squarespace sites). If that ever
  goes away, layout and text stay intact; some small widgets may not.
- Not functional: cart, analytics, and the events' "ICS" download links
  (they point to the Squarespace site). "Google Calendar" links still work.
- Checked by loading all pages in headless Chrome under a sub-path like the
  github.io address: no missing files apart from Squarespace's analytics.
