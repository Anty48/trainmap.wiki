# Segment Annotations and Trains

Two families of per-station keys decorate a map beyond the stations themselves:
captions on the **segment that follows** a station, and small **train icons**.

## Text between stops

`text between={...}` prints a caption **below the line**, on the stretch of track
between that station and the next one. By default a `<->` dimension line is drawn
just under the track, with the caption hanging **below the arrow**, as if to say
*"this stretch measures so much"*.

| Key | Default | Meaning |
|-----|---------|---------|
| `text between` | (empty) | The caption drawn under the following segment. |
| `text between side` | `center` | `left`, `center` or `right` end of the segment. |
| `text between arrows` | `true` | Draw the `<->` dimension line (set `false` to hide it). |
| `text between color` | `black` | Colour of both the text and the arrows. |

The arrow hugs the line and the caption sits **below it**, so neither the arrow
nor the text ever touches the track (nor collides with the rotated station
labels above).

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
repository.

## Omitted stops and continuations

When only a few stops of a long line matter, break the line instead of listing
every station.

| Command | What it draws |
|---------|---------------|
| `\addskip[<keys>]` | An **ellipsis** (…) punched into the track — "many stations here, not listed". It behaves like a station (it advances the cursor); size the gap with `station step`. |
| `\adddotsend[<keys>]` | **Continuation dots** at a corner *instead* of a terminal — "the line carries on beyond this diagram". Placed **first** it trails backwards (the line arrives from off-map); placed **last** it trails forwards. |

```latex
\begin{trainmap}[mode=rodalies, station step=2.4, badge color=tmR1]
  \settrunk{0/tmR1}
  \adddotsend                    % the line arrives from off-map
  \addstation{Blanes}
  \addstation[text between={38 km}]{Maçanet}
  \addskip                       % a run of omitted stops
  \addinterchange{Barcelona\\Sants}
  \addskip[station step=3.0]      % a wider omitted stretch
  \addstation{Vilanova}
  \adddotsend[station step=1.0]   % ... and the line carries on
\end{trainmap}
```

> **Note:** LaTeX command names cannot contain underscores, so the continuation
> command is `\adddotsend` (no underscores).

## Resizing the whole map

The `scale` key zooms the entire diagram as a single graphic — track widths, text
and spacing all grow (or shrink) by the same factor, keeping the proportions:

```latex
\begin{trainmap}[mode=rodalies, badge color=tmR4, scale=1.4]  % 40% bigger
  \settrunk{0/tmR4}
  \addterminal{Reus}{R4} \addskip \addterminal{Tarragona}{R4}
\end{trainmap}
```

These features are shown in `examples/skip_and_continuation.tex` and
`examples/scaled_map.tex`. See also **[Configuration Keys](Configuration-Keys)**
and the **[Command Reference](Command-Reference)**.
