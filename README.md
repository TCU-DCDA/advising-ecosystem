# The Advising Ecosystem

**AI-Powered Student Support at Scale**

Dr. Curt Rode | Digital Culture & Data Analytics | TCU

---

## What It Is

The Advising Ecosystem is a set of connected, deployed tools that give students 24/7 access to accurate advising information — with no login required and no student data collected.

**Department wizards** are interactive degree planners. A student selects their program, marks completed courses, builds a semester plan, and exports a PDF for their advisor. The wizard gives students and advisors a third reference point — independent of my.tcu.edu and Stellic — to audit discrepancies and arrive at advising meetings ready for the conversations that matter.

Each wizard includes a built-in **AI chat panel** powered by a shared service called **Sandra**. Sandra answers questions about program requirements, career paths, and course selection — directly inside the planning tool, with full context from the student's current plan. Conversations are anonymous: no login, no student ID, no way to link a conversation to a specific person.

Sandra draws on structured data published by each wizard's **advising manifest**. Adding a new department wizard automatically expands Sandra's knowledge — no rebuild required. Departments own their data; Sandra delivers it.

## Live Tools

| Tool | Description | URL |
|------|-------------|-----|
| **Ada** | DCDA degree planner — major + minor, 9-step wizard, PDF export | [dcda.digitcu.org](https://dcda.digitcu.org) |
| **Engelina** | English degree planner — 3 majors, 7-step wizard, prerequisite validation, PDF export | [english.digitcu.org](https://english.digitcu.org) |
| **Sandra** | AI chat layer — embedded in each wizard via slide-out panel | Accessed within wizards |

## Architecture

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
          │ (program, courses)         │ (program, courses)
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

Each wizard publishes a structured manifest containing program requirements, courses, contacts, and career data. Sandra consumes these manifests via a registry with TTL-based caching and stale-while-revalidate refresh. Adding a department costs zero AI development — a new wizard publishes a manifest; Sandra reads it automatically.

## Source Code

All repositories are public and available for review.

| Repository | Description | Language | Lines |
|------------|-------------|----------|-------|
| [advisor-chat](https://github.com/TCU-DCDA/advisor-chat) | Sandra — AI chat layer, manifest pipeline, analytics, 7 Cloud Functions | JavaScript | ~4,000 |
| [english-advising-wizard](https://github.com/TCU-DCDA/english-advising-wizard) | Engelina — English department degree planner, 75 automated tests | TypeScript | ~7,700 |
| [dcda-advising-wizard](https://github.com/TCU-DCDA/dcda-advising-wizard) | Ada — DCDA degree planner, admin panel | TypeScript | ~8,200 |
| [course-scraper](https://github.com/TCU-DCDA/course-scraper) | CLI tool for scraping TCU class schedules into offerings data | JavaScript | ~400 |

**Total: ~20,000 lines of production code across 4 repositories.**

## Privacy and Responsible AI

The system was designed around FERPA compliance from day one:

- **No student login.** None of the tools require TCU authentication or connect to student records.
- **Student data stays on-device.** Course selections are stored in the browser's localStorage only — nothing is sent to a server.
- **Chat conversations are anonymous.** No way to link a conversation to a specific student. Logged for aggregate analytics only.
- **All content is public catalog data.** The same information found in the university catalog.
- **AI responses include disclaimers.** Students are told to confirm details with their advisor.
- **Rate limiting and security.** Per-IP rate limits, postMessage origin validation, Firebase security rules.

## Key Stats

| Metric | Value |
|--------|-------|
| Production code | ~20,000 lines across 4 repos |
| Automated tests | 75 (English wizard) |
| Monthly AI cost | $5–15 total |
| Student data collected | None |
| Departments served | 2 (DCDA, English) |

## Scalability

The most important design decision was separating the data layer from the AI layer:

- **Adding a department costs zero AI development time.** A new wizard publishes a manifest; Sandra reads it automatically.
- **Adding a department costs near-zero hosting.** Firebase Hosting is free at current scale.
- **Departments own their data.** Admin panels let department staff update courses, requirements, and offerings without editing code.

Built and proven with two departments. The next step is completing Engelina's full program coverage (7 remaining programs), then offering the model to other interested departments.

---

*TCU Chancellor's AI Innovation Prize — Faculty Submission, Spring 2026*
