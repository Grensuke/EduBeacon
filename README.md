# EduBeacon

[![Client build](https://github.com/Grensuke/EduBeacon/actions/workflows/ci.yml/badge.svg)](https://github.com/Grensuke/EduBeacon/actions/workflows/ci.yml)

**A student support dashboard for mentors, administrators and students.** Built for Smart India Hackathon 2025, EduBeacon brings attendance, academic results and fee records together so mentors can decide where a conversation might help.

[Quick start](#quick-start) · [How flags work](#how-flags-work) · [API and deployment](EduBeacon/README.md) · [Report an issue](https://github.com/Grensuke/EduBeacon/issues)

## A walkthrough with sample data

1. **Administrator** · Create an organization, add a mentor and a fictional student, then assign the student to the mentor.
2. **Mentor** · Review assigned students, open a profile and check the reasons behind each flag. Confirm the underlying records before reaching out.
3. **Student** · Check the timetable, record a wellbeing update or ask the optional Gemini chatbot a question.

## How flags work

The [risk analysis service](EduBeacon/server/services/RiskAnalysisService.js) applies explicit rules. The [chatbot](EduBeacon/server/routes/student.js) is a separate feature. A risk flag indicates a reason for human review and does not estimate the probability of a student dropping out.

| Signal | High | Medium if no high rule applies |
| --- | --- | --- |
| Attendance | Below 60% | Below 75% |
| Academics | GPA below 2.0 or recent test average below 50% | GPA below 2.5 or recent test average below 65% |
| Fees | Overdue status or an unpaid balance past its due date | Partial payment or a pending balance |

Two high flags produce a **critical** overall level. One high flag or two medium flags produce **high**. One medium flag produces **medium**. Otherwise the level is **low**.

For example, a student with 70% attendance, a 3.0 GPA, an 80% recent test average and a partial payment that is not overdue has two medium flags. The overall level is high. Missing grades or attendance can default to zero, so check for incomplete records first.

## Quick start

Use Node.js, npm and a local or hosted MongoDB database. Use fictional records for demonstrations.

```bash
git clone https://github.com/Grensuke/EduBeacon.git
cd EduBeacon/EduBeacon
npm run setup
```

The two directory names are intentional. The repository contains an inner application folder. The [setup script](EduBeacon/setup.js) installs dependencies and creates `server/.env` if absent.

Set `MONGODB_URI` and a unique `JWT_SECRET` in `server/.env`. Set `GEMINI_API_KEY` only when testing live chat. Run `npm run dev` from the same application directory.

| Service | Address |
| --- | --- |
| React client | [localhost:3000](http://localhost:3000) |
| Express health check | [localhost:5000/api/health](http://localhost:5000/api/health) |

## Architecture

```mermaid
flowchart TD
    A[React role dashboards] --> B[Express API and role checks]
    B --> C[MongoDB via Mongoose]
    B --> D[Risk rules]
    B --> E[Optional Gemini chat]
```

The [developer guide](EduBeacon/README.md) covers role-specific endpoints, environment settings and deployment. Avoid sending identifying student information to external chat services.

## Project context

EduBeacon was developed for Smart India Hackathon 2025 and is subject to the competition guidelines. Thanks to the React, Node.js and MongoDB communities.
