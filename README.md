# Cohort OS

**A startup cohort and programme operations management prototype.**

Cohort OS is a browser-based prototype that demonstrates how startup programmes, accelerators and incubators can run their operations from a single workspace.

It brings together programmes and cohorts, application evaluation, venture tracking, mentor matching, events, tasks and documentation in one interface, with separate views for the people who take part in a programme.

**Live Demo:** https://cohortos.netlify.app

## Overview

Running a startup programme means coordinating applicants, jurors, ventures, mentors and programme staff across many activities and deadlines. Cohort OS explores how these workflows could be organised in one place, so a programme team can see applications, evaluations and cohort progress at a glance.

The project uses fictional data throughout to demonstrate the workflows.

## Features

### Programme team workspace

- **Programmes and cohorts:** Manage several programmes, each with its own cohorts, dates and capacity. A programme filter narrows the whole workspace to one programme, and each programme shows a timeline from applications to cohort completion.
- **Application management:** Track applications through screening, evaluation rounds, selection and rejection. Group applications into tracks and filter by stage, sector or track.
- **Evaluation and scoring:** Create evaluation rounds with your own criteria and point values, or upload criteria from a `.txt` or `.csv` file. Jurors submit independent scorecards with written feedback.
- **Jury assignments:** Assign evaluators to specific applications and revoke assignments. Jurors only see applications assigned to them and declare any conflict of interest before scoring.
- **Venture portfolio:** Selected applications become ventures. Each venture has a profile with its stage, milestones, mentor, sessions, events, tasks and a dated activity history.
- **Mentor matching:** A transparent score based on sector, needs, stage and available capacity suggests mentors. Programme staff make the final assignment.
- **Events and attendance:** Plan events, record speakers and outcomes, take attendance and create follow-up tasks.
- **Tasks:** Track owners, due dates and statuses, with views for upcoming, overdue and completed work.
- **Document register:** Keep a shared list of programme documents and links.
- **Overview and reports:** The dashboard shows applications received, ventures in the cohort, pending evaluations and open actions, along with a "needs attention" list. Reports can be saved as PDF through the browser's print dialog.

### Role portals

Five simulated experiences let visitors see the programme from each side:

| Portal | What it shows |
| --- | --- |
| Programme team | The full operations workspace |
| Applicant | Explore programmes, submit an application, follow its status |
| Jury | Assigned applications, scorecards and submitted evaluations |
| Participant | Venture profile, milestones, schedule, event registration, mentors and action items |
| Mentor | Assigned ventures and mentoring sessions with notes and follow-ups |

A demo identity selector lets visitors switch between fictional people within each portal. These portals are simulated and are not protected by real login.

### Other details

- Light and dark mode.
- In-app notifications.
- Responsive layout for desktop and mobile.

## Demo and Data

The application opens with preloaded fictional demo data so visitors can explore the workflows straight away.

Visitors can:

- Explore the sample workspace.
- Use **Reset workspace** to clear every record and start from an empty workspace.
- Add and manage their own records.
- Use **Restore demo** to bring back the original fictional data at any time.

Reset workspace and Restore demo are separate actions, and each asks for confirmation first. Data is stored locally in the visitor's browser using `localStorage`, and clearing the workspace persists after a refresh.

## Technology

- HTML
- CSS
- JavaScript (no framework or build step)
- Browser `localStorage`

The whole app is a single HTML file. No backend server or external database is connected.

## Project Scope and Limitations

Cohort OS is a functional front-end prototype built for demonstration and portfolio purposes.

It does not currently include:

- Real user authentication or individual accounts. The role portals and demo identities are simulated.
- Shared cloud-based data storage.
- Multi-user collaboration.
- Cross-device data synchronisation.
- External service integrations.

Each visitor's workspace is stored independently in their own browser. Clearing browser data removes it.

## Getting Started

To explore the application:

1. Visit the [live demo](https://cohortos.netlify.app/).
2. Choose a role on the first screen. **Programme team** is the best place to start.
3. Explore the preloaded sample workspace.
4. Select **Reset workspace** in the sidebar to start with an empty workspace, then choose **Create your first programme**.
5. Select **Restore demo** whenever you want the sample data back.

To run it locally, download `index.html` from this repository and open it in a web browser.

## Purpose

This project explores the operational workflows involved in running startup cohorts and entrepreneurship programmes, translating programme management processes into a practical digital workspace.

---

**Project:** Cohort OS
**Status:** Functional front-end prototype
**Data:** Fictional demonstration data
