---
theme: default
title: The Advising Ecosystem
info: |
  AI-Powered Student Support at Scale
  TCU Chancellor's AI Innovation Prize — Spring 2026
author: Dr. Curt Rode
keywords: advising, AI, TCU, FERPA, degree planning
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# The Advising Ecosystem

**AI-Powered Student Support at Scale**

Dr. Curt Rode | Digital Culture & Data Analytics | TCU

TCU Chancellor's AI Innovation Prize — Spring 2026

---

# The Problem

Students need accurate advising information — but access is limited

- Advisor meetings are short and infrequent
- my.tcu.edu and Stellic sometimes disagree
- Students arrive unprepared, spending meeting time on logistics
- No way to explore "what if" scenarios outside office hours

---

# The Solution

A set of connected, deployed tools giving students **24/7 access** to accurate advising information

- **No login required**
- **No student data collected**
- **Public catalog data only**

---

# Live Tools

| Tool | What It Does |
|------|-------------|
| **Ada** | DCDA degree planner — major + minor, 9-step wizard, PDF export |
| **Engelina** | English degree planner — 3 majors, 7-step wizard, prerequisite validation, PDF export |
| **Sandra** | AI chat layer — embedded in each wizard via slide-out panel |

<br>

- Ada: [dcda.digitcu.org](https://dcda.digitcu.org)
- Engelina: [english.digitcu.org](https://english.digitcu.org)

---

# How the Wizards Work

Students use interactive degree planners to:

1. Select their program (major / minor / concentration)
2. Mark completed courses
3. Build a semester-by-semester plan
4. Export a PDF for their advisor

The wizard gives students and advisors a **third reference point** — independent of my.tcu.edu and Stellic — to audit discrepancies and arrive at meetings ready for the conversations that matter.

---

# Sandra: The AI Chat Layer

Each wizard includes a built-in **AI chat panel** powered by Sandra

- Answers questions about program requirements, career paths, and course selection
- Full context from the student's current plan
- Conversations are **anonymous** — no login, no student ID, no way to link a conversation to a specific person

---

# Architecture

```
┌─────────────────────┐     ┌─────────────────────┐
│   Ada (DCDA)        │     │  Engelina (English)  │
│   dcda.digitcu.org  │     │  english.digitcu.org │
│                     │     │                      │
│  ┌───────────────┐  │     │  ┌───────────────┐   │
│  │ SandraPanel   │  │     │  │ SandraPanel   │   │
│  │ (chat iframe) │  │     │  │ (chat iframe) │   │
│  └──────┬────────┘  │     │  └──────┬────────┘   │
└─────────┼───────────┘     └─────────┼────────────┘
          │ postMessage                │ postMessage
          ▼                            ▼
┌──────────────────────────────────────────────────┐
│              Sandra (AI Chat Layer)               │
│         Firebase Cloud Functions (Node 22)        │
│                                                   │
│  ┌─────────────┐  ┌──────────┐  ┌─────────────┐  │
│  │  Manifest   │  │  Claude   │  │  Analytics  │  │
│  │  Registry   │  │ Sonnet 4  │  │  (Firestore)│  │
│  │  + Loader   │  │   API     │  │  aggregate  │  │
│  └──────┬──────┘  └──────────┘  └─────────────┘  │
└─────────┼────────────────────────────────────────┘
          │ fetch + TTL cache
          ▼
┌──────────────────────────────────────────────────┐
│            Advising Manifests (JSON)              │
│  Published by each wizard at its deployed URL     │
│  Schema-validated · Versioned · Cached            │
└──────────────────────────────────────────────────┘
```

---

# The Manifest Model

The key architectural insight: **separate data from AI**

- Each wizard publishes a structured JSON **manifest** containing program requirements, courses, contacts, and career data
- Sandra consumes manifests via a registry with TTL-based caching and stale-while-revalidate refresh
- Adding a department costs **zero AI development** — a new wizard publishes a manifest; Sandra reads it automatically

Departments own their data; Sandra delivers it.

---

# Privacy and FERPA Compliance

Designed around FERPA compliance from day one

- **No student login** — no TCU authentication, no student records
- **Data stays on-device** — course selections stored in browser localStorage only
- **Anonymous chat** — no way to link a conversation to a specific student
- **Public catalog data only** — same information found in the university catalog
- **AI disclaimers** — students told to confirm details with their advisor
- **Rate limiting and security** — per-IP rate limits, postMessage origin validation, Firebase security rules

---

# By the Numbers

| Metric | Value |
|--------|-------|
| Production code | ~20,000 lines across 4 repos |
| Automated tests | 75 (English wizard) |
| Monthly AI cost | $5–15 total |
| Student data collected | None |
| Departments served | 2 (DCDA, English) |

---

# Source Code

All repositories are **public** and available for review

| Repository | Description | Lines |
|------------|-------------|-------|
| [advisor-chat](https://github.com/TCU-DCDA/advisor-chat) | Sandra — AI chat layer, manifest pipeline, 7 Cloud Functions | ~4,000 |
| [english-advising-wizard](https://github.com/TCU-DCDA/english-advising-wizard) | Engelina — English degree planner, 75 automated tests | ~7,700 |
| [dcda-advising-wizard](https://github.com/TCU-DCDA/dcda-advising-wizard) | Ada — DCDA degree planner, admin panel | ~8,200 |
| [course-scraper](https://github.com/TCU-DCDA/course-scraper) | CLI tool for scraping TCU class schedules | ~400 |

---

# Scalability

- **Adding a department costs zero AI development time** — a new wizard publishes a manifest; Sandra reads it automatically
- **Adding a department costs near-zero hosting** — Firebase Hosting is free at current scale
- **Departments own their data** — admin panels let staff update courses, requirements, and offerings without editing code

---

# What's Next

- Complete Engelina's full program coverage (7 remaining programs)
- Offer the model to other interested departments
- Built and proven with two departments — ready to scale

---
layout: center
---

# Thank You

Dr. Curt Rode | Digital Culture & Data Analytics | TCU

Ada: [dcda.digitcu.org](https://dcda.digitcu.org) | Engelina: [english.digitcu.org](https://english.digitcu.org)

*TCU Chancellor's AI Innovation Prize — Spring 2026*
