# TrainMap

**TrainMap** (`trainmap`) is a small LaTeX package, built on TikZ, for drawing
schematic railway and transit line diagrams *declaratively* — in the style of
the FGC / Rodalies de Catalunya line diagrams.

Instead of positioning every node by hand, you describe a line as a sequence of
stations and terminals; the package advances an internal cursor, draws the track
segments, places the station symbols and rotated labels, and even folds very
long lines onto several rows.

## Pages

- **[Installation](Installation)** — the two files, texmf trees, editor setup.
- **[Command Reference](Command-Reference)** — the environment, trunk, stations,
  tracks, branches and forks.
- **[Configuration Keys](Configuration-Keys)** — every `/trainmap/` key.
- **[Segment Annotations and Trains](Segment-Annotations-and-Trains)** — text
  between stops, dimension arrows, and train icons.

## At a glance

```latex
\documentclass[border=10pt]{standalone}
\usepackage{trainmap}
\begin{document}
\begin{trainmap}[mode=rodalies, station step=2.0, badge color=tmS1]
  \settrunk{0/tmS1}
  \addterminal{Pl. Espanya}{S1}
  \addstation[text between={1.2 km}]{Magòria}
  \addinterchange{Sant Josep}
  \addterminal{Cornellà}{S1}
\end{trainmap}
\end{document}
```

## Two map styles (`mode`)

- **`mode=fgc`** (default) — every track of the trunk is drawn at once; each
  terminal carries a coloured badge with its line code. The classic multi-line
  FGC schematic.
- **`mode=rodalies`** — a single line is drawn, and its code appears on a square
  plate at each end. Suited to long single lines, usually combined with the
  serpentine (snake) wrapping layout.

## Links

- Source repository: <https://github.com/Anty48/trainmap>
- Full user manual: `trainmap-doc.pdf` (source `trainmap-doc.tex`) in the repo.
- Licence: LaTeX Project Public License (LPPL) v1.3c or later.
