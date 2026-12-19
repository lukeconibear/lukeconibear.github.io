# Instructions

## Requirements

- The rendered CV PDF **must fit on 1 page**. Always verify the page count after rebuilding.

## Install

### Ubuntu (including WSL)

```bash
sudo apt update
sudo apt install pandoc texlive-latex-recommended texlive-fonts-recommended lmodern
```

If Pandoc reports a missing `.sty` file, add `texlive-latex-extra`.

### macOS

```bash
brew install pandoc
brew install --cask mactex
```

## Create PDF

Run from the repository root:

```bash
pandoc cv/luke_conibear_cv.md -o docs/cv/luke_conibear_cv.pdf -V colorlinks=true -V urlcolor=teal -V geometry:margin=0.6in -V pagestyle=empty
```

## Bust browser cache

Update the `?v=YYYY-MM-DD-HHMM` query string (UTC) on the `/cv/luke_conibear_cv.pdf` link in `docs/index.html` to match the build timestamp.

Why: mobile browsers aggressively cache PDFs at the same URL and can keep showing an older version after GitHub Pages' 10-minute `cache-control: max-age=600` expires. Changing `?v=` forces browsers (which key caches by full URL) to fetch the updated PDF when clicking from the homepage. Note that GitHub Pages' Fastly CDN ignores query strings in its cache key, so the CDN still relies on the 10-minute TTL.
