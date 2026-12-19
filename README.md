# Portfolio site

Jekyll site for GitHub Pages (`bashirssimbwa.github.io`). It is built around a `projects` collection, so new projects need no code changes.

## Add a project

Create `_projects/<short-name>.md`:

```yaml
---
title: Project title
summary: One sentence on what it does.
status: In progress      # Working | In progress | Planned
stack: [Python, dbt]
repo: https://github.com/<user>/<repo>
order: 2
---
```

Write the case study below the front matter. The home page and Projects page update on their own.

## Add a post

Create `_posts/YYYY-MM-DD-title.md` with `title:` in the front matter. The Writing link appears in the menu once the first post exists.

## Preview locally

```
bundle install
bundle exec jekyll serve
```

Settings (name, links, email) live in `_config.yml`.
