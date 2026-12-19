<div align="center">

# SarGamCS Academy

### Learn Today. Build Tomorrow.

**A responsive EdTech platform for school-aligned Mathematics, Computer Science, Artificial Intelligence and Machine Learning.**

![Version](https://img.shields.io/badge/version-1.0-C69C6D?style=for-the-badge)
![Frontend](https://img.shields.io/badge/frontend-HTML%20%7C%20CSS%20%7C%20JS-BB7950?style=for-the-badge)
![Backend](https://img.shields.io/badge/backend-Google%20Apps%20Script-4285F4?style=for-the-badge)
![Database](https://img.shields.io/badge/database-Google%20Sheets-34A853?style=for-the-badge)
![Hosting](https://img.shields.io/badge/deployment-Netlify-00AD9F?style=for-the-badge)

**Version 1.0 — Enhanced Attendance Edition**

[Overview](#overview) · [Features](#features) · [Architecture](#system-architecture) · [Installation](#installation-and-configuration) · [Roadmap](#development-roadmap)

</div>

---

## Overview

**SarGamCS Academy** is an educational web application designed for students in Classes VI–XII. It brings school-aligned learning, live online classes, academic schedules, student administration and attendance tracking into a single academy portal.

The frontend uses a responsive dark-brown, cream and gold glassmorphism design. A lightweight Google Apps Script backend connects the website to Google Sheets, allowing the academy to manage student records without maintaining a conventional database server.

The source for Version 1.0 is implemented. A live deployment must be configured and verified with the academy's own Google account and Netlify site.

## Features

### Public website

- Responsive layout for mobile phones, tablets and desktop computers.
- Course information, monthly fee comparison and subject-wise curricula.
- Weekly timetable with session times in Indian Standard Time (IST).
- Academy introduction, teacher details and contact information.
- WhatsApp-based enrolment enquiries and frequently asked questions.

### Student portal

- Sign in using an academy-issued UID and password.
- View the assigned course, syllabus, fee and upcoming classes.
- Track the live countdown for a scheduled session.
- Open Google Meet through an authenticated Join Now button.
- Read relevant class announcements and schedule changes.
- Review individual attendance history and monthly attendance statistics.
- Access tutor and academy support information.

### Tutor portal

- View enrolled students and course-wise enrolment statistics.
- Search and filter students by course and account status.
- Create additional sessions, reschedule classes and publish announcements.
- Start, end or cancel classes; configure session-specific Meet links.
- Review initial join requests and record attendance after a class ends.
- Mark Present, Late, Absent or Excused, with optional remarks.
- View monthly reports and export attendance records to CSV.

### Backend capabilities

- UID/password authentication, password verification hashes and expiring sessions.
- Server-side student/tutor role checks and course-specific access rules.
- Weekly recurring schedule generation and manually saved class overrides.
- Google Meet links returned through authenticated class-joining requests.
- Duplicate join-request handling, attendance roster snapshots and report filtering.
- Login activity records and database setup utilities.

## Courses

| Course | Subjects | Regular days | Time (IST) | Monthly fee |
|---|---|---|---|---:|
| C1 — Complete Learning | Basic Mathematics + Computer Science + AI/ML | Tuesday, Thursday, Sunday | 9:00–10:00 PM | ₹499 |
| C2 — Technology Learning | Computer Science + AI/ML | Thursday, Sunday | 8:00–9:00 PM | ₹450 |
| C3 — CS Foundation | Computer Science | Sunday | 8:00–9:00 PM | ₹350 |

Course information is loaded from Google Sheets when the backend is available. Reference course information is available on the public landing page if the API is unavailable. The tutor can reschedule individual sessions.

## Technology stack

| Layer | Technology |
|---|---|
| User interface | HTML5, CSS3, vanilla JavaScript |
| Backend | Google Apps Script (JavaScript) |
| Data storage | Google Sheets |
| Live sessions | Google Meet |
| Recommended frontend hosting | Netlify |
| Development tools | VS Code, Git and GitHub |
| Time zone | Asia/Kolkata (IST) |

No frontend framework or package installation is required to open the standalone HTML file.

## System architecture

```mermaid
flowchart TD
    A[Student or Tutor] --> B[Responsive Web Interface]
    B --> C[Google Apps Script API]
    C --> D[Authentication and Role Checks]
    D --> E[Google Sheets Database]
    E --> F[Users and Courses]
    E --> G[Schedules and Announcements]
    E --> H[Attendance and Login Logs]
    C --> I[Authorized Join Request]
    I --> J[Google Meet]
    C --> B
```

The frontend can be hosted independently of the Apps Script web application. Google Sheets acts as the administrative data store; the browser communicates with the backend rather than accessing the private spreadsheet directly.

## Project structure

Recommended GitHub repository layout:

```text
SarGamCS-Academy/
├── index.html                 # Public website and both dashboards
├── backend/
│   └── Code.gs                # Google Apps Script web API
└── README.md                 # Project documentation
```

The backend source is copied into Google Apps Script. It does not execute on Netlify.

## Installation and configuration

### Prerequisites

- A Google account with access to the academy spreadsheet.
- Access to Google Apps Script and web app deployment.
- The academy HTML and Apps Script source files.
- A browser and text editor.
- A Netlify account if public frontend hosting is required.

### 1. Configure the Google Sheets backend

1. Create or open the academy Google Sheet. Back it up before upgrading an existing database.
2. Open **Extensions → Apps Script**.
3. Replace the script contents with `backend/Code.gs` and save.
4. Reload the spreadsheet to display the **SarGamCS Academy** menu.
5. Select **Setup / Upgrade Database** and grant the required permissions.
6. Populate student names, grades, roles, course IDs and account statuses in the Users sheet.
7. Use **Set / Reset Password** from the academy menu to assign unique passwords. Do not enter plaintext passwords in a worksheet.
8. Add the correct Google Meet URLs to the `meet` column in the Courses sheet.

The setup routine preserves existing compatible sheets and records. If headers differ from the expected schema, resolve the mismatch before continuing. Do not publish student data or the spreadsheet itself.

### 2. Deploy the Apps Script web application

1. In Apps Script, select **Deploy → New deployment**.
2. Choose the **Web app** deployment type.
3. Configure it to execute as the authorized academy administrator.
4. Select an access setting that permits the academy frontend to reach the API (the **Anyone** option, if available and appropriate for the account).
5. Complete authorization and copy the deployed URL ending in `/exec`.

When upgrading an existing web app, update its deployment to a new script version instead of creating a different URL unnecessarily.

### 3. Connect the frontend

Find the `CONFIG` object in `index.html` and replace the placeholder with the deployment URL.

```javascript
const CONFIG = {
  API_URL: 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec',
  SYNC_INTERVAL: 30000,
  ATTENDANCE_WARNING: 75
};
```

The deployment URL is an API endpoint, not a password. Every restricted operation must still be authenticated on the backend.

Open the HTML file in a modern browser to preview the landing page. Test login and private features only after configuring the API. If necessary, serve the file using a local HTTP development server.

### 4. Deploy the frontend with Netlify

Publish a folder containing only the frontend assets (for this version, `index.html`). For example, a `public/` folder may hold the deployment copy of the HTML file.

- Use a static-site deployment.
- No frontend build command is required for the standalone HTML file.
- Select the folder containing `index.html` as the publish directory.
- Keep private database exports, actual student information, credentials and server configuration out of the published folder and public source repository.
- Check the deployed website on a mobile device and desktop browser.

## Google Sheets database

The Apps Script setup creates or validates the following tables:

| Sheet | Data |
|---|---|
| `Users` | UID, name, grade, role, course, status, salt, password verification hash |
| `Courses` | Course ID, title, regular days, timing, fee, Google Meet URL |
| `Settings` | Academy branding, tutor information and contact details |
| `Login_Logs` | Login time, UID, role and outcome |
| `Class_Schedule` | Session ID, course, date, start/end times, status, meeting override, announcement |
| `Attendance` | Attendance ID, class, student, first join request, status, remarks and finalization |

Use course identifiers `C1`, `C2` and `C3` for student enrolments. Tutor accounts use the `tutor` role, and enrolled student accounts use `student`. Keep the header names created by the setup function unchanged.

## API reference

The Google Apps Script endpoint accepts JSON request bodies using HTTP POST (the frontend sends `text/plain;charset=UTF-8`). Restricted actions require a valid session token.

| Action | Access | Purpose |
|---|---|---|
| `publicData` | Public | Course information and academy settings |
| `login` | Public | Authenticate UID and password |
| `logout` | Signed-in user | Invalidate session |
| `dashboard` | Signed-in user | Retrieve role-specific dashboard data |
| `createClass`, `updateClass` | Tutor | Create or reschedule a class |
| `startClass`, `endClass`, `cancelClass` | Tutor | Manage session status |
| `joinClass` | Student / tutor | Validate access and return Meet URL |
| `attendanceRoster` | Tutor | Load roster for an ended session |
| `saveAttendance` | Tutor | Finalize attendance |
| `attendanceReport` | Student / tutor | Retrieve permitted monthly records |

Example public request (replace the deployment placeholder):

```bash
curl -L 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec' \
  -H 'Content-Type: text/plain;charset=UTF-8' \
  --data-raw '{"action":"publicData"}'
```

Response format:

```json
{
  "success": true,
  "data": {}
}
```

Unsuccessful requests return `success: false` with a user-facing message. The public GET endpoint provides an API health response without exposing student data.

## Attendance workflow

1. A student signs into their portal.
2. The countdown indicates when the class will begin; the default joining window opens five minutes before the planned start.
3. The student selects Join Now. The backend validates the course and session, records the first join request, and returns the Google Meet URL.
4. After the session ends, the tutor verifies attendance and finalizes the roster.
5. Students see only their own attendance records; the tutor can view course-wide reports.

**Attendance calculation:** Present and Late records count towards attendance. Absent records count in the denominator; Pending, Excused and Cancelled records are excluded.

> A join request is not proof that a student attended the Google Meet meeting. Attendance must be verified by the tutor. Historical automatic sessions use the roster available when attendance is first initiated, so enrolment changes may require administrative review.

## Privacy, reliability and testing

- Keep Google Sheets private and restrict spreadsheet editing to authorized staff.
- Keep student records, passwords, hashes, session tokens, API credentials and real meeting URLs out of public repositories.
- Treat default UID values as placeholders and use unique passwords.
- The current lightweight Apps Script authentication is suitable for an initial pilot, not a substitute for a reviewed managed identity platform at larger scale.
- Verify both student and tutor sessions, course isolation, countdown behavior, Meet redirection, class edits, cancellations, roster marking and report exports.
- Local syntax and simulated-data checks were performed during development. Live Google Sheets access, browser behavior and real deployment-specific permissions still require testing.
- Before adding AI functionality for minors, implement age-appropriate safety measures, privacy protections, moderation, reporting and tutor escalation. AI output must not be treated as authoritative.

## Development roadmap

| Version | Milestone | Status |
|---|---|---|
| V1.0 | Public website, student/tutor portals, scheduling, live classes and attendance | Implemented in source |
| V1.1 | SarGamGPT — AI-powered academic doubt-solving assistant | Planned |
| V1.2 | Google Classroom integration: notes, quizzes and assignments | Planned |
| V1.3 | Examination and report card management | Proposed |
| V1.4 | Fee management and payment tracking | Proposed |
| V2.0 | Android application or mobile-first extension | Proposed |

### SarGamGPT — planned V1.1

The proposed AI assistant aims to explain mathematics, computer science, coding and AI/ML topics at the student's grade level. The planned approach is to evaluate an open-weight language model, build retrieval-augmented generation (RAG) over original or appropriately licensed academy materials and consider LoRA/QLoRA fine-tuning after evaluation.

A hosted inference service would communicate with the academy backend through authenticated endpoints. The plan includes academic-topic controls, usage limits, safety filtering and tutor oversight. The AI model has not yet been trained, evaluated or deployed.

## Developer and contact

**Rohan Bose**  
Founder and Lead Educator — SarGamCS Academy  
B.Tech, Computer Science and Engineering · KIIT University

- Academy email: [sargamcsacademy@gmail.com](mailto:sargamcsacademy@gmail.com)
- Instagram: [@sargamcsacademy](https://www.instagram.com/sargamcsacademy/)

## License

No open-source license has been specified for this repository. Confirm the intended licensing terms before redistributing or incorporating the code into another project.

---

<div align="center">

**SarGamCS Academy — Learn Today. Build Tomorrow.**

Designed to make school-aligned computing and mathematics education more accessible.

</div>
