# Disha: a live AI career compass for students

**Hackathon project for Problem Statement 01: AI-Powered Education & Career Intelligence Platform.**

Disha (Hindi for "direction") takes a student from the first admission question to a job-ready profile in one connected web app. Scores update live as the student types, and every result feeds the next step.

- Live demo (with AI features): https://claude.ai/artifact/DDFBDpPGQwX2YCZwfdeUn7
- Full project documentation: [`docs/Disha-Project-Documentation.pdf`](docs/Disha-Project-Documentation.pdf) (also available as [.docx](docs/Disha-Project-Documentation.docx))

![Compass tab](docs/screenshots/compass.png)

## Features

| Tab | What it does |
|---|---|
| Compass | Live ATS score, skill matches and an animated career compass from a pasted or uploaded PDF resume |
| Route | Mountain-trail learning path built from the student's skill gaps, with progress tracking |
| Interview | Conversational mock interview that reads the resume, scores each answer and asks follow-ups |
| Radar | Pass-chance radar chart with what-if scenarios and a one-click best improvement |
| Admissions | Concierge chat, application countdown, documents checklist and fee estimator |
| Job match | Compares a job description with the resume, with an X-ray view of missing keywords |
| Mentors | Cohort map, student profiles and AI-drafted nudge messages (pre-loaded with 14 demo students) |
| Progress | Readiness index, levels, passport stamps, trend chart, weekly study plan and report download |

## Run it

It is a single static file with no build step.

```bash
git clone https://github.com/akashdeep4303/disha.git
cd disha
# open index.html in a browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

To publish it yourself: **Settings > Pages > Deploy from branch > main > / (root)**.

### What works where

The app was built and published on claude.ai, where AI and device features are provided by the platform. Outside claude.ai (for example on GitHub Pages or localhost):

| Feature | claude.ai live demo | Standalone copy |
|---|---|---|
| Live resume scoring, compass, route, radar, job match, mentors, progress | Yes | Yes |
| PDF resume upload | Yes | Yes (needs internet for the pdf.js library) |
| AI interviewer, resume coaching, cover letter, study plan, nudges, AI admissions answers | Yes (asks permission first) | No. The app switches to its built-in practice mode and rule-based answers |
| Voice answers, report download | Where supported | No |

Nothing breaks without AI: every AI feature has a rule-based fallback.

## How it works

- Pure HTML, CSS and JavaScript with inline SVG. No framework and no backend.
- Resume analysis, career fit, route building, readiness index, pass-chance prediction and job matching all run in the browser.
- Resume text is sent to Claude only when the user starts an AI feature.
- Progress snapshots, route ticks, the documents checklist and the mentor cohort are saved in the browser's localStorage.

![Architecture](docs/architecture.png)

## Honest notes on the models

- The ATS score, career fit and job match are transparent rule-based scoring.
- The pass-chance model is a logistic formula with hand-set, **illustrative** weights. It is not trained on real student data and the app says so.
- The demo cohort, sample resume and admissions facts (Northfield Institute) are synthetic sample data.

See section 7 and 8 of the documentation for formulas and details.

## Screenshots

| | |
|---|---|
| ![Route](docs/screenshots/route.png) | ![Interview](docs/screenshots/interview.png) |
| ![Radar](docs/screenshots/radar.png) | ![Admissions](docs/screenshots/admissions.png) |
| ![Job match](docs/screenshots/job-match.png) | ![Mentors](docs/screenshots/mentors.png) |
| ![Progress](docs/screenshots/progress.png) | ![Mobile](docs/screenshots/mobile.png) |

## Repository layout

```
index.html                 the whole application
docs/                      project documentation (PDF and DOCX), architecture diagram
docs/screenshots/          screenshots of every tab
```

## Author

Akash Deep
