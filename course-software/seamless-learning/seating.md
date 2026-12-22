---
layout: page
title: Seating
parent: Seamless Learning
nav_order: 2
---

# Seating

The seating tool (formerly the CS 61A seating tool) assigns each student a specific seat for an exam, taking
into account preferences such as left-handed desks or a DSP room. Staff add rooms and students, assign seats,
and email students where they sit. Students sign in to see their seats. Everyone signs in with bCourses.

- [Room Preview]({% link course-software/seamless-learning/seating/room-preview.md %}): the room sheet format, and a tool to see a sheet's seat map and build a new layout.
- [Managing Students]({% link course-software/seamless-learning/seating/managing-students.md %}): import students from a file, export them, and keep them in or out of
  particular rooms.
- [Standard room sheet](https://docs.google.com/spreadsheets/d/16a1uZJl54A5_J2XpyzIBblH7LPlFCKc5Cx86CFTbZTA/edit?usp=sharing):
  the rooms the app knows about (Berkeley sign-in required).
- [GitHub repository](https://github.com/berkeley-cdss/seating), including documentation for developers.

This page walks through setting up one exam from start to finish.

## Contents
{: .no_toc }

- TOC
{:toc}

## Step 1: Sign in

Click **Log in** and sign in with bCourses, which uses your CalNet ID. Your bCourses enrollments
decide which courses you can manage: you are staff in the app for any course where you are a teacher or
TA in bCourses.

![Seating tool welcome page]({{ '/assets/images/seating/staff-welcome.png' | relative_url }})

The app reads your courses when you sign in. If you were just added to a course's bCourses roster, log out
and sign in again to see it.

## Step 2: Set up your course

**Offerings** lists your courses (the app calls them "course offerings") in three groups: courses you
are staff in, courses you are a student in, and other courses that use the app. Each row shows the
course's start month and its name.

![Offerings page showing "Staff Course Offerings", "Student Course Offerings" and "Other Course Offerings"]({{ '/assets/images/seating/staff-offerings-staff.png' | relative_url }})

If your course isn't under **Staff Course Offerings**, it hasn't been set up in the app yet. Click
**Import courses from bCourses**, check the course, and click **Import**. Only courses where you are staff
in bCourses are listed. If one is missing, make sure its bCourses site exists and is active.

!["Add New Course Offerings" page]({{ '/assets/images/seating/staff-offerings-new.png' | relative_url }})

To remove an old course from the list, click its hide icon (the crossed-out eye). Its exams are kept,
and importing it again from bCourses brings it back.

Click a course under **Staff Course Offerings** to manage its exams.

## Step 3: Create an exam

The course's page lists its exams. If other staff have already created some, click one to work on it.

![Exams page with two exams]({{ '/assets/images/seating/staff-exams.png' | relative_url }})

To create one, click **Add exam**, type the name students will see (such as "Midterm 1") in
**Exam Display Name**, and click **Create**. The app makes the exam's address from that name
(`midterm_1`), so a name needs at least one letter or number.

**Set Active?** marks the exam as the course's current one. The active exam is highlighted and listed
first, and students see the same list. Click an exam's star to make it active or not. The pencil
renames an exam, and the **×** deletes it along with its rooms, students and seats.

## Step 4: Add rooms

Click an exam to see its rooms: the actual rooms students sit in for it.

![Rooms page with "No room set up yet."]({{ '/assets/images/seating/staff-rooms-empty.png' | relative_url }})

Click **Add rooms**. There are four ways to add one:

- **Import from the standard room sheet**: pick from the rooms staff have mapped over the years. This is the usual
  way.
- **Import from a custom sheet**: a tab of your own Google Sheet, in the [room sheet format]({% link course-software/seamless-learning/seating/room-preview.md %}#room-sheet-format).
  **Preview** shows the room before you create it. Share the sheet with the address shown on the import
  page, as a Viewer: the sheet can stay private.
- **Import from CSV upload**: the same format, as a file. To check a file first, open it in the
  [Room Preview]({% link course-software/seamless-learning/seating/room-preview.md %}).
- **Manual entry**: a room of movable seats only (desks or chairs with no fixed position), described by
  how many seats of each kind it has.

To import from the standard room sheet, open **Import from the standard room sheet**, check each room you want, and
optionally enter the start time and length of the exam in those rooms. Then click **Import**.

![Import from the standard room sheet with VLSB 2060 and Evans 10 checked and a start time and duration entered]({{ '/assets/images/seating/staff-rooms-import-standard.png' | relative_url }})

The room is now listed for the exam.

![Rooms page listing VLSB 2060 and Evans 10]({{ '/assets/images/seating/staff-rooms-listed.png' | relative_url }})

Use the pencil to change a room's name, time or movable seats, and the **×** to delete it. To use the
same room for more than one session, add it again with a different start time. The **Rooms** menu at
the top of the page links to each room's seat map.

## Step 5: Import students

Click **Students** at the top of the page. A new exam has none yet.

![Students page with no students]({{ '/assets/images/seating/staff-students-empty.png' | relative_url }})

Each exam has its own rooms and students, even within one course. Not every student takes every exam
(after late drops, for example), and different exams usually use different rooms.

Click the **Add/Update Students** icon (the person with a plus). The simplest way to start is
**Import bCourses roster**, at the top of the page, which takes the course's students from bCourses: their names, emails and IDs.
Leave the options as they are for a first import; they matter when you import again and the new data
differs from what the app has (see [Import options]({% link course-software/seamless-learning/seating/managing-students.md %}#import-options)).

A large class can take 10 to 20 seconds. Keep the page open until it returns you to the students list.

![Students page listing the imported students]({{ '/assets/images/seating/staff-students-listed.png' | relative_url }})

If some students can't be imported, for example because bCourses has no email for them, the app lists
them. Check that list, and add anyone who still needs to take the exam.

You can also import students from a file, pasted rows or a Google Sheet, which can carry their
preferences and seats too. See [Importing students from a file or sheet]({% link course-software/seamless-learning/seating/managing-students.md %}#importing-students-from-a-file-or-sheet).

Use the search box to find students by name, email or student ID. Click the pencil on a student's row to
edit them, or the **Delete Students** icon (the trash can) to remove students by email.

## Step 6: Set student preferences

The app assigns each student a seat that has every attribute the student *wants* and none of the
attributes the student *avoids*. Attributes are the columns of the room sheet, such as `lefty`, `aisle`
or `front`, and a room's alternate-seating layouts (such as `AlternateSeating1`) work the same way.

The app's student list is the one record of these preferences: imports and edits all update it. A
student is identified by their bCourses ID, so importing the same student again updates them
rather than adding them twice.

**To edit several students at once**, click the **Edit All Students** icon (the pencil at the top).
Enter their emails, one per line or separated by commas, or check **Edit All**. Then fill in:

- **New Wants** and **New Avoids**: attributes, separated by commas. For a student who should avoid
  right-handed and broken seats, enter `righty,broken` under **New Avoids**.
- **New Room Wants** and **New Room Avoids**: the rooms a student must or must not be seated in, for an
  exam held in more than one room. See [Room preferences]({% link course-software/seamless-learning/seating/managing-students.md %}#room-preferences).

![Update profile for multiple students page]({{ '/assets/images/seating/staff-students-edit-all.png' | relative_url }})

Click **Make edits**. These **replace** the students' preferences rather than adding to them, and a
student whose preferences change loses their seat, so assign seats again afterwards.

**To edit one student**, click the pencil on their row. The page is the same, for that student only, and
also lets you change their email.

![Students page showing each student's wants and avoids]({{ '/assets/images/seating/staff-students-prefs.png' | relative_url }})

To collect preferences from students, a Google Form with checkboxes works well. For a large class, put
the answers in a sheet and [import it]({% link course-software/seamless-learning/seating/managing-students.md %}#importing-students-from-a-file-or-sheet) rather than editing
students one at a time: [export]({% link course-software/seamless-learning/seating/managing-students.md %}#exporting-students) the students, add a column for each attribute, and
import the file again.

{: .important }
> **For alternate seating, every student must want the layout.** Give each student the layout's name as
> a want, spelled as in the room sheet (such as `AlternateSeating1`). A student without it can be seated
> anywhere in the room.

## Step 7: Assign seats

When your rooms and students are ready, click the **Assign** icon (the clipboard) on the students page,
then **Assign students without assignments**. This seats every student who doesn't have a seat yet. **Reassign all assignments**
gives everyone a new seat, and **Delete all assignments** unseats everyone.

If the exam's rooms don't have enough seats for some students' preferences, the app seats no one and
shows a warning ending "Seat with such preference does not exist or runs out". The warning names those
students and the preference it couldn't meet. For example, if a student wants a `lefty` seat and every
seat in the exam's rooms is right-handed, there is nowhere to put them.

To fix it, do one of these, then click **Assign students without assignments** again:

- Add a room that has the seats you need. Open a room's seat map to see which attributes its seats
  have.
- Change the students' preferences, if the preference isn't needed or was entered by mistake.
- Make a separate arrangement for those students, and seat them by hand (below).

To seat one student by hand, click the **Assign** icon on their row. Click a seat in the chart (or type
its ID), and check **Ignore Restrictions?** to seat them somewhere that doesn't match their preferences.
Leave the seat blank to give them any seat that fits.

## Step 8: Email students

Click the **Email** icon (the envelope) on the students page to tell every seated student where they
sit. Students already emailed about their current seat, and students without a seat, are left out; the
page says how many, and lets you include those already emailed.

- **FROM** is the app's own address, which every email is sent from.
- **REPLY-TO** is where replies go, such as your course's email.
- **CC** and **BCC** go on every email: copy an instructor or the course inbox to keep a record of what
  was sent.
- **Subject** and **Message** are plain text. A blank line starts a new paragraph, and links become
  clickable. Variables in double braces, such as {% raw %}`{{ROOM}}`{% endraw %} and {% raw %}`{{SEAT}}`{% endraw %}, are filled in for each
  student; the page lists them all.

Under **Preview and send a test**, pick a student to see the email they would get, and send it to
yourself to check it. A test isn't sent to the student or copied to anyone.

Click **Send to students**. The app sends the emails in batches and shows its progress: keep the page
open until it finishes. Each student is marked as emailed once their email is sent, so if something goes
wrong part way, sending again only emails the students who didn't get one.

To email one student, for example after changing their seat, click the envelope on their row.

## Step 9: Show the seat map

Open a room from the **Rooms** menu to see its seat map. You can project it during the exam.
**Proctor view** shows the room from the front, as proctors see it, and **Student view** from the seats.

![Seat map of Evans 10 with assigned seats]({{ '/assets/images/seating/staff-seat-map.png' | relative_url }})

Each seat also has its own page, which highlights it in the room. This is the link students get in their
email ({% raw %}`{{URL}}`{% endraw %}). The **public seat url** column of the [export]({% link course-software/seamless-learning/seating/managing-students.md %}#exporting-students) has every
student's link.

That's the whole process. For more detail, see [Managing Students]({% link course-software/seamless-learning/seating/managing-students.md %}) and [Room Preview]({% link course-software/seamless-learning/seating/room-preview.md %}).

## What students see

Students click **Log in**, sign in with bCourses, and choose your course under **Student Course Offerings**.
Clicking an exam opens the room's seat map with their seat highlighted. The link in their email opens the
same page.

![Evans 10 seat map with the student's seat highlighted in red]({{ '/assets/images/seating/student-seat.png' | relative_url }})

Instead of a seat, a student may see a message that the exam isn't set up for seating yet, that they
haven't been added as a student in the exam, or that they haven't been assigned a seat yet. If they've just
been added to the bCourses roster, ask them to log out and sign in again, and check that they're on the exam's
**Students** page.
