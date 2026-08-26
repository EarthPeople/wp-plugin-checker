# wp-plugin-checker

WordPress Plugin Checker is a web based tool that checks for installed plugins on WordPress sites.

https://wppluginchecker.earthpeople.se/

This is the `gh-pages` branch, which is what GitHub Pages publishes. Pushing here deploys the site.
There is no build step and there are no dependencies — `index.html`, `inc/scripts.js` and
`styles.css` are the whole thing. `CNAME` sets the custom domain, so leave it alone.

The `master` branch holds nothing but a readme.

## How it works

Everything runs in the visitor's browser; this site is static and makes no requests of its own.
It asks the target site for `readme.txt` under the known plugin paths and counts a request that
loads as a hit. The list of plugins to look for is the `<li data-plugin-slug="…">` markup in
`index.html`.

Note that most hosts now send `X-Content-Type-Options: nosniff`, which stops the browser from
loading those files and makes the tool miss plugins that are really there. Expect false negatives.

See `CLAUDE.md` for the details.
