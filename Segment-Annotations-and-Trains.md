# Segment Annotations and Trains

Two families of per-station keys decorate a map beyond the stations themselves:
captions on the **segment that follows** a station, and small **train icons**.

## Text between stops

`text between={...}` prints a caption **below the line**, on the stretch of track
between that station and the next one. By default the caption is flanked by a
`<->` dimension line, as if to say *"this stretch measures so much"*.

| Key | Default | Meaning |
|-----|---------|---------|
| `text between` | (empty) | The caption drawn under the following segment. |
| `text between side` | `center` | `left`, `center` or `right` end of the segment. |
| `text between arrows` | `true` | Draw the `<->` dimension line (set `false` to hide it). |
| `text between color` | `black` | Colour of both the text and the arrows. |

The caption is placed **under the track** so it never collides with the (rotated)
station labels above.

```latex
\begin{trainmap}[mode=rodalies, station step=2.8, badge color=tmS1]
  \settrunk{0/tmS1}
  \addterminal{Pl. Espanya}{S1}
  \addstation[text between={1.2 km}]{Magòria}                 % centred + arrows
  \addstation[text between={Túnel}, text between side=left,
              text between color=tmR8]{Ildefons Cerdà}        % left, recoloured
  \addstation[text between={sense fletxes},
              text between arrows=false]{Gornal}              % no arrows
  \addterminal{Cornellà}{S1}
\end{trainmap}
```

> **Note:** the annotation belongs to the segment *leaving* the station on which
> the key is set. It is drawn straight, so it is intentionally skipped across a
> serpentine U-turn.

## Train icons

A small train pictogram can be dropped either **at** a station or **on** the
segment leaving it.

| Key | Default | Meaning |
|-----|---------|---------|
| `train` | `false` | Draw the train icon *at* this station. |
| `train on segment` | `false` | Draw the train icon on the *following* segment. |
| `train color` | `black` | Body colour of the icon. |
| `train scale` | `1` | Scale factor of the icon. |

```latex
\begin{trainmap}[mode=rodalies, station step=2.8, badge color=tmS1]
  \settrunk{0/tmS1}
  \addterminal[train=true]{Pl. Espanya}{S1}       % a train waiting at the head
  \addstation{Magòria}
  \addinterchange[train on segment=true]{Sant Josep}  % train on the next stretch
  \addterminal{Cornellà}{S1}
\end{trainmap}
```

Both features are shown together in `examples/segment_annotations.tex` in the
repository. See also **[Configuration Keys](Configuration-Keys)** and the
**[Command Reference](Command-Reference)**.
