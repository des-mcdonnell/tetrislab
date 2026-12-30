# TetrisLab

TetrisLab is the experimental application for a research project on the **Differential Effects of Interrupting 📢 and Distracting 👋 UI Notifications on Flow 🧘 and Performance 📈**, conducted as part of IADT's [MSc Cyberpsychology](https://iadt.ie/courses/cyberpsychology/) programme.

Participants played a short game of Tetris while receiving one of three notification conditions, and answered questionnaires on media multitasking before and flow after.

> **Status: decommissioned (December 2026).** Data collection has finished and the hosted study (tetrislab.study) is offline. This repository is kept as a record of the application.

![Welcome page](docs/screenshots/01-home.png)

## The study, step by step

| # | Step | Route | What happens |
|---|---|---|---|
| 1 | Information | `/info-sheet` | Participant information sheet; the participant confirms they've read it |
| 2 | Particulars | `/particulars` | Gender, age band and eligibility checks (desktop, quiet setting, familiar with Tetris, normal vision, no ADHD) |
| 3 | Consent | `/consent` | Informed consent statements |
| 4 | MMT-R | `/mmtr` | Media Multitasking-Revised questionnaire (18 items) |
| 5 | Tetris | `/tetris` | The game, with the assigned notification condition |
| 6 | FSS | `/fss` | Flow State Scale questionnaire |
| 7 | Debrief | `/debrief` | Debrief sheet |
| 8 | Finish | `/finish` | Responses are saved and the participant gets a unique participant code, which they quote by email to have their data withdrawn later |

Steps must be completed in order: opening a later step directly returns the participant to the start. A **Withdraw from study** button in the header ends the session at any point without saving anything (`/withdraw`).

| Information sheet | Particulars |
|---|---|
| ![Information sheet](docs/screenshots/02-info-sheet.png) | ![Particulars](docs/screenshots/03-particulars.png) |
| **Consent** | **MMT-R questionnaire** |
| ![Consent](docs/screenshots/04-consent.png) | ![MMT-R](docs/screenshots/05-mmtr.png) |
| **FSS questionnaire** | **Debrief** |
| ![FSS](docs/screenshots/09-fss.png) | ![Debrief](docs/screenshots/10-debrief.png) |

## Notification conditions

Each participant is randomly assigned one condition (or a specific one with `?variant=a` or `?variant=b` on `/info-sheet`). In both notification conditions a notification appears every 10 seconds during the game.

| Condition | Notification | Behaviour |
|---|---|---|
| Control | None | Tetris only |
| A: distracting | Passive toast in the corner | Shows a short statement and disappears by itself after 5 seconds; the game keeps running |
| B: interrupting | Modal dialog over the board | Asks a yes/no question and blocks the game until the participant answers |

| Control | A: distracting | B: interrupting |
|---|---|---|
| ![Tetris, control](docs/screenshots/07-tetris-playing.png) | ![Distracting notification](docs/screenshots/13-variant-a-distracting-notification.png) | ![Interrupting notification](docs/screenshots/12-variant-b-interrupting-notification.png) |

## How it's built

| Part | Technology |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript |
| UI | MUI 6 and Toolpad, Sass |
| Data | Supabase (Postgres): one row per participant in the `participants` table, written by a server action on the Finish step |
| Monitoring | Sentry |
| Tests | Cypress end-to-end tests for the control flow and both notification variants |
| Hosting (while live) | Vercel, at tetrislab.study |

`scripts/` holds the data-preparation script that turns a CSV export of the `participants` table into analysis-ready CSV and JSON (see `scripts/README.md`).

## Running it locally

```bash
npm install
npm run dev     # http://localhost:3000
```

The Finish step needs `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` to save responses. Without a database, every other step still works.

End-to-end tests (they walk through the whole study, including saving on the Finish step, so point them at a test database):

```bash
npm run cy:open
```

The screenshots above were taken from a local build with an unreachable database address, so no data was written.
