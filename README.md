# latex-portfolio

My CV written in LaTeX. The content is adapted from my LinkedIn profile, and the focus of this project is the layout and structure of the source code. The source is a single, commented `.tex` file, so it also serves as a small example of how I structure LaTeX documents.

**Download:** [cv.pdf](cv.pdf)

## What is in this repository

| File | Description |
| --- | --- |
| `cv.tex` | LaTeX source of the CV |
| `cv.pdf` | Compiled CV (one page, A4) |
| `README.md` | This file |

## Design

A two-column layout: a narrow left column for contact details, skills, languages and certifications, and a wider right column for experience and education. The layout is built from a few small custom macros, so adding a new job or section takes one line:

- `\entry{title}{organisation}{time and place}` – a work or education entry
- `\rsection{Title}` / `\lsection{Title}` – section headings for the right and left column
- `\field{label}{value}` – a labeled field in the left column
- `\photoslot` – shows `photo.jpg` or `photo.png` if present, otherwise an empty frame

Packages used: `helvet` (Arial-like font), `geometry`, `xcolor`, `enumitem`, `graphicx`, `tikz` (column divider) and `hyperref` (clickable email and LinkedIn links).
