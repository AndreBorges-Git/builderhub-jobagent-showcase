# JobAgent

![Status](https://img.shields.io/badge/status-in%20production-2ea44f) ![Stack](https://img.shields.io/badge/stack-React%20%C2%B7%20TypeScript%20%C2%B7%20Postgres-blue) ![AI](https://img.shields.io/badge/AI-10%20agents-8250df) ![Code](https://img.shields.io/badge/source-private-lightgrey)

An AI job-search platform: it finds openings, scores the fit, writes a tailored resume and cover letter, tracks every application and prepares for each interview.

![JobAgent landing page](screenshots/jobagent-landing.jpg)

> This is a public showcase: product, architecture and decisions. The source code is private and available on request.

## Contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [Screens](#screens)
- [Architecture](#architecture)
- [AI agents](#ai-agents)
- [Key decisions](#key-decisions)
- [Stack](#stack)

## The problem

A serious international job search means hundreds of applications. Each one needs the job read carefully, a resume adapted to it, a message to the recruiter and preparation for several interview rounds. Done by hand, quality drops as volume grows.

## What it does

| Area | Features |
| --- | --- |
| Jobs for you | A daily inbox of openings that match the search profile |
| Fit score | 0 to 100 score with a requirements matrix and the reasons behind it |
| Documents | Tailored resume, cover letter, LinkedIn and email messages in English, Portuguese or Spanish |
| ATS check | Keywords from the job and a resume review against an editable rubric |
| Tracking | Every application by stage, with history and next steps |
| Interviews | Preparation by interviewer type and an interview simulator with feedback |
| Learning | Recruiter feedback turned into an action plan and an improvements report |
| Insights | Funnel, response rates and AI cost per application |
| Languages | English, Portuguese and Spanish interface |

## Screens

| Jobs for you | Application fit |
| --- | --- |
| ![Jobs for you](screenshots/jobagent-jobs-for-you.jpg) | ![Application fit](screenshots/jobagent-application-fit.jpg) |
| **Tailored resume** | **Interview feedback** |
| ![Tailored resume](screenshots/jobagent-tailored-resume.jpg) | ![Interview feedback](screenshots/jobagent-interview-feedback.jpg) |
| **Insights** | |
| ![Insights](screenshots/jobagent-insights.jpg) | |

## Architecture

```mermaid
flowchart LR
  U[Candidate<br/>web app] --> S[Authenticated server functions]
  S --> DB[(Postgres<br/>row-level security)]
  S --> N[Automation layer<br/>n8n]
  N --> AI[Claude models]
  N -- write-back through an allow-listed endpoint --> DB
  DB --> F[Job-search funnel<br/>in the database]
  N --> MAIL[Morning report]
```

- **AI work runs in the automation layer**, started only by signed-in users through the server, never from the browser.
- **Results come back through one allow-listed endpoint**, which accepts only the fields each step may change.
- **Cost is tracked** per user, application and step.

A typical application, end to end:

```mermaid
flowchart LR
  A[Job found or pasted] --> B[Job description fetched]
  B --> C[Analysis and fit score]
  C --> D[Tailored resume and letter]
  D --> E[ATS check]
  E --> F[Applied and tracked]
  F --> G[Interview prep and simulator]
  G --> H[Feedback and lessons]
```

## AI agents

| Agent | What it does |
| --- | --- |
| Profile import | Reads a LinkedIn export or public profile into a structured candidate profile |
| Job description fetch | Gets the full job text from a link |
| Job analysis and fit score | Compares the job with the profile and scores the fit from 0 to 100 |
| Resume and messages | Writes the tailored resume, cover letter and outreach in the chosen language, with a quality check |
| Interview prep | Prepares for HR, technical and hiring-manager rounds |
| Interview simulator | Asks stage-specific questions and scores the answers |
| Feedback and lessons | Turns recruiter feedback into an action plan |
| Job-search agent | A cost-tiered funnel: cheap filters first, AI only on the best matches |
| Stage tracker | Reads recent recruiter emails and updates application stages, with a morning report |
| ATS check | Reviews the resume against job keywords and a rubric |

## Key decisions

| # | Decision | Why |
| --- | --- | --- |
| 1 | AI work runs in n8n, started only through authenticated server functions | Keys never reach the browser, every call has a user |
| 2 | Write-back through one allow-listed endpoint | A step can only change the fields it owns |
| 3 | Stage changes through a catalog | Consistent funnel and reports |
| 4 | Outbound lock for test accounts and drafts | Nothing is sent by accident |
| 5 | Job-search agent as a cost-tiered funnel inside Postgres | Low cost per opening reviewed |
| 6 | Derived data written by the database | Scores and counts cannot be edited from the screen |
| 7 | Three interface languages, document language chosen apart | A Brazilian candidate can apply in English |
| 8 | AI cost tracked per user, application and step | Clear unit economics |

## Stack

React, TypeScript, TanStack Start, Tailwind, Postgres (Supabase) with row-level security, n8n, Claude models. Built with Lovable and Claude.

---

Part of [Builder Hub](https://github.com/AndreBorges-Git/builder-hub) · All rights reserved
