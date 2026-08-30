# Configuration Keys

All keys live under `/trainmap/`. Set them on the environment for a map-wide
default, or in a command's `[ ... ]` to override a single element.

| Key | Default | Meaning |
|-----|---------|---------|
| `mode` | `fgc` | `fgc` (all lines) or `rodalies` (single line). |
| `line code` | (empty) | Code on the end plates in `rodalies` mode. If empty, taken from the first `\addterminal`. |
| `line color` | `black` | Fallback colour of a single track. |
| `track width` | `2pt` | Stroke width of a track. |
| `station color` | `black` | Colour of the station tick mark. |
| `station width` | `1.8pt` | Stroke width of the tick mark. |
| `terminal size` | `8pt` | Diameter of the terminal disc. |
| `terminal border` | `1.4pt` | Border width of the terminal disc. |
| `badge color` | `black` | Background colour of the line badge. |
| `capsule width` | `12pt` | Outer width of the interchange capsule. |
| `capsule inner` | `8pt` | Inner (white) width of the capsule. |
| `capsule color` | `black` | Border colour of the capsule. |
| `station step` | `1.6` | Horizontal distance between stations (cm). |
| `track sep` | `0.16` | Suggested vertical gap between parallel tracks (cm). |
| `scale` | `1` | Uniform zoom of the whole map (lines, text and spacing together). |
| `max width` | `0` | Wrap to a new row past this x (cm); `0` = off. |
| `row sep` | `2.6` | Vertical distance between wrapped rows (cm). |
| `label angle` | `45` | Rotation of the station labels (degrees). |
| `label position` | `above` | `above` or `below` the track. |
| `corr` | (empty) | Correspondence chips, as a `CODE/colour, ...` list. |
| `text between` | (empty) | Text under the segment *after* this station. |
| `text between side` | `center` | `left`, `center` or `right` placement of that text. |
| `text between arrows` | `true` | Draw a `<->` dimension line just under the track, with the caption below it. |
| `text between color` | `black` | Colour of the annotation text and arrows. |
| `train` | `false` | Draw a small train icon *at* this station. |
| `train on segment` | `false` | Draw the train icon on the *following* segment. |
| `train color` | `black` | Body colour of the train icon. |
| `train scale` | `1` | Scale factor of the train icon. |
| `name` | (empty) | Id → creates named coordinates `(<id>)`, `(<id>-mid)`, `(<id>-bot)`. |

The last four `text between*` and four `train*` keys are covered in detail on
**[Segment Annotations and Trains](Segment-Annotations-and-Trains)**.

## Predefined colours

The package defines the official line colours of **Rodalies de Catalunya**
(`tmR1`, `tmR2`, …, `tmR17`, plus `tmRL1`, `tmRL2`, `tmRG1`, `tmRT1`, `tmRT2`)
and **FGC** (`tmL6`, `tmL7`, `tmL12`, `tmS1`, `tmS2`, `tmL8`, `tmR5`, `tmR50`,
`tmR6`, `tmR60`). You may also use any `xcolor` colour, such as `red` or
`blue!60!black`.
