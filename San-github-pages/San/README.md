# Santhosh Kumar I A — Portfolio

Static, single-file portfolio site. No build step, no dependencies to install — plain HTML/CSS/JS in one file, plus a downloadable resume PDF.

## Files

- `index.html` — the entire site (markup, styles, and scripts are all inline in this one file)
- `Santhosh_Kumar_Resume.pdf` — downloadable resume, linked from the site with a relative path
- `.nojekyll` — tells GitHub Pages to skip Jekyll processing (kept for safety; this repo has no `_`-prefixed files, but it avoids any future build surprises)

## Deploy to GitHub Pages

Repo: `https://github.com/San-mecpro-0912/San`
Live URL once enabled: `https://san-mecpro-0912.github.io/San/`

1. Push these files to the root of the `main` branch (or a `docs/` folder — see below).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Branch: `main`, Folder: `/ (root)` — click **Save**.
5. Wait 1-2 minutes, then visit `https://san-mecpro-0912.github.io/San/`.

If you'd rather deploy from a `docs/` folder instead of repo root, put these same files inside a `docs/` folder and choose Folder: `/docs` in step 4 instead.

## Why no base-path config is needed

This is a plain static site — not a React/Vite/webpack build. There's no bundler, so there's no `base` setting to configure. Every asset reference in `index.html` is either:
- a relative path (`Santhosh_Kumar_Resume.pdf`), which resolves correctly under `/San/` automatically, or
- an absolute `https://` URL (Google Fonts, LinkedIn), or
- an in-page anchor (`#about`, `#contact`, etc.) or `mailto:` / `tel:` link.

There are no root-relative paths (starting with `/`) and no localhost references, so nothing needs to change for the `/San/` subpath.

## Updating the resume

Replace `Santhosh_Kumar_Resume.pdf` with a new file of the **same name** to update the download without touching `index.html`. If you rename the file, update the two `href="Santhosh_Kumar_Resume.pdf"` references in `index.html` (hero section and Resume CTA section) to match.
