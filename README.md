# Read Next Article — floating widget

A lightweight "Read Next Article" card that floats in after a reader scrolls. It
figures out which article the visitor is on, finds the chronologically adjacent
article, and surfaces its title + thumbnail. No search platform, no server — just
a GitHub repo, a scheduled workflow, and one HTML block on your article template.

Built by the Philadelphia Eagles digital team. Same pattern as the Video Search widget.

---

## This Deployment (Atlanta Falcons)

This repo is already configured for `atlantafalcons.com` — the values below are
set, verified against the live site, and need no further edits:

| Setting | Value | Status |
|---|---|---|
| `DOMAIN` | `https://www.atlantafalcons.com` | set |
| `FIRST_YEAR` | `2008` | verified — earliest sitemap rows appear in `2008/4` |
| `--rn-brand` | `#A71930` (Falcons red) | set |
| `ARTICLE_INDEX_URL` | `https://avis-ignota.github.io/falcons-read-next/articles-recent.json` | set |
| `CATEGORY_SLUGS` | Eagles defaults + `draft`, `features`, `free-agency`, `mailbag`, `transactions` | audited on live site, both files in sync |
| `EXCLUDED_SECTIONS` | `Germany` | German-language stories kept out of the feed |
| `GA4_ID` | `G-XXXXXXXXXX` | **still a placeholder — see below** |

**Remaining step:** put the real GA4 Measurement ID in `read-next.template.html`
(STEP 0). Until then the GA4 block self-disables — the widget still works, it
just reports nothing.

### Verified against the live site

A local dry run of the indexer (recent-months scan) produced 77 articles with
77/77 thumbnails, 75/77 descriptions and 77/77 exact `datePublished`
timestamps, of which 69 were served to the widget and 8 German-language
articles were filtered out (see below). 23 of those dates had more than one article, which is exactly why
the timestamp backfill matters. No hub slugs leaked into the index, and the
widget's `pickNext()` was exercised over all 77 slugs: no self-references, no
null picks, and both wrap directions behave.

### German-language articles are filtered out

The Falcons publish German-language stories (NFL international / the Madrid
game) into the same `/news/` path — 8 of the 77 recent articles. The CMS tags
those pages `lang="en-US"` and `og:locale: en-US` exactly like the English ones,
so there is no language signal to use. It does, however, tag them with an
editorial section:

```js
const EXCLUDED_SECTIONS = new Set(['Germany']);
```

`extractSections()` reads `articleSection` (and `keywords` as a fallback) out of
the article page's embedded JSON. Verified against the live site: this matched
exactly the 8 German articles out of 77, with no false positives and no English
article caught — an independent German-stopword check over titles and
descriptions agreed on all 8, in both directions.

Two deliberate choices:

- **Excluded articles stay in `articles.json`** but are dropped from
  `articles-recent.json`, which is the only file the widget loads. Keeping them
  in the full store means they aren't re-discovered and re-fetched on every run.
- **The filter runs before the `RECENT_COUNT` slice**, so the widget still gets
  a full 300 eligible stories rather than 300-minus-the-excluded.

The filter lives only in the workflow — there is deliberately no second copy in
the widget, so it can't drift the way `CATEGORY_SLUGS` can.

A reader who lands on a German article directly still gets a card: that page
isn't in the slim index, so the widget's existing "not in index" path surfaces
the newest English story.

To exclude another desk, add its `articleSection` value to `EXCLUDED_SECTIONS`.
Sections seen on the Falcons site: `News`, `Photos`, `Depth Chart`,
`How to Watch`, `Power Rankings`, `In the Community Photos`, `Germany`.

### Private repo + GitHub Pages

The repo is private. GitHub Pages on a private repo requires a paid plan
(Pro/Team/Enterprise) — on Free, Pages cannot be enabled and the widget has
nothing to fetch. Note also that a Pages site built from a private repo is
still **publicly readable** unless you are on Enterprise with private Pages;
the repo stays private, the published JSON does not.

---

## How It Works

1. A GitHub Actions workflow scrapes your team's **article sitemap** a few times
   a day (`/sitemap/html/articles/{year}/{month}`) and builds an `articles.json` /
   `articles-recent.json` index (title, url, **date**, thumbnail, description)
   hosted on GitHub Pages.
2. You paste one HTML block (`read-next.template.html`) into your CMS **article
   template**.
3. On each article page the widget reads `window.location.pathname`, finds that
   article in the index, sorts by date, and floats in the **next article** after
   the reader scrolls past a threshold.

The publish date comes straight out of the sitemap row
(`<td>2026-06-05</td><td><a href="/news/...">Title</a>`), and same-day posts are
ordered using the exact `datePublished` timestamp pulled from each article's
JSON-LD, so ordering is exact — the widget never has to guess.

---

## What's Included

| File | Description |
|---|---|
| `read-next.template.html` | The widget — paste into your CMS article template as-is |
| `build-article-index.yml` | GitHub Actions workflow that builds the article index on a schedule |

---

## Setup

