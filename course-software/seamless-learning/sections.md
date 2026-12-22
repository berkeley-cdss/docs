---
layout: page
title: Sections
parent: Seamless Learning
nav_order: 3
---

# Sections

The sections tool (formerly the CS 61A sections tool) lets course staff manage lab, discussion, and tutoring sections and take attendance. Students join sections and see their attendance history. Everyone signs in with bCourses. It is typically used by CDSS courses with 999 sections, where all students enroll in the same lab/discussion section on CalCentral and then enroll in sections once the semester begins.

- [GitHub repository](https://github.com/berkeley-cdss/sections), including documentation for developers.

One Sections site serves every bCourses course. Beginning in Spring 2027, courses no longer run their own instance under their own domain (such as sections.cs61a.org) or set up authentication.

{: .important }
This guide is mostly for course **admins**: instructors and Lead TAs. Each part says who can do it. If you're a TA who isn't an admin, the parts for you are [taking attendance](#taking-attendance), [enrolling individual students](#enrolling-individual-students) in your sections, [customizing your sections](#customizing-the-sections-you-teach), and [claiming or giving up a section](#claiming-or-giving-up-a-section).

{::options toc_levels="2" /}

## Contents
{: .no_toc }

- TOC
{:toc}

## Setting up Sections for your course

**Who can do this:** any staff member (a TA or instructor on the bCourses roster). It only needs doing once per course.

1. Go to the Sections site, click **Login**, and sign in with bCourses. The first time, bCourses asks you to authorize Sections; click **Authorize**.
2. Click **Import courses from Canvas**. This lists the bCourses courses where you're a TA or instructor that don't have Sections set up yet.
3. Check your course and click **Import**.

Your course then appears under **Staff Course Offerings**. Click it to open the course's Sections pages. Each semester's bCourses course is separate, so a new semester starts with no sections or attendance.

If your course isn't listed, make sure it exists and is active in bCourses, then log out of Sections and log in again.

To take a course off Sections, an admin can click its hide icon (the crossed-out eye) under **Staff Course Offerings**. Its sections and attendance are kept, and come back if you import the course again.

At the start of a semester, the usual order is:

1. [Choose your course settings](#configuring-your-course-settings), leaving student enrollment off for now.
2. [Sync your bCourses students](#syncing-students-with-bcourses).
3. [Import your sections](#creating-sections).
4. Either [import section assignments](#mass-enrolling-students), or turn on the settings that let students enroll themselves.

## Permissions

Each person's role in a course comes from their bCourses enrollment:

- **Admins** are instructors and Lead TAs. They can change everything in the course.
- **Staff** are instructors and all TAs. They can view every section in the course, but can only make changes to the sections they teach.
- **Students** can join sections, if your settings let them, and see their attendance.
- Anyone else, including observers, can't open the course in Sections.

Roles are read from bCourses when someone logs in. Someone who is added to the bCourses roster, or given a new role, while logged in needs to log out of Sections and log in again.

### Who can make changes to a section

Only a section's staff member and the course's admins can make changes to its roster and attendance. Other staff can open the section and see both, but don't see the buttons to change them.

To let another TA take attendance for a section, for example when they're covering it, an admin can [change the section's staff member](#changing-a-sections-staff-member) and change it back afterwards. An admin can also take attendance for them.

## Configuring your course settings

**Who can do this:** admins.

These are on the **Admin** page, linked in the navbar.

In the **General** tab:

- **Welcome message**: shown to students on your course's Sections home page. It can use Markdown, and there's a preview below it.
- **Staff page URL**: adds a "Staff" link to the navbar, for your course website's staff page. Leave it blank for no link.
- **Hours students removed by staff wait to join again**: see [the wait after being removed](#making-removed-students-wait) below.

The **Lab**, **Discussion**, and **Tutoring** tabs have the same settings for each type of section:

- Whether your course has this type of section. Turning it off removes it from the navbar, and turns off the settings that let students and tutors join, leave or change those sections. Turning it on again doesn't turn those back on.
- Whether students can enroll in sections themselves, and whether they can leave their section and join a new one.
- Whether tutors (staff) can leave their section or claim an unassigned one, and whether they can remove other tutors from sections.
- Whether students removed by staff have to wait before joining again.

{: .important }
The settings that let students and tutors join, leave and change sections are all **on** for a new course. We recommend turning them off until staff have finished setting up sections.

### Making removed students wait

If you turn this on for a type of section, a student whom staff remove from one can't join another of that type themselves until the wait set in the **General** tab is over (48 hours, unless you change it). Staff can still add them to a section, which ends the wait. Changing the number of hours only affects students removed afterwards. To let students who are waiting join right away, turn the setting off for that type.

## Syncing students with bCourses

**Who can do this:** admins.

1. Open your course in Sections and click on the **Admin** page in the navbar.
2. In the **Roster Management** tab, click **Sync bCourses Students**.
3. Sections checks your bCourses roster, which may take a minute, then lists the changes it will make. Click **Sync** to make them.

The sync makes your course's students in Sections match its bCourses roster:

- Students on the bCourses roster are added.
- Students no longer on the roster are removed from the course and from its sections. Their attendance records are kept, and are still in [**Export Full Attendances**](#exporting-rosters-and-attendance).
- Students whose bCourses email has changed get their new email.
- Staff aren't changed. Their roles come from bCourses when they log in.

Sections also lists anything it can't do:

- **Students without an email**: bCourses didn't share their email, usually because they haven't accepted their bCourses invitation yet. Sync again once they have.
- **Students not added**: their email already belongs to someone in Sections with a different bCourses account. Contact the Sections maintainers about these.
- **Emails not updated**: a student's new email already belongs to someone else in Sections. The message for each student tells you which of these to do:
  - [Merge the two](#merging-a-student-who-is-in-sections-twice), then sync again. This is when no one has logged in with the new email, so both are the same student.
  - Contact the Sections maintainers. This is when the new email belongs to a different bCourses account.
  - Nothing. This is when the new email is only in another course. It's updated the next time the student logs in to Sections.

It's safe to sync as often as you like, for example to drop students who have dropped your course from their sections. Students who are added to the bCourses roster later are added to Sections the next time anyone syncs, or when they log in to Sections themselves.

### Merging a student who is in Sections twice

**Who can do this:** admins.

A student whose email changed can end up in Sections twice: once under an email that no one has logged in with (from a spreadsheet, or added by staff), and once under the email they logged in with. In the **Roster Management** tab, click **Merge Students** and enter both emails. This moves the first email's sections and attendance in your course to the second.

## Creating sections

**Who can do this:** admins.

1. Make a Google Sheet with a tab named **Sections**, in the format of the [sample spreadsheet](https://docs.google.com/spreadsheets/d/1gn4kZtjyctjJDQxQUzE4uPZ0InMA88AgbXhD-Dmyt7U/edit?usp=sharing). Each row is a section.
    - Keep the sample's column names: Email, Name, Capacity, Tags, Can Self Enroll, Location, Day, Start, End and Type. Email and Name are the section's staff member.
    - Days are M, T, W, Th or F. Times need am or pm, such as 8:30 AM or 08:30a.
    - **Can Self Enroll** must be TRUE for students to join or switch into the section *at any point*, in addition to the settings on the Admin page. It's typically FALSE only for Scholars sections, or others where staff tightly control enrollment.
2. Open your course in Sections and click on the **Admin** page in the navbar.
3. In the **Roster Management** tab, click **Import Sections**. Share your sheet as a Viewer with the address it shows, paste the sheet's link, and click **Import**.
4. A message says how many sections were added. They appear on their page in the navbar, such as **Lab**.
5. If you turned off enrollment settings when [configuring your course settings](#configuring-your-course-settings), turn on the ones you want when you're ready for students to join.

### Reimporting sections

You can edit the Google Sheet and import it again at any time, for example to change capacities or add a new section. Reimporting doesn't create duplicate sections:

- A row whose Type, Day, Start, End and Location match an existing section updates that section's staff member, capacity, tags and "Can Self Enroll" setting. Students already in the section stay enrolled.
- If more than one section (or row) has the same Type, Day, Start, End and Location, such as several "Online" sections at the same time, the row's Email must also match the section's staff member.
- A row that doesn't match an existing section creates a new section.
- Sections that aren't in the sheet are left alone. To remove one, see [Deleting a section](#deleting-a-section).

{: .note }
Changing a section's Type, Day, Start, End or Location in the sheet means the row no longer matches that section, so reimporting creates a new section and leaves the old one in place. Change the day, time or location in the section's [Settings tab](#updating-a-sections-settings) instead.

If something in a row can't be imported, such as a capacity below the number of students already enrolled or a time without am or pm, nothing is imported. The error message gives the sheet's row number.

## Directly enrolling students into sections

Students can enroll themselves, if your settings let them. Staff can also put students in sections, with either method below. Both ignore a section's capacity, and take the student out of any other section of the same type.

This [example program](https://drive.google.com/file/d/1KcqD3jhjexkPvocGY-O4XPIhJh5C31T2/view?usp=sharing) shows one way of deciding which students go in which sections. Your course may already maintain its own.

### Mass-enrolling students

**Who can do this:** admins.

Your sections have to exist already, since this doesn't create them.

1. [Sync with bCourses](#syncing-students-with-bcourses) first.
2. Make a Google Sheet with a tab named **Enrollment**, in the format of the [sample spreadsheet](https://docs.google.com/spreadsheets/d/1rDdoRYD-7Cha2FNeZiMgrWlz8LfvZrBX7xyk_1lARdY/edit?usp=sharing). Each row puts one student in the section with that Staff Email, Type, Day, Start and Location. Leave Staff Email blank for a section with no TA.
3. In the **Roster Management** tab of the **Admin** page, click **Import Section Assignments**.
4. Share your sheet as a Viewer with the address it shows, paste the sheet's link, and click **Import**.

{: .warning }
This sheet has student records. Share it only with the people who need it and the address Sections shows, and don't make it visible to anyone with the link.

{: .note }
An email in the sheet that isn't one of your course's students in Sections, such as a typo, a student who has dropped, or a different email than the one in bCourses, is added to the course as a new student. The next bCourses sync removes them again, along with their section assignment.

#### Editing your current assignments

1. Click [**Export Section Assignments**](#exporting-rosters-and-attendance).
2. Import the file into a Google Sheet, in a tab named **Enrollment**. Turn off "Convert text to numbers, dates, and formulas", or Google Sheets may change locations such as 3-5.
3. To move a student, change the Staff Email, Type, Day, Start and Location on their row to the new section's. The Section ID is only used to tell apart sections where all of those are the same.
4. Import the sheet with **Import Section Assignments**, as above.

### Enrolling individual students

**Who can do this:** any staff member for the sections they teach, and admins for any section.

1. Open your course in Sections, and go to the **Lab**, **Discussion**, or **Tutoring** page using the navbar.
2. Open the section: click **View Details** on your own section, or the title of any section in the list.
3. Click on the **Roster** tab.
4. Click **Add Students** and enter the students' emails, separated by commas.

The **Roster** tab also has a **Remove** button for each student, and **Copy Roster**, which copies all of the section's student emails.

### Removing students from several sections

**Who can do this:** admins.

In the **Roster Management** tab, click **Remove Students from Tutoring** or **Remove Students from All Sections** and enter students' emails. **Copy Students To Drop (Tutoring)** copies the emails of students with at least one unexcused absence or three excused absences in their tutoring sections, for courses that have such a policy.

## Taking attendance

**Who can do this:** any staff member for the sections they teach, and admins for any section.

1. Open your section with **View Details**. It opens on the attendance tab.
2. Click **Start Session** on the session's card.
3. Click **Present**, **Excused** or **Absent** for each student.

If a session's card isn't there because you didn't start it at the time, click **Add Missing Session** and pick its date. If someone from another section attended, click **Add Students** on the session to mark them present without moving them to your section. **Delete** on a session also deletes its attendance, and can't be undone.

Click a student's name to see all of their attendance in your course. Students see their own on the **History** page.

## Finding a student

**Who can do this:** admins.

To see which sections a student is in, go to the **Roster Management** tab of the **Admin** page and search for part of their name or email under **Find a student by name or email**. Each result lists the student's sections in your course, or "Floating" for a lab or discussion they aren't in. Click a section to open it, or the student's name to see their attendance.

## Exporting rosters and attendance

**Who can do this:** admins.

The export buttons are on the **Roster Management** tab of the **Admin** page:

- **Export Section Assignments** (CSV) has one row per student per section, in the format **Import Section Assignments** reads, so you can [edit it and import it back](#editing-your-current-assignments). Students in no section aren't in it.
- **Export Full Attendances** (JSON) has every attendance record, by section type and student. It includes students who have since been removed from a section or from the course.
- **Export Students** (CSV) has one row per student in the course, with their section of each type, or "Floating" if they have no lab or discussion section. [Sync with bCourses](#syncing-students-with-bcourses) first so it includes students who've just joined and leaves out those who've dropped.

{: .note }
A spreadsheet cell that starts with `=`, `+`, `-` or `@` could run as a formula when you open the file, so Sections puts an apostrophe (`'`) in front of any exported value that starts with one of them. Some spreadsheet programs show the apostrophe.

## Updating existing sections

### Updating a section's settings

**Who can do this:** admins. Other staff don't see a section's **Settings** tab.

1. Go to the **Lab**, **Discussion**, or **Tutoring** page using the navbar, and click on the section's title.
2. Click on the **Settings** tab.
3. Edit any of these fields, then click **Submit Changes**:
    - **Staff Member**: see [Changing a section's staff member](#changing-a-sections-staff-member).
    - **Capacity**: at least the number of students already enrolled. To lower it further, move students out of the section first.
    - **Location**
    - **Day**: one of M, T, W, Th or F.
    - **Start Time** and **End Time**: with am or pm, such as 8:30 AM, 2:15pm or 08:30a.
    - **Tags**: separated by commas.

A message below the button says whether your changes were saved. If any change is rejected, its error appears at the top of the page, and the fields go back to the section's saved values.

You can also change many sections' capacities, tags or staff at once by [reimporting your sheet](#reimporting-sections).

### Changing a section's staff member

**Who can do this:** admins.

To reassign a section, for example to swap two TAs, pick the new staff member from the **Staff Member** dropdown in the section's [Settings tab](#updating-a-sections-settings), or pick **Unassigned**. The section's students stay enrolled.

The dropdown lists the TAs and instructors on your bCourses roster who have logged in to Sections, and anyone listed as a section's staff member in an imported sheet who hasn't logged in yet. If someone is missing, ask them to log in to Sections, or log out and in again yourself.

### Claiming or giving up a section

**Who can do this:** any staff member, unless an admin has [turned it off](#configuring-your-course-settings) for that type of section.

On the **Lab**, **Discussion**, or **Tutoring** page, click **Claim** on a section with no staff member to make it yours, or **Unassign** on your own to give it up. If your course allows it, you can also click **Unassign** on another staff member's section.

### Deleting a section

**Who can do this:** admins.

You can delete a section once no students are enrolled in it: open the section, go to the **Roster** tab, and click **Delete Section**.

### Starting over

**Who can do this:** admins.

**Reset Sections Tool**, in the **Roster Management** tab, deletes all of your course's sections, with their sessions and attendance.

{: .warning }
This can't be undone. You don't need to do it at the end of a semester, since the next semester's bCourses course starts empty.

## Customizing the sections you teach

**Who can do this:** any staff member, for the sections they teach.

The sections you teach are at the top of the **Lab**, **Discussion**, or **Tutoring** page. There you can set:

- A short introduction shown to students (at most 255 characters).
- A video call link, if the section meets online.
- An enrollment code, for sections students can join themselves. Students then need the code to join.

## API access

**Who can do this:** admins.

Scripts can read and change your course's sections, for example to export attendance every week, with an API key.

### Creating an API key

1. Open your course in Sections and click on the **Admin** page in the navbar.
2. Click on the **API Keys** tab.
3. Enter a name that says what the key is for, such as "Gradescope attendance sync", and click **Create key**.
4. Copy the key and store it somewhere safe, such as a password manager. **It's only shown once.** If you lose it, create a new key and revoke the old one.

A key works only in the course it was created in, and only while you're an admin there. It stops working if you haven't logged in to Sections in the last 7 days; log in again to start it working. It can act as you, or as anyone else in the course.

### Revoking and rotating keys

On the **API Keys** tab:

- **Revoke** stops a key working immediately. Any admin can revoke any key in the course, for example one belonging to someone who has left the course staff.
- **Rotate** replaces one of your own keys with a new one, and revokes the old one. Update your script with the new key.

If a key may have leaked, revoke or rotate it right away.

### Making requests

Send the key in an `Authorization` header. `<sections site>` is the address you use for Sections, and `<canvas course id>` is the number in your course's bCourses URL:

```bash
curl -X POST \
  -H "Authorization: Bearer $SECTIONS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"args": {"email": "<student>@berkeley.edu"}}' \
  "https://<sections site>/offerings/<canvas course id>/api/sudo/get_student_discussion_attendance"
```

`args` are the function's arguments. A successful response looks like `{"success": true, "data": ...}`. Otherwise it's `{"success": false, "message": ...}`, where the message says what went wrong.

The [API reference](https://github.com/berkeley-cdss/sections/blob/main/docs/api.md) lists every function a key can call, with its arguments and who can use it.
