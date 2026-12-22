---
layout: page
title: Office Hours Queue
parent: Seamless Learning
nav_order: 4
---

# Office Hours Queue

The office hours queue (formerly the CS 61A OH queue) is where students ask for help during office hours, in person or online. Students say which assignment and question they need help with and where they are, and staff help them in order. Everyone signs in with bCourses.

- [GitHub repository](https://github.com/berkeley-cdss/oh-queue), including documentation for developers.

One site serves every bCourses course, so courses don't need to run their own queue or set up authentication.

## Contents
{: .no_toc }

- TOC
{:toc}

## Setting up a queue for your course

A TA or instructor on the bCourses roster sets the queue up once per course:

1. Go to the queue's site, click **Login**, and sign in with bCourses. The first time, bCourses asks you to authorize the app; click **Authorize**.
2. Click **Import courses from Canvas**. This lists the bCourses courses where you're a TA or instructor that don't have a queue yet.
3. Check your course and click **Import**. It then appears under **Staff Course Offerings**.
4. Click your course, then click **Admin** in the navbar.
5. In the **Assignments** tab, add each assignment students can ask about.
6. In the **Locations** tab, add each place you hold office hours, then switch its Visibility to **Visible**. New locations start out hidden, so you can finish setting them up first. See [Online office hours](#online-office-hours) for online ones.

Students need at least one visible assignment and one visible location to ask for help. To retire an assignment or location, switch it to **Hidden**.

If your course isn't listed, make sure it exists and is active in bCourses, then log out of the queue and log in again.

To take a course off the queue, an instructor or Lead TA can click its hide icon (the crossed-out eye) under **Staff Course Offerings**. Its tickets and settings are kept, and come back if you import the course again.

## Permissions

Each person's role in a course comes from their bCourses enrollment:

- **Staff** are instructors and all TAs. They can help students and change every setting on the **Admin** page, except API keys.
- **Admins** are instructors and Lead TAs. They can also create [API keys](#api-access) and take the course off the queue.
- **Students** can ask for help and see their own tickets.

Roles are read from bCourses when someone logs in. Someone who is added to the bCourses roster, or given a new role, while logged in needs to log out of the queue and log in again.

## Opening and closing the queue

In the **General** tab of the **Admin** page, set **Should the queue be open to new tickets?** to Open or Closed. When the queue is closed, staff also see an **Open queue** button on it.

Closing the queue stops new tickets. Tickets already on it stay there, so staff can finish helping those students.

{: .note }
A new course's queue starts out open.

## Helping students

The queue has three tabs: **Waiting**, **On Hold** (students other staff have put on hold) and **Assigned**. Staff can filter them by assignment, question and location.

1. Click a ticket in **Waiting**, then click **Help**. The student's name is shown on the ticket once you do.
2. Help the student. The ticket has their description, a chat, and, for online office hours, buttons to join the call and open the shared document.
3. When you're done, click one of:
    - **Resolve**
    - **Resolve and Next**, which also takes you to the next ticket.
    - **Resolve and Next in Room**, which takes you to the next ticket waiting in the same location.

"Next" takes you to students who have asked for your help again before anyone new. It opens the ticket, and you still click **Help** to take it.

If you're not done:

- **Requeue** puts the ticket back in **Waiting** for anyone to help.
- **Come Back Later** puts the student on hold while they try something, so you can help others. After a delay (5 minutes, unless your course changes it), they can click **Re-request help**. Their ticket stays in your **Waiting** tab, and **Continue helping** picks it up again.
- **Release hold**, on a ticket on hold, lets any staff member pick it up. Do this for students you've put on hold before you leave office hours.

If another staff member is helping a ticket or has it on hold, **Reassign** or **Take over** moves it to you.

The buttons above each list act on every ticket shown in it, such as **Resolve all** and **Requeue all** in **Assigned**, or **Delete all** in **Waiting**. If you've filtered the list, they only act on the tickets that match.

{: .warning }
**Delete all**, **Resolve all** and **Requeue all** affect every student in the list, including those other staff are helping.

A resolved or deleted ticket can be put back on the queue: open it, for example from the **Activity Log**, and click **Revive**.

## Online office hours

To add an online location, add it in the **Locations** tab of the **Admin** page, then choose where the video call happens:

| Calls happen in | Set up the location with |
| --- | --- |
| One staff call for everyone, such as a Zoom meeting with breakout rooms | Its link in **Zoom Link**, which also marks it Online. Students can say which breakout room they're in. |
| Each student's own call | **Online** on, no Zoom link, and **Who Sets the Call Link** set to Students. Students give a link when they ask for help. |
| Each staff member's own call | **Online** on, no Zoom link, and **Who Sets the Call Link** set to TAs. Each staff member adds their link in **Online Setup**. |

When a staff member clicks **Help**, both they and the student get a **Join Call** button.

**Online Setup**, in the navbar, is where you save your own video call link and shared document link. They're used in every course you're on staff in.

The **General** tab of the **Admin** page sets whether students or TAs give the shared document link at online locations.

## Other settings

These are on the **Admin** page.

**General** tab:

- **Wait time and online staff**: whether the queue shows the estimated wait and which staff are online.
- **Notifications**: whether staff get a browser notification when a ticket is added. Each staff member also has to allow notifications from the site in their browser.
- **Delay before students can request to be taken off hold**, in minutes.
- **Welcome Message**: shown at the top of the queue. It can use Markdown.
- **Ticket Prompt**: a note shown at the bottom of every ticket, such as a link to your debugging guide.

**Tickets** tab:

- **Description required**: whether students have to describe their problem to ask for help.
- **Description Template**: text that starts out in the description box, for students to fill in, such as "Points of confusion:" and "Things I've tried:".
- **Shuffle**: whether staff can put the waiting tickets in a random order, for example when many students join as office hours start. **Unshuffle** puts them back in the order they were created.
- **Magic word**: a word students need in order to ask for help, so that only students who are at office hours can join the queue. With **Text**, you choose the word. With **Time-based Numeric**, it's a 4-digit number that changes every minute, which staff see on the queue's page and can show in the room.

## Group office hours (party mode)

In party mode, students working on the same problem form groups, and a group asks for help with one ticket. In the **Party** tab of the **Admin** page, you can turn it on, change what it's called, and choose whether students can still ask for help on their own.

When it's on, students see the open groups when they open your course, and can join one or create their own. Each group has a page with its members and a chat. Anyone in the group can click **Ask for Help (as a group)**, which puts the group on the queue for staff to help like any other ticket.

Staff can delete a group with the trash can on its card. A group also closes by itself after about an hour if none of its members have the queue open.

## Seeing past tickets

You only see tickets from the course you have open. A person's tickets in other courses, including past semesters of the same course, aren't shown.

- **Activity Log**, in the navbar, lists everyone who has used this course's queue. Search for a student or staff member, and click their name to see their tickets in this course.
- **Ticket History**, in the navbar, shows your own tickets in this course.

## API access

Scripts can get your course's tickets, locations and assignments, for example to chart how many tickets come in each day.

1. As an instructor or Lead TA, open the **API Keys** tab of the **Admin** page.
2. Enter a name that says what the key is for, and click **Create key**.
3. Copy the key and store it somewhere safe, such as a password manager. **It's only shown once.**

A key works only in the course it was created in, and only while you're an admin there. It stops working if you haven't logged in to the queue in the last 7 days; log in again to start it working. If a key may have leaked, click **Revoke**, or **Rotate** to replace it with a new one.

This gets the tickets created between two times, given in Unix seconds and at most 31 days apart. `<queue site>` is the address you use for the queue, and `<bCourses course id>` is the number in your course's bCourses URL:

```bash
curl -X POST \
  -H "Authorization: Bearer $OH_QUEUE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"args": {"start_time": 1788220800, "end_time": 1788825600}}' \
  "https://<queue site>/offerings/<bCourses course id>/api/sudo/get_tickets"
```

The [API reference](https://github.com/berkeley-cdss/oh-queue/blob/main/docs/api.md) covers the other functions, what they return, and an example in Python.
