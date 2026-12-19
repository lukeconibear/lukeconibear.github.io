# Instructions

## Install

```
brew install pandoc
brew install --cask mactex
```

## Create PDF

```
pandoc cv/luke_conibear_cv.md -o docs/cv/luke_conibear_cv.pdf -V colorlinks=true -V urlcolor=teal -V geometry:margin=0.75in -V pagestyle=empty
```

## Bust browser cache

Update the `?v=YYYY-MM-DD` query string on the `/cv/luke_conibear_cv.pdf` link in `docs/index.html` to match the build date.

Why: mobile browsers aggressively cache PDFs at the same URL and can keep showing an older version after GitHub Pages' 10-minute `cache-control: max-age=600` expires. Changing `?v=` forces browsers (which key caches by full URL) to fetch the updated PDF when clicking from the homepage. Note that GitHub Pages' Fastly CDN ignores query strings in its cache key, so the CDN still relies on the 10-minute TTL.