### Step 1 — Repo + Pages
- Create a **public** GitHub repo for your club (or reuse the video search one).
- **Settings → Pages** → deploy from `main`. This hosts `articles.json` /
  `articles-recent.json`.

### Step 2 — Add the workflow
- Put `build-article-index.yml` in `.github/workflows/`.
- Update the values marked **STEP A** near the top of the script:
  ```js
  const DOMAIN = 'https://www.yourteam.com';
  const FIRST_YEAR = 2008; // earliest year present in /sitemap/html/articles/
  ```
- Audit `CATEGORY_SLUGS` — slugs under `/news/` that are hub pages, not
  individual articles (e.g. `training-camp`, `draft-central`). Most club sites
  share a CMS, so the defaults are a reasonable starting point, but add your
  own club-specific hubs/series. **Keep this list in sync with the
  `CATEGORY_SLUGS` in `read-next.template.html` (Step 2b below)** — a mismatch
  means a hub page could get treated as an article, or vice versa.
- First run: go to **Actions → Build Article Index → Run workflow** (manual
  runs do a full scan of the whole sitemap archive, 2008→now). Scheduled runs
  only scan the current + previous month — the full history lives in
  `articles.json` (sticky) once the first run completes.
- After the first run your index lives at:
  ```
  https://YOUR-ORG.github.io/YOUR-REPO/articles.json
  https://YOUR-ORG.github.io/YOUR-REPO/articles-recent.json   <- what the widget loads
  ```

### Step 3 — Drop the widget on the article template
Open `read-next.template.html` and follow the `STEP` comments:

| Step | What to change |
|---|---|
| STEP 0 | GA4 Measurement ID (`GA4_ID`), and the consent check in `rnHasRealConsent()` if your club doesn't use OneTrust |
| STEP 1 | Brand color (find/replace `#004c54`) |
| STEP 2 | `ARTICLE_INDEX_URL` → your GitHub Pages `articles-recent.json` |
| STEP 2b | `CATEGORY_SLUGS` → must match the list in the workflow (Step 2 above) |
| STEP 3 | Scroll trigger, `READ_DIRECTION`, `GA4_ENABLED` |

Then paste the whole block into your CMS article template **once**. It runs on
every article automatically — it reads the URL at runtime, so there's nothing
per-article to maintain.

---

## Cookie Consent (GA4)

GA4 is **not loaded unconditionally**. The script at the top of
`read-next.template.html` only injects `gtag.js` and starts GA4 after real,
affirmative consent — not OneTrust's "default active groups" state, which can
show categories as granted before anyone has clicked anything.

- Returning visitors with consent already on file load GA immediately.
- First-time visitors get it the moment they accept, via OneTrust's
  `OptanonWrapper` consent-change callback (chained, so it won't clobber any
  other `OptanonWrapper` already on your page).
- If your club uses a different CMP (Cookiebot, CookieYes, a custom banner,
  etc.) instead of OneTrust, replace `rnHasRealConsent()` with whatever check
  tells you analytics consent was actually granted — everything else
  (`rnLoadGa()`, the event calls below) stays the same.

Set `GA4_ID = ''` (or leave it not matching the `G-XXXXXXXXXX` pattern) to skip
GA4 entirely.

---

## `READ_DIRECTION`

```js
var READ_DIRECTION = 'older'; // or 'newer'
```

- `'older'` (default) — surfaces the next **older** story, giving an endless
  "keep reading down the feed" experience. Wraps from the oldest article back
  to the newest.
- `'newer'` — surfaces the next **more recent** story, wrapping from newest
  back to oldest.

If the current article isn't in the index yet (just published, before the next
scheduled run), the widget surfaces the newest other article instead.

---

## Scroll Trigger

```js
var SCROLL_TRIGGER = 0.35;     // reveal after this % of the article is scrolled
var SHORT_PAGE_MS  = 4000;     // articles too short to scroll reveal after this dwell (ms)
```

The card shows once per article per session — once a reader dismisses it (×), it
stays hidden for the rest of that session (`sessionStorage`).

---

## GA4 Events

With `GA4_ENABLED = true` (and consent granted, see above):

- **`read_next_impression`** — when the card appears. Params: `from_article`, `to_article`.
- **`read_next_click`** — when the card is clicked. Params: `from_article`, `to_article`, `to_url`.

Register those params as event-scoped **Custom Dimensions** in GA4 to report on them.

---

## Index Schedule

```yaml
- cron: '0 13 * * *'    # 9:00 AM ET (EDT)
- cron: '0 16 * * *'    # 12:00 PM ET (EDT)
- cron: '0 2 * * *'     # 10:00 PM ET (EDT)
```

Three runs a day by default — adjust the hours/count to taste (more runs means
fresher thumbnails on gameday, at the cost of more Action minutes). GitHub cron
is UTC-only and doesn't follow DST, so times drift ~1 hour in winter (EST).

The first 5 most-recently-published articles get their thumbnail re-fetched
**every run**, even if they already have one — this catches thumbnail swaps
made mid-game. Everything else is hydrated once and then left alone (sticky),
so runs stay fast as your archive grows.

---

## Questions
Reach out to the Philadelphia Eagles digital team.
