# Patrick Diehl’s website

This site uses the [al-folio](https://github.com/alshedivat/al-folio) v1 runtime
for Jekyll.

## Local development

Install Ruby and Bundler, then run:

```bash
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000` to preview the website.

The first successful `bundle install` creates `Gemfile.lock`; commit that file
to make local and GitHub Actions builds reproducible.

## Deployment

The included GitHub Actions workflow deploys the generated site to GitHub Pages
after a push to `main`. In the repository settings, set **Pages → Build and
deployment → Source** to **GitHub Actions**. The existing `CNAME` file preserves
the `www.diehlpk.de` custom domain.

## Content

- `_pages/` contains the static website pages and navigation configuration.
- `_posts/blog/` retains the existing blog posts and their URLs.
- `assets/` contains only content that is still referenced by retained pages or
  blog posts.
- `_data/socials.yml` holds public profile identifiers.

The former LaTeX source tree is intentionally not included in this migration.
Its BibTeX publication data has been imported independently into
`_bibliography/papers.bib`. See `MIGRATION.md` for the removal checklist.
