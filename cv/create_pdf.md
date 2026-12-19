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
