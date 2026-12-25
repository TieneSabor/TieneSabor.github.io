# Bo-Ruei Huang — Personal Website

al-folio v1.x Jekyll site served at https://tienesabor.github.io. GitHub Actions (`.github/workflows/deploy.yml`) builds the site on every push to `master` and deploys `_site` to the `gh-pages` branch.

## Branches

- `master` — current al-folio site source.
- `deprecated/undergrad_site` — frozen snapshot of the legacy hand-written HTML site (2022-era undergraduate site). Archive only; not deployed.

## Structure

| Path | What lives there |
|---|---|
| `_config.yml` | site identity, URL (root-hosted, `baseurl:` blank), collections, scholar config |
| `_pages/about.md` | home page (`/`): profile photo, bio, selected papers, socials |
| `_pages/research.md` | `/research/`: publications list from `_bibliography/papers.bib` |
| `_pages/experiences.md` | `/experiences/`: Liquid list over `_experiences/` |
| `_pages/projects.md` | `/projects/`: card grid over `_projects/` |
| `_pages/cv.md` | `/cv/`: redirect to `/assets/pdf/CV.pdf` |
| `_pages/publications.md` | alias redirect `/publications/` → `/research/` (About layout's "selected publications" link expects `/publications/`) |
| `_bibliography/papers.bib` | publications (jekyll-scholar); bib `pdf` = bare filename under `assets/pdf/` |
| `_projects/<slug>.md` | project pages: `layout: page`, `title`, `description`, `img`, `importance`, `category: undergrad`, `related_publications: false` |
| `_experiences/<slug>.md` | experience items: `title`, `description`, `period`, `importance`, optional `img`, optional `link`; collection `output: false` |
| `_data/socials.yml` | social links/icons on About (order = display order) |
| `assets/pdf/` | CV + publication PDFs + DSMC report |
| `assets/img/` | profile photo and project images (budget: `assets/img/` ≤20 MB, rasters ≤500 KB, GIFs ≤3 MB each, `assets/` ≤45 MB) |

Placeholder text uses `[placeholder]` (not `<placeholder>` — angle-bracket names disappear in rendered Markdown). Unknown optional fields (`img`, `link`, `pdf`, `preview`) should be omitted rather than set to placeholder values.

## Local preview

Docker (recommended; host Ruby/Node are not needed):

```bash
docker compose up -d --build    # rebuild image after Gemfile changes
# open http://localhost:8080/
docker compose logs --tail=80
docker compose down
```

Static build check:

```bash
docker compose run --rm jekyll bundle exec jekyll build --destination /tmp/_site
```

Keep `Gemfile.lock` tracked by git: `bin/entry_point.sh` deletes it when untracked and runs `bundle install` at container start, generating root-owned files in the mounted checkout.

## Deploy prerequisites (manual GitHub settings)

1. Settings → Actions → General → Workflow permissions: **Read and write**.
2. Settings → Pages → Source: **Deploy from a branch** → `gh-pages` / root.
3. Push `master`; `deploy.yml` builds with Jekyll and pushes `_site` to `gh-pages`.

## Editing notes

- This is an al-folio v1.x site: do not copy gem-owned runtime files (`_layouts/`, `_includes/`, `_sass/`, `_scripts/`, `assets/tailwind/`, `tailwind.config.js`, `assets/webfonts/`) into the repo. Customize through content and config; runtime behavior lives in the pinned gems (`Gemfile` and `_config.yml` plugin lists must agree).
- Keep `baseurl:` blank for the `tienesabor.github.io` user site and `url: https://tienesabor.github.io`.
- Responsive WebP variants are generated at build time by `jekyll-imagemagick`; originals stay in `assets/img/`.
- Demo content is removed; there are no `_posts`, `_news`, `_books`, or `_teachings`.
