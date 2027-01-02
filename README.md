# thasso

A small [Hugo](https://gohugo.io) theme for personal blogs. One short stylesheet, two fonts, no framework.

[Demo](https://thasso.netlify.app) · in use at [jmcz.page](https://jmcz.page)

![A thasso home page: a deep blue banner with the title and two menu links, above post previews on a warm off-white background](images/screenshot.png)

## Install

Needs Hugo 0.158.0 or newer. The extended edition isn't required.

From your site's folder:

```bash
git submodule add https://github.com/cubemer/thasso.git themes/thasso
echo "theme = 'thasso'" >> hugo.toml
```

If your site isn't a git repo yet, run `git init` first. If `hugo.toml` already has a `[section]` in it, put the `theme` line above the first one instead of using `echo`.

## Configure

The header links to home and `/posts` by default. Define `menus.main` in your own `hugo.toml` to change that.

Hugo doesn't pass these two settings from a theme to a site, so add them yourself. `summaryLength` goes above the first `[section]`:

```toml
summaryLength = 1        # short post previews on the home page

[markup.highlight]
style = "xcode-dark"     # code block colors
```

The home page shows your five newest posts.

### Colors

Copy `assets/css/main.css` into your site at the same path and edit the variables near the top. `--banner` sets the accent, and links use the same color.

### Fonts

Text is set in Red Hat Display, which ships with the theme under the [SIL Open Font License](static/fonts/red-hat-display-LICENSE.txt).

Headlines use [Satoshi](https://www.fontshare.com/fonts/satoshi). Its license doesn't allow sharing the files in a repo like this one, so visitors' browsers load it from Fontshare. To avoid that request, download Satoshi, put `Satoshi-Bold.woff2` in your site's `static/fonts/`, and create `layouts/partials/head/fonts.html` in your site:

```html
<style>
  @font-face {
    font-family: Satoshi;
    font-weight: 700;
    font-display: swap;
    src: url("{{ "fonts/Satoshi-Bold.woff2" | relURL }}") format("woff2");
  }
</style>
```

If your site's repo is public, keep the font file out of it. Leave `fonts.html` empty to use Red Hat Display for headlines too.

## Work on the theme

The folder must be named `thasso`:

```bash
git clone https://github.com/cubemer/thasso.git
hugo server --source thasso/exampleSite --themesDir ../..
```

Each push builds the example site on the oldest supported Hugo and a current one.

## License

A [blessing](LICENSE) in place of a copyright notice.
