# The Advising Ecosystem — Appendix

**AI-Powered Student Support at Scale**

Dr. Curt Rode | Digital Culture & Data Analytics | TCU

TCU Chancellor's AI Innovation Prize — Spring 2026

---

## A. Source Code Repositories

All repositories are public and available for review.

### A.1 Sandra — AI Chat Layer

- **Repository:** [advisor-chat](https://github.com/TCU-DCDA/advisor-chat)
- **Language:** JavaScript
- **Lines of code:** ~4,000
- **Description:** AI chat layer powering contextual advising panels. Includes manifest pipeline, analytics, and 7 Firebase Cloud Functions.
- **Key components:** Manifest registry and loader, Claude Sonnet 4 API integration, Firestore aggregate analytics, rate limiting, postMessage origin validation.

### A.2 Engelina — English Degree Planner

- **Repository:** [english-advising-wizard](https://github.com/TCU-DCDA/english-advising-wizard)
- **Language:** TypeScript
- **Lines of code:** ~7,700
- **Description:** Interactive degree planner for English, Creative Writing, and Writing & Rhetoric. 3 majors, 7-step wizard with prerequisite validation and PDF export.
- **Automated tests:** 75
- **URL:** [english.digitcu.org](https://english.digitcu.org)

### A.3 Ada — DCDA Degree Planner

- **Repository:** [dcda-advising-wizard](https://github.com/TCU-DCDA/dcda-advising-wizard)
- **Language:** TypeScript
- **Lines of code:** ~8,200
- **Description:** Interactive degree planner for Digital Culture & Data Analytics. Major + minor, 9-step wizard with PDF export and admin panel.
- **URL:** [dcda.digitcu.org](https://dcda.digitcu.org)

### A.4 Course Scraper

- **Repository:** [course-scraper](https://github.com/TCU-DCDA/course-scraper)
- **Language:** JavaScript
- **Lines of code:** ~400
- **Description:** CLI tool for scraping TCU class schedules into structured offerings data consumed by the wizards.

**Total: ~20,000 lines of production code across 4 repositories.**

---

## B. Architecture Details

### B.1 System Diagram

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

### B.2 Data Flow

1. **Student interacts with wizard** — selects program, marks completed courses, builds semester plan.
2. **Student opens chat panel** — SandraPanel iframe loads within the wizard.
3. **Context is passed via postMessage** — wizard sends current program and course selections to Sandra.
4. **Sandra fetches the manifest** — structured JSON published by the wizard at its deployed URL, cached with TTL and stale-while-revalidate.
5. **Sandra generates a response** — using Claude Sonnet 4, grounded in manifest data and the student's current plan context.
6. **Analytics are logged** — aggregate only, no personally identifiable information.

### B.3 Manifest Model

Each wizard publishes a structured JSON manifest containing:

- Program requirements (courses, credit hours, prerequisites)
- Course catalog data (descriptions, availability, sections)
- Contact information (advisors, department offices)
- Career data (career paths, graduate programs)

Sandra consumes these manifests via a registry with:

- **TTL-based caching** — avoids redundant fetches
- **Stale-while-revalidate refresh** — serves cached data while fetching updates
- **Schema validation** — ensures manifest integrity

Adding a department costs zero AI development. A new wizard publishes a manifest; Sandra reads it automatically.

---

## C. Privacy and FERPA Compliance Details

### C.1 Design Principles

The system was designed around FERPA compliance from day one. No student education records are accessed, stored, or transmitted.

### C.2 Specific Safeguards

| Safeguard | Implementation |
|-----------|---------------|
| No student login | None of the tools require TCU authentication or connect to student records |
| Data stays on-device | Course selections stored in browser localStorage only — nothing sent to a server |
| Anonymous chat | No way to link a conversation to a specific student; logged for aggregate analytics only |
| Public catalog data only | Same information found in the university catalog |
| AI disclaimers | Students told to confirm details with their advisor |
| Rate limiting | Per-IP rate limits prevent abuse |
| Origin validation | postMessage origin validation ensures only authorized wizards communicate with Sandra |
| Firebase security rules | Database access restricted to Cloud Functions only |

### C.3 What Is Not Collected

- Student names or IDs
- TCU credentials
- IP addresses (beyond ephemeral rate-limiting)
- Course selections (remain in browser localStorage)
- Chat conversation attribution to specific students

---

## D. Key Statistics

| Metric | Value |
|--------|-------|
| Production code | ~20,000 lines across 4 repos |
| Automated tests | 75 (English wizard) |
| Monthly AI cost | $5–15 total |
| Student data collected | None |
| Departments served | 2 (DCDA, English) |
| Cloud Functions | 7 (Sandra) |
| Languages | TypeScript, JavaScript |
| Hosting | Firebase Hosting (free tier) |
| AI model | Claude Sonnet 4 (Anthropic) |

---

## E. Scalability Model

### E.1 Adding a New Department

1. Department builds a wizard (or adapts the existing template).
2. Wizard publishes an advising manifest at its deployed URL.
3. Manifest is registered in Sandra's manifest registry.
4. Sandra automatically discovers and caches the new manifest.
5. Students in the new department get AI-powered advising chat immediately.

### E.2 Cost Model

- **AI development for new department:** Zero — Sandra reads manifests automatically.
- **Hosting for new department:** Near-zero — Firebase Hosting is free at current scale.
- **Data ownership:** Departments own their data via admin panels. Staff update courses, requirements, and offerings without editing code.

### E.3 Current Status

Built and proven with two departments (DCDA and English). The next step is completing Engelina's full program coverage (7 remaining programs), then offering the model to other interested departments.

---

*TCU Chancellor's AI Innovation Prize — Faculty Submission, Spring 2026*
