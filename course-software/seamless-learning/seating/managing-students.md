---
layout: page
title: Managing Students
parent: Seating
nav_order: 1
---

# Managing Students

More about the students in a [seating]({% link course-software/seamless-learning/seating.md %}) exam: importing them from a file or sheet, exporting them, and
keeping them in or out of particular rooms. To import your bCourses roster and set other preferences, see
[Step 5]({% link course-software/seamless-learning/seating.md %}#step-5-import-students) and [Step 6]({% link course-software/seamless-learning/seating.md %}#step-6-set-student-preferences).

## Importing students from a file or sheet

On the **Add/Update Students** page, give one of:

- a CSV, TSV or Excel (`.xlsx`) file (an Excel file's first sheet is used),
- rows pasted straight from a spreadsheet, separated by commas or tabs, or
- a Google Sheet's link and tab name. Share the sheet with the address shown on the page, as a Viewer:
  it doesn't have to be public.

Then click **Import**.

The first row names the columns, in any order and in any case:

- **Required:** `bcourses id`, `email` and `name`. The bCourses ID is the student's bCourses user ID. The
  column may also be called `canvas id`, as older exports call it. The bCourses roster import and the [export](#exporting-students)
  fill it in for you.
- **Optional:** `student id`.
- **Preferences:** one column per attribute, such as `lefty`. `true` means the student wants it,
  `false` means they avoid it, and blank means no preference. A `room:<room id>` column does the same
  for a room (see [Room preferences](#room-preferences)).
- **Seats:** `seat id`, or `session name` and `seat name`, to import seats you have already assigned.

The other columns of the [export](#exporting-students) (`emailed`, `room id`, `public seat url`) are
reserved, so they can't be used as preference names.

For example:

| bcourses id | email | name | student id | lefty | front | room:23 |
| --- | --- | --- | --- | --- | --- | --- |
| 1234567 | `oski@berkeley.edu` | Oski Bear | 3030000001 | true | | |
| 1234568 | `ada@berkeley.edu` | Ada Lovelace | 3030000002 | | false | |
| 1234569 | `alan@berkeley.edu` | Alan Turing | 3030000003 | | | true |

Oski wants a left-handed seat, Ada avoids the front, and Alan must sit in the exam's room with ID 23
(see [Room preferences](#room-preferences)). Blank cells are no preference.

## Import options

When you import students who are already in the exam, the options decide what happens to their data.
Students are matched by bCourses ID.

| Option | Choices |
| --- | --- |
| **Unseat students whose seat no longer fits their updated preferences** | Checked (the default), a student whose new preferences rule out their seat loses it. Unchecked, they keep it. |
| **Seats listed in the import** | Use the seat only if it fits the student's preferences (the default), always use it, or ignore it. Not used by the bCourses roster import, which has no seats. |
| **Name, email and student ID of students already in this exam** | Merge: take the import's values, but keep the old value where the import is blank (the default). Replace: take the import's values, blanks included. Keep: don't change them. |
| **Preferences of students already in this exam** | The same three choices as above. Merge is the default, because the bCourses roster has no preferences, so replacing would clear them all. |
| **Students in the import but not yet in this exam** | Add them (the default), or skip them. |
| **Students in this exam but not in the import** | Keep them (the default), or remove them and their seats. With the bCourses roster, removing drops students who have left the course in bCourses, along with anyone added another way who isn't in the roster. |

## Exporting students

The **Export** icon (the download arrow) on the students page downloads the exam's students as a CSV
file. Importing that file **into the same exam** brings back exactly what was exported: names,
preferences and seats.

The file has these columns, then one per preference:

`name`, `email`, `student id`, `bcourses id`, `session name`, `seat name`, `emailed`, `room id`,
`seat id`, `public seat url`

`session name`, `seat name` and `public seat url` are there for you to read.

## Room preferences

For an exam in more than one room or session, you can keep some students in a particular room: for
example, every student with DSP accommodations in the DSP room. Set the students' **New Room Wants** or
**New Room Avoids** when [editing them]({% link course-software/seamless-learning/seating.md %}#step-6-set-student-preferences).

![Update profile page with room preferences selected]({{ '/assets/images/seating/staff-students-room-prefs.png' | relative_url }})

In an imported file, use a `room:<room id>` column instead. A room's ID is the number at the end of its
address: the room at `.../exams/midterm_1/rooms/23/` has ID 23. To keep a student out of that room, add
a `room:23` column and put `false` in their row.

If you delete a room that students want, the students page offers to remove it from their preferences: a
student who only wants deleted rooms can't be seated.
