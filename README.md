# Codling Project Report

This repository contains a Thai/English computer science project report built
with a custom Khon Kaen University LaTeX template. The document entry point is
`main.tex`; the class and style files, fonts, images, chapters, and bibliography
must remain in their current relative locations.

## Requirements

- A LaTeX distribution with **XeLaTeX** and **Biber**:
  - Windows: [MiKTeX](https://miktex.org/download) or
    [TeX Live](https://www.tug.org/texlive/)
  - Online: [Overleaf](https://www.overleaf.com/)
- The provided fonts are in `theme/fonts/`. Keep this folder alongside the
  template files so the project can find them.

## Build on Windows

Install MiKTeX or TeX Live, then open PowerShell in the project folder and run:

```powershell
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

The extra XeLaTeX runs update references, the table of contents, and page
numbers. The generated report is `main.pdf`.

If `latexmk` is installed, it can run the build sequence automatically:

```powershell
latexmk -xelatex main.tex
```

## Build on Overleaf

1. Upload the project files, preserving the folder structure (or import the
   repository).
2. Set `main.tex` as the **Main document**.
3. In **Menu > Settings**, select **XeLaTeX** as the compiler.
4. Recompile. Overleaf will run Biber as needed for the bibliography.

## Use and customize

- Edit report metadata in `main.tex`, including the project title, student
  details, advisor, course, and submission date.
- Edit the report content in `chapters/`. The current `main.tex` includes
  `chapters/chapter1.tex` and `chapters/chapter4.tex`; add or change `\input`
  commands there if you want to include other chapter files.
- Put citations and bibliography entries in `references.bib`. The document
  uses Biber, so compile with the sequence above after changing references.
- Keep images in `images/` and refer to them using paths relative to `main.tex`.
- The `.cls` and `.sty` files provide the report formatting. Avoid renaming or
  moving them unless you also update the document and its dependencies.

## Project layout

```text
main.tex                 Main document and report metadata
cskkuproject.cls         Report document class
cskkucore.sty            Shared formatting and font setup
cskkufront.sty           Cover and front-matter commands
cskkubib.sty             Bibliography style
chapters/                Report chapter content
frontmatter/             Abstracts, acknowledgements, and symbols
backmatter/              Appendices and biography
theme/fonts/             Bundled Thai and monospaced fonts
theme/kku-logo.png       University logo used by the template
images/                  Figures used by the report
references.bib           Bibliography database
```
