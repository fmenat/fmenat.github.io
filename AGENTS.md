# AGENTS.md

## Build and preview

- Use Ruby 3.2 (CI and Docker) and run `bundle install` from the root. The `github-pages` gem selects the Jekyll version; `Gemfile.lock` is local and ignored.
- Match CI with `JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter`. This is the site check; there is no configured test or lint command. The build workflow runs after `Cleanup bad PR`, rather than directly on pushes.
- Preview at `http://localhost:4000` with `bundle exec jekyll serve --livereload` or `docker compose up --build` (which layers `_config_docker.yml` over `_config.yml`). Restart after config edits. `_site/` is generated.
- Only use npm for the JS bundle: `npm install`, then `npm run build:js` after changing inputs such as `assets/js/_main.js` or `assets/js/theme.js`. Update the tracked `assets/js/main.min.js`; `_includes/scripts.html` loads it and Jekyll does not rebuild it. Jekyll does compile `assets/css/main.scss` from `_sass/`, with theme variants selected by `site_theme`.

## Content

- `_pages/about.md` is `/`; the sidebar profile defaults to `_config.yml` → `author`. The header comes from `_data/navigation.yml`, where CV links directly to `files/cv.pdf` and News points to `/year-archive/`, populated from `_posts/`.
- The Publications and Teaching pages list `_publications/` and `_teaching/` through `_includes/archive-single.html`. Publication `category` must match a `_config.yml` `publication_category` key (e.g. `manuscripts` or `conferences`) to appear in the index. Existing entries explicitly use `/publication/<id>` (singular); preserve those URLs. `header.teaser` is a filename under `images/`.
