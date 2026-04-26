# kowali.github.io — Personal Blog

Hexo static site (NexT v6.6.0, Pisces scheme). Only built/deployed output is versioned — no Hexo source (`_config.yml`, `source/`, `themes/`, `package.json`) lives in this repo.

## Architecture

- Single-branch (`master`), GitHub Pages deploy site
- Deploy target: `git@github.com:kuwali/kuwali.github.io.git`
- Posts are pre-rendered static HTML in `/2017/` subdirectories
- Theme CSS in `/css/main.css`, client JS in `/js/src/`, static assets in `/images/`
- Hexo source/repo is not present here — if you need to generate new posts, the Hexo project lives elsewhere

## Editing

To modify the **deployed site directly** (no build toolchain available):

- Edit HTML files in-place under `/2017/` for posts, `/about/index.html`, `/index.html`, etc.
- Theme CSS/JS lives under `/css/`, `/js/`, `/lib/` — edits require commit and push
- Static images go in `/images/`

## Deploy

```bash
git push origin master
```

Push to `master` updates the site at https://kuwali.github.io/ (GitHub Pages).

## Commit convention

All commits use the message format:

```
Site updated: YYYY-MM-DD HH:MM:SS
```

## Adding new posts (when Hexo source is available)

From the Hexo source project (not this repo):

```bash
hexo new "Post Title"
hexo generate
hexo deploy
```

Deployed output lands in `public/`, which is what gets committed here.

## Gotchas

- **No dev server** — there's no `hexo server` or local preview available in this checkout
- **No package manager** — no `npm`, `yarn`, or lockfile; all JS/CSS libraries (jQuery, FontAwesome, Velocity) are vendored in `/lib/`
- **Hardcoded data** — Google Analytics ID (`UA-131468917-1`), Algolia config, and author info are baked into the HTML
- **Published post count**: 5 posts (2017), 2 tags pages, 2 category pages
