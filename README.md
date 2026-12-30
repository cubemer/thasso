# thasso

A small [Hugo](https://gohugo.io) theme for personal blogs. One short stylesheet, system fonts, no web fonts or framework.

[Demo](https://thasso.netlify.app) · in use at [jmcz.page](https://jmcz.page)

![A thasso home page: a title, two menu links and post previews on a warm off-white background](images/screenshot.png)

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

The home page shows your five newest posts. To change the colors or width, copy `assets/css/main.css` into your site at the same path and edit it there.

## Work on the theme

The folder must be named `thasso`:

```bash
git clone https://github.com/cubemer/thasso.git
hugo server --source thasso/exampleSite --themesDir ../..
```

Each push builds the example site on the oldest supported Hugo and a current one.

## License

A [blessing](LICENSE) in place of a copyright notice.
