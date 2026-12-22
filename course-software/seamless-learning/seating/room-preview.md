---
layout: page
title: Room Preview
parent: Seating
nav_order: 1
---

# Room Preview

Room Preview is a scratchpad for room spreadsheets, linked in the
[seating app]({% link course-software/seamless-learning/seating.md %})'s header for anyone signed in. Load a room
file, see its seat map (where each seat sits), build a new layout (a named set of seats, such as alternate
seating) and export it. Nothing on this page is saved to an exam.

## Loading a room

Either upload one room tab of the standard room sheet, or select the range in the sheet and paste it
straight in: columns may be separated by commas or tabs: then click **Preview room**. No room file
at hand? **Preview an example room**, at the top, previews rows A–B of Soda 306. Its rows stay in the paste box, so you
can edit them and click **Preview room** again.

The format is the one the room import already accepts: `row` and `seat` name the seat (`A` + `1` →
`A1`), optional `x`/`y` move where it is drawn, a blank `row`/`seat` with a `count` describes movable
seats, and every other column is a flag that is on when the cell says `TRUE`.

![Loading a room CSV]({{ '/assets/images/seating/preview-upload.png' | relative_url }})

## Columns: attributes vs. layouts

Column names are lowercased on import. A column is a **seat attribute** if its name is one the app
knows:

| Group | Columns |
| --- | --- |
| Handedness | `lefty`, `righty` |
| Condition | `broken`, `damaged`, `unusable` |
| Placement & use | `aisle`, `front`, `back`, `center`, `corner`, `window`, `table`, `power`, `walkingrow`, `movable`, `reserved`, `restricted`, `dsp` |

Every other column is a **layout**: a named set of seats, such as `AlternateSeating1`,
`2/3 Seating`, `2050VLSB` or `CS61C_SP26_ALT3`. Layouts keep the spelling from the file and are
listed first in the highlight dropdown.

A column with any other name is treated as a layout. To have a new attribute added,
[open an issue](https://github.com/berkeley-cdss/seating/issues) or contact the maintainers.

## Reading the seat map

Pick a layout or attribute from **Highlight seats belonging to** and the seat map shows which seats
are in it.

![Highlighting a layout]({{ '/assets/images/seating/preview-highlight.png' | relative_url }})

| Marking | Meaning |
| --- | --- |
| Berkeley Blue | In the current selection |
| Light grey | Not in it |
| Red with a slash | `broken`, `damaged` or `unusable` |
| Gold ring | Hovered or focused |
| `L` | Lefty desk. Righty desks and desks that work either way are unlabelled |
| Gold dot | Restricted use: `dsp`, `reserved`, `restricted`, `walkingrow` or `movable` |

Hover a seat for its name and attributes. The legend lists every column in the file with a live
count.

![Legend]({{ '/assets/images/seating/preview-legend.png' | relative_url }})

## Building a layout

**Create new layout** selects the whole room and shows the name field. From there:

- click a seat to add or remove it
- **Select all**, **Deselect all**, **Invert selection**, **Deselect broken seats**
- right-click a seat to toggle its attributes: mark a chair broken, flag a seat as DSP

![Per-seat attribute menu]({{ '/assets/images/seating/preview-menu.png' | relative_url }})

**Export CSV** writes the file back out with its original columns, your edits, and one new column
named after the layout. Import that file as a room and the new layout is selectable like any other.

![Editing and exporting]({{ '/assets/images/seating/preview-edit.png' | relative_url }})
