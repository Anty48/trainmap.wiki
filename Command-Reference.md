# Command Reference

## The `trainmap` environment

```latex
\begin{trainmap}[<keys>] ... \end{trainmap}
```

Wraps a `tikzpicture`, fixes the drawing unit to 1 cm, and resets the internal
cursor and trunk state. Any [`/trainmap/` key](Configuration-Keys) may be given
in `<keys>` as a map-wide default. You may freely add ordinary TikZ code
(`\node`, `\draw`, `\coordinate`) inside the environment — that is how the
examples place off-trunk terminals.

## Declaring the trunk

```latex
\settrunk{<y>/<colour>, <y>/<colour>, ...}
```

Declares the parallel tracks that currently make up the common trunk. Each entry
is a vertical offset in centimetres and the colour of that track. May be called
again at any point to change the active bundle (e.g. after a line branches away).

## Stations

| Command | What it draws |
|---------|---------------|
| `\addstation[<keys>]{<name>}` | A **standard station**: a perpendicular tick crossing every track of the trunk, plus a rotated label. |
| `\addterminal[<keys>]{<name>}{<line>}` | A **terminal**: a filled disc in the badge colour, the name in bold. In `fgc` mode a badge with `<line>` is drawn below the disc; in `rodalies` mode the code appears on the end plates. |
| `\addinterchange[<keys>]{<name>}` | An **interchange**: a rounded capsule grouping all trunk tracks, a coloured dot per line, and a bold label. |
| `\addskip[<keys>]` | An **ellipsis** (…) punched into the line, standing in for a run of omitted stations. Behaves like a station (advances the cursor); size the gap with `station step`. |
| `\adddotsend[<keys>]` | **Continuation dots** at a corner *instead* of a terminal, meaning the route runs on off the map. Placed first they trail backwards; placed last, forwards. |

Any `<name>` may contain `\\` to break it across lines. Every station call
**advances the cursor** by `station step` centimetres before drawing, and
publishes the reached position in `\tmlastx` and `\tmlasty`:

```latex
\addstation[name=gracia]{Gràcia}
\edef\gx{\tmlastx}          % \gx now holds Gràcia's x coordinate
```

Passing `name=<id>` additionally creates three reusable coordinates: `(<id>)` at
the top track, `(<id>-mid)` at the band centre, and `(<id>-bot)` at the bottom.

## Tracks, branches and forks

The `<from>` and `<to>` arguments are passed **with their parentheses**, so they
accept explicit coordinates, named nodes or `calc` expressions interchangeably.

| Command | What it draws |
|---------|---------------|
| `\track[<o>]{<from>}{<to>}{<c>}` | A straight track segment. |
| `\branch[<o>]{<from>}{<to>}{<c>}` | A gentle, near-horizontal curved branch. |
| `\forkup[<o>]{<from>}{<to>}{<c>}` | A branch peeling **upwards** (alias `\forkline`). |
| `\forkdown[<o>]{<from>}{<to>}{<c>}` | A branch peeling **downwards**. |
| `\joinline[<o>]{<from>}{<to>}{<c>}` | A branch **merging back** into the trunk. |

Here `<c>` is the colour and `<o>` an optional list of raw TikZ options appended
to the `\draw` (e.g. `[dashed]`).

See also **[Segment Annotations and Trains](Segment-Annotations-and-Trains)**.
