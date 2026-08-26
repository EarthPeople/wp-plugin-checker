# WordPress Plugin Checker

An online web based tool to check for WordPress plugins on sites.

Test it here: [wppluginchecker.earthpeople.se](https://wppluginchecker.earthpeople.se).

## The code is on the `gh-pages` branch

This branch (`master`) holds nothing but this readme. The site itself — `index.html`, the
JavaScript, the CSS and the `CNAME` file — lives on
[`gh-pages`](https://github.com/EarthPeople/wp-plugin-checker/tree/gh-pages), which is the branch
GitHub Pages publishes from.

A plain `git clone` checks out `master` and looks empty. Clone the right branch instead:

```sh
git clone -b gh-pages https://github.com/EarthPeople/wp-plugin-checker.git
```

Pushing to `gh-pages` deploys the site. There is no build step and there are no dependencies.
