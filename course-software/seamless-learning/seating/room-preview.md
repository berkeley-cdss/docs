---
layout: page
title: Room Preview
parent: Seating
nav_order: 2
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

The format is the same as [for importing a room](#room-sheet-format).

![Loading a room CSV]({{ '/assets/images/seating/preview-upload.png' | relative_url }})

## Room sheet format

Each row of a room sheet is a seat. The columns:

- `row` and `seat` (required) name the seat: row `A` and seat `1` is seat `A1`.
- `x` and `y` (optional) place the seat in the chart. Without them, seats are drawn one after another
  in the order listed, and each new `row` starts a new line.
- Every other column is an attribute, such as `lefty`, `aisle` or `AlternateSeating1`. `TRUE` means the
  seat has it; anything else, including blank, means it doesn't.

For example:

| row | seat | x | lefty | AlternateSeating1 | count |
| --- | --- | --- | --- | --- | --- |
| A | 1 | | TRUE | TRUE | |
| A | 2 | | | | |
| A | 3 | | | TRUE | |
| B | 1 | 0.5 | | | |
| B | 2 | | | TRUE | |
| | | | TRUE | | 4 |

Row A is drawn left to right, and row B on the next line, shifted half a seat to the right. A1 is a
left-handed seat. A1, A3 and B2 make up the `AlternateSeating1` layout. The last row adds four
movable left-handed seats.

These rows describe *fixed* seats, which have a name and a place in the seat map. A room can also have
*movable* seats (loose chairs), which have neither but can still be assigned. For those, leave `row` and
`seat` blank, put the number of such seats in a `count` column, and mark their attributes.

If you map a new room, consider adding it to the
[standard room sheet](https://docs.google.com/spreadsheets/d/16a1uZJl54A5_J2XpyzIBblH7LPlFCKc5Cx86CFTbZTA)
so other courses can use it.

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
