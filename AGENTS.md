# AGENTS.md

## Stack & commands
- Hugo static site using the `nuno` theme as a git submodule at `themes/nuno`. Never edit the submodule; override files in the site root (`layouts/`, `assets/`, `i18n/`).
- Fresh checkout/CI must run `git submodule update --init --recursive` before building.
- No package manager, test suite, or linter. Verify changes with `hugo --gc --minify`.
- `buildDrafts = false`, so verify draft content with `hugo --gc --minify --buildDrafts -d /tmp/opencode/build`. `public/` and `resources/` are generated and gitignored.

## Content types & taxonomies
- Posts: `content/posts/`, using `tags`, `categories`, `series`.
- Projects: `content/projects/` with custom layouts in `layouts/projects/`. Front matter uses `status`, `technologies`, `project_tags`, `repo`, `demo`, and `carousel` (list of `{image, alt, caption}`).
- Post tags and project tags are separate taxonomies. Hugo expects the plural config value as the front matter key: `project_tag = "project_tags"` → `project_tags:`; `technology = "technologies"` → `technologies:`. URLs are `/project_tags/<term>/` and `/technologies/<term>/`.
- `/projects` includes buttons for all project tags and all technologies. `/projects` single pages link tags/technologies to term pages and render the carousel (inline JS in `layouts/projects/single.html`, CSS in `layouts/partials/head.html`).
- Keep `archetypes/` and `static/admin/config.yml` (Sveltia CMS) in sync when adding content fields. Post, project, and certification entries are leaf bundles (`<slug>/index.md`); CMS uploads stay beside the entry and are referenced by bare filename (e.g. `foo.png`). Top-level pages stay flat. Shared site assets (such as the portrait) remain under `assets/images`.
- Sveltia CMS is configured to commit directly to `main` in `static/admin/config.yml`, even if local work is on another branch.

## Theme overrides
- `hugo.toml`: site params, menus, taxonomies, `mainSections = ["posts"]`.
- `layouts/partials/head.html`: custom purple (default) and blue ground palettes, per-ground accents, print styles, tag-pill CSS, and carousel CSS.
- `layouts/partials/footer.html`, `layouts/partials/scripts.html`, `layouts/_default/single.html`: site overrides.
- `layouts/posts/list.html`: `/posts` list page with All tags / All series buttons.
- `assets/js/app.js`: overrides theme JS; the ground toggle cycles purple ↔ blue.
- `i18n/en.toml`: site copy additions (labels for tags, series, projects, carousel, etc.).
