# santiago-lopez.de

Personal homepage, built with [Jekyll](https://jekyllrb.com/) on the
[al-folio](https://github.com/alshedivat/al-folio) theme (see `LICENSE`).

## Local preview

Requires Ruby (version in `.ruby-version`), Bundler and ImageMagick.

```sh
bundle config set --local path vendor/bundle   # once
bundle install
bundle exec jekyll serve                       # http://localhost:4000
```

## Deployment

Every push to `main` triggers `.github/workflows/deploy.yml`, which builds
the site and publishes it via GitHub Pages (Settings → Pages → Source:
"GitHub Actions"). The custom domain is configured in those settings;
the `CNAME` file is kept only as a record.

The same workflow runs [html-proofer](https://github.com/gjtorikian/html-proofer)
on the built site. A failed `check-links` job does not block deployment; it
means a link needs fixing. Run it locally with:

```sh
bundle exec jekyll build && bundle exec htmlproofer _site --no-enforce-https --allow-missing-href
```

## Where things live

| What | Where |
|------|-------|
| About page, profile | `_pages/about.md`, `assets/img/SanS.jpg` |
| Publications | `_bibliography/papers.bib` (years listed in `_pages/publications.md`) |
| Teaching | `_pages/teaching.md` |
| Projects | `_projects/*.md` |
| News | `_news/*.md` |
| Blog (not yet enabled) | `blog/index.html`, blog settings in `_config.yml` |
