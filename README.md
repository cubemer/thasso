# thasso - minimal blogging theme
a theme designed to look good using only CSS

## Installation
to clone this repo to the `/themes` directory of your site run this:

```
git init
git submodule add https://git.sr.ht/~jmcz/thasso.git themes/thasso
echo "theme = 'thasso'" >> hugo.toml
```

1. `git init` ensure your site is a valid git repo
2. `git submodule add ...` clone this repo into `/themes/thasso`
3. `echo ...` ensure your site is linked to the theme

## Configuration
there is one setting applied
- `summaryLength = 1`
