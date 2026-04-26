# kowali.github.io — Hugo Personal Site

Hugo static site (LoveIt theme, master branch, Hugo v0.160+ extended). Single `master` branch.

## Architecture

- **Theme**: [LoveIt](https://github.com/dillonzq/LoveIt) (git submodule in `themes/LoveIt`)
- **Deploy**: GitHub Pages via GitHub Actions (`.github/workflows/hugo.yml`)
- **Content**: Markdown in `content/posts/`, `content/about/`
- **Config**: `hugo.toml` (TOML format)

## Commands

```bash
# Build locally
hugo

# Preview server (builds + hot reload)
hugo server

# New post
hugo new content posts/<slug>.md
```

## Adding Content

```bash
# Create a new post
hugo new content posts/my-new-post.md
# Edit the draft, set draft: false, then commit
```

## Deploy

Push to `master` — the GitHub Action builds and deploys automatically to https://kuwali.github.io/.

## Commit convention

```
Site updated: YYYY-MM-DD HH:MM:SS
```

## Gotchas

- **Analytics**: Current GA ID is UA-style (deprecated). Replace with GA4 ID in `hugo.toml` when ready: `[params.analytics.google].id`
- **Submodule**: The LoveIt theme is a git submodule — always clone with `--recurse-submodules`
- **Images**: External images hosted on Medium CDN (cdn-images-1.medium.com). Consider downloading and storing locally in `static/images/`
- **No built-in comments**: Comment system disabled (`params.page.comment.enable = false`). Enable with Disqus/Giscus if needed
- **Avatar**: Theme expects `/images/avatar.png` — create a placeholder or replace with actual avatar
