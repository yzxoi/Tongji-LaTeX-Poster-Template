# Tongji University LaTeX Poster Template

A clean, modern academic poster template for Tongji University, built on the
[Gemini](https://github.com/anishathalye/gemini) Beamer poster theme.

> **Compiler:** XeLaTeX is required.  
> In Overleaf: *Menu → Settings → Compiler → XeLaTeX*

---

## Preview

Four headline color variants are included out of the box (see `demos/`):

**Deep Blue** and **White:**

<p align="middle">
  <img align="top" src="demos/Tongji_Poster_Template_Blue.png" width="45%" />
  <img align="top" src="demos/Tongji_Poster_Template_White.png" width="45%" />
</p>

**Ocean Blue** and **Light Blue:**

<p align="middle">
  <img align="top" src="demos/Tongji_Poster_Template_Ocean.png" width="45%" />
  <img align="top" src="demos/Tongji_Poster_Template_LightBlue.png" width="45%" />
</p>

---

## Quick Start

1. Edit `main.tex` — fill in your title, authors, institute, and content.
2. Replace the placeholder figures and table with your own results.
3. Compile with **XeLaTeX** (twice for stable cross-references).

---

## Changing the Headline Color

Open `beamercolorthemetongji.sty` and uncomment exactly **one** of the four
headline options (lines ~40–48):

| Option | Appearance |
|--------|-----------|
| `bg=tongjiblueprimary, fg=white` | White text on Deep Blue banner *(default)* |
| `bg=white, fg=tongjiblueprimary` | Deep Blue text on White banner |
| `bg=tongjibluebright, fg=white` | White text on Ocean Blue banner |
| `bg=tongjibluelight, fg=tongjiblueprimary` | Deep Blue text on Light Blue banner |

---

## Changing the Poster Size / Orientation

In `main.tex`, edit the `beamerposter` package options:

```latex
% A0 portrait (default)
\usepackage[size=a0,orientation=portrait,scale=1.0]{beamerposter}

% A0 landscape
\usepackage[size=a0,orientation=landscape,scale=1.0]{beamerposter}
```

---

## Column Layout

The template uses two equal columns. To switch to three columns, adjust the
lengths in `main.tex`:

```latex
% 2 columns (default): (3)*\sepwidth + 2*\colwidth = \paperwidth
\setlength{\sepwidth}{0.025\paperwidth}
\setlength{\colwidth}{0.45\paperwidth}

% 3 columns: (4)*\sepwidth + 3*\colwidth = \paperwidth
\setlength{\sepwidth}{0.02\paperwidth}
\setlength{\colwidth}{0.3\paperwidth}
```

Then add `\separatorcolumn` and a third `\begin{column}{\colwidth} ... \end{column}` block.

---

## Logo

The Tongji University logo is in `tongji_logos/`. The `\logoright{}` command
places it in the header. Use `\logoleft{}` for the left side, or both:

```latex
\logoleft{\includegraphics[height=7cm]{tongji_logos/Tongji_Uni_logo.svg.png}}
\logoright{\includegraphics[height=7cm]{tongji_logos/Tongji_Uni_logo.svg.png}}
```

The white-circle `tikzpicture` wrapper in the default template ensures the
logo stays readable on dark banner colors.

---

## File Structure

```
.
├── main.tex                      # Main poster source (start here)
├── beamerthemegemini.sty         # Layout theme (Gemini)
├── beamercolorthemetongji.sty    # Tongji color theme
├── poster.bib                    # BibTeX references
├── tongji_logos/                 # Tongji University logos
└── demos/                        # Pre-compiled demo PNGs
```

---

## Contributing

Contributions are welcome — open a pull request if you have improvements,
additional color themes, or a landscape layout variant.

---

## Acknowledgements

This template is adapted from the
[Stanford LaTeX Poster Template](https://github.com/RylanSchaeffer/Stanford-LaTeX-Poster-Template)
by Rylan Schaeffer, which is itself built on the
[Gemini](https://github.com/anishathalye/gemini) theme by Anish Athalye.

The Tongji University logo used in this template comes from
[TJ-CSCCG/tongji-visual](https://github.com/TJ-CSCCG/tongji-visual) —
many thanks for maintaining high-quality Tongji branding assets.
