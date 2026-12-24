# How-To

Public field guides, published with GitHub Pages: https://ahmedfayaz-builds.github.io/how-to/

## Add a post

1. Create `_posts/YYYY-MM-DD-slug.md` (the slug becomes the URL: `/how-to/slug/`).
2. Add front matter with `title`, `description`, and `kicker`. The `post` layout is applied by default from `_config.yml`.
3. Write the body in Markdown. Start headings at `##`; the layout renders the page title.
4. Commit and push to `main`. The `Deploy GitHub Pages` workflow builds and publishes the site.

## Structure

- `index.html` and `_layouts/home.html` — guide index
- `_layouts/default.html` — shared shell and styles
- `_layouts/post.html` — guide page layout
- `_posts/` — guide content
