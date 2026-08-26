# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

WordPress Plugin Checker — a web tool that guesses which plugins a WordPress site is running.
Live at https://wppluginchecker.earthpeople.se/. Built 2013, low-traffic, not actively developed.

It is **not** a typical Earth People project: no Docker, no WordPress, no PHP, no build step, no
dependencies, no tests, no linter. Three source files totalling ~1000 lines. Ignore the shared
WordPress blueprint in the parent `CLAUDE.md` — none of it applies here.

## The branch trap — read this first

**The site lives on `gh-pages`. The default branch `master` contains only a readme and no code.**
`origin/HEAD` points at `master`, so a fresh `git clone` gives you an empty-looking repo.

```sh
git clone -b gh-pages https://github.com/EarthPeople/wp-plugin-checker.git
```

Always confirm with `git branch --show-current` before editing. Never merge `gh-pages` into
`master` to "fix" this — the split is what GitHub Pages is configured against.

## Files

```
index.html     – the entire page, including the plugin list as data (see below)
inc/scripts.js – all the logic
styles.css
CNAME          – custom domain. Deleting it breaks the domain. Never touch it.
img/logo.png
params.json    – leftover from GitHub's old page generator. Dead. Ignore it.
```

## Deploy

Push to `gh-pages`. GitHub Pages builds automatically; there is nothing else to run.

Build takes 10–90 seconds, then up to 10 minutes of CDN cache (`max-age=600`) before every edge
node serves it.

**Verifying a deploy:** poll the deployments API, not the Pages builds API. `/pages/builds` is the
legacy endpoint and reports `errored` for deploys that in fact succeeded — it cost a session an
hour of false diagnosis on 2026-08-26.

```sh
# truth
gh api /repos/EarthPeople/wp-plugin-checker/deployments/<id>/statuses --jq '.[].state'

# better truth: ask the site, with a cache-buster
curl -sSL "https://wppluginchecker.earthpeople.se/?x=$RANDOM" | grep -c 'data-plugin-slug='
```

`gh api -X POST /repos/EarthPeople/wp-plugin-checker/pages/builds` forces a rebuild, but space
retries out — several within a minute appear to get rejected.

## How the tool works

Everything runs in the **visitor's browser**. The page is static and makes no requests of its own;
we never see which site someone checks.

1. Domain goes into the query string as `?wordpress-site=`
2. jQuery makes cross-origin requests to the target looking for a WP install: `/license.txt`,
   `/wp-config.php`, and the same under `/wordpress/` and `/wp/`
3. For each known plugin it requests `readme.txt` under seven candidate paths
   (`wp-content/plugins/`, `plugins/`, `wp-content/mu-plugins/`, `app/plugins/`, `app/mu-plugins/`,
   `content/plugins/`, `content/mu-plugins/`)
4. A request that loads = a hit. That is the whole heuristic

The trick is jQuery's `dataType: "script"` transport, which injects a `<script>` tag and treats
`load` as existence. 52 plugins × 7 paths = up to 364 requests per run against a stranger's server.

**This method is largely defeated in 2026.** Most hosts and CDNs send
`X-Content-Type-Options: nosniff`, so the browser refuses to execute `readme.txt` as a script and
the hit is missed even when the file is there (kinsta.com returns HTTP 200 and still goes
undetected). Expect false negatives. A reliable rewrite would need a proxy or backend — i.e. a
different project, not a patch.

## The plugin list is data inside index.html

Each entry is an `<li>` with `data-plugin-*` attributes. **`scripts.js` reads only
`data-plugin-slug` and `data-plugin-description`** (plus the `<a href>` and the li's text). The
`name`, `homepage` and `author` attributes are there for readability and nothing parses them.

The slug must be the plugin's folder name under `wp-content/plugins/`, which is what
wordpress.org's API returns as `slug`.

One flat `<ul>`, the two Earth People plugins we still maintain (CMS Tree Page View, Simple
History) on top, then the 50 most popular. It flows into two CSS columns from 768px up.

To refresh the popular half (last done 2026-08-26):

```sh
curl -sSg 'https://api.wordpress.org/plugins/info/1.2/?action=query_plugins&request[browse]=popular&request[per_page]=50'
```

Note `curl -g` — the `[]` in the URL are glob characters otherwise.

Caveat when adding entries: `outputResult()` builds the selector as
`"[data-plugin-slug=" + slug + "]"` with no quotes, so a slug that is not a valid CSS identifier
(one starting with a digit, for example) will break the results list.

## House rules for edits

- **Everything must be https.** The page is served over https, so any `http://` subresource is
  blocked as mixed content and the tool dies silently. This broke the whole thing from roughly 2016
  until it was fixed in 2026. jQuery is pinned with an SRI hash — regenerate it if you bump the
  version.
- **Bump `?v=` on `inc/scripts.js`** in index.html whenever scripts.js changes, or the CDN and
  browsers keep serving the old one.
- **Add a changelog entry** to the `#changelog` section in index.html for user-visible changes.
  Existing entries use `<h5>26 aug 2026</h5>` + `<ul>`.
- No third-party social widgets. The Facebook, Twitter and Google+ buttons were removed in 2026
  once they died; do not reintroduce that class of thing. Google Analytics is the one deliberate
  exception — a GA4 property (`G-R8C1EJX1XG`) in the `<head>`, added 2026-08-26 to replace the
  Universal Analytics snippet that stopped collecting in July 2023.

## Related

- Vault note with hosting, DNS and history: `~/Documents/nvALT/wppluginchecker.earthpeople.se.md`
- Successor tool: https://github.com/EarthPeople/WP-Content-Discovery-Chrome-Extension
- Launch post: https://labs.earthpeople.se/2013/11/detect-wordpress-plugins-with-our-tool/
