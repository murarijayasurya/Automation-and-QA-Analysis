# Automation & QA Developer — Take-Home Assessment

## Task 1 — Web App QA & Debug Report

### Loom Link - https://www.loom.com/share/75bbcdb50aa747cbace24cafb4b3eafe

### App Tested

**Conduit (RealWorld Demo)** — https://angular.realworld.io  
_(Note: https://demo.realworld.io was offline during testing — AWS S3 NoSuchBucket error — documented as Issue #0)_

### Testing Approach

Manually exercised all main user flows: sign-up, login, create/edit/delete article, add comments, follow users, favourite articles, pagination, and logout. Used Chrome DevTools (Network, Console, Application tabs), Lighthouse accessibility audit, and Postman for direct API testing. Network failure scenarios were simulated using Chrome DevTools offline mode.

### Issues Found (8 total)

| #   | Title                                                                 | Severity     |
| --- | --------------------------------------------------------------------- | ------------ |
| 0   | Production hosting failure — app entirely offline (demo.realworld.io) | **Critical** |
| 1   | No client-side form validation on Sign Up                             | High         |
| 2   | 1-character password accepted — no strength enforcement               | **Critical** |
| 3   | Broken pagination — page 2 shows same articles as page 1              | High         |
| 4   | Edit article silently discards changes on network error               | High         |
| 5   | JWT auth token stored in localStorage (XSS risk)                      | High         |
| 6   | No CSRF protection on state-changing endpoints                        | High         |
| 7   | Missing ARIA labels on icon-only buttons                              | Medium       |

### Root Cause Analysis

Full root cause analysis for **Issue #2 (Weak Password Enforcement)** is in the PDF report — covers what is happening, why (no frontend Validators.minLength + no backend length check), security impact (OWASP ASVS violation), and exact fix with code snippets for both Angular frontend and Express backend.

**Report file:** `Task1_QA_Report_Murari_Jayasurya.pdf`

---

## Task 2 — n8n Morning Brief Workflow

**File:** `Task2_Workflow_MURARI.json`

### APIs Used

**1. HackerNews Firebase REST API** (free, no API key required)

- Why: Zero auth setup, always available, returns real-time trending tech content relevant to a developer team's morning brief
- Endpoint 1: `GET https://hacker-news.firebaseio.com/v0/topstories.json` — returns array of top story IDs
- Endpoint 2: `GET https://hacker-news.firebaseio.com/v0/item/{id}.json` — returns full story details (title, score, author, URL)

**2. Telegram Bot API** (free, via n8n native credential)

- Why: Free, instant delivery, no email spam, works on mobile — ideal for a team daily digest

### Workflow Architecture

```
Schedule Trigger (every 1hr)
        ↓
HN — Get Top Story IDs
        ↓
Slice Top 5 IDs  [Code Node]
        ↓
HN — Fetch Each Story  [Second API call — enrichment]
        ↓
Score >= 100?  [IF Node — conditional branch]
    ↓               ↓
High Score      Rising Stories
Digest Format   Digest Format
    ↓               ↓
Telegram Send   Telegram Send
        ↓
Error Handler  [catch-all]
```

### Transformation Logic

A Code node slices the first 5 IDs from the top stories array and maps them into 5 separate items for parallel HTTP enrichment calls. Each item then hits the `/item/{id}.json` endpoint to get full story details. The IF node branches on `score >= 100` — high-engagement stories get labelled "🔥 High-Score", newer stories get labelled "📰 Rising". A second Code node formats a Markdown digest string combining title, score, and author for all 5 items.

### Error Handling

- `continueOnFail: true` is set on **all HTTP Request nodes** — a single failed story fetch does not crash the whole workflow
- A dedicated **Error Handler Code node** at the end of the chain logs all failed items with timestamps to the n8n execution log
- No secrets are hardcoded — the Telegram Bot Token is stored in n8n's Credentials store and referenced by node ID

### How to Run

1. Import `Task2_Workflow_MURARI.json` into n8n
2. Go to Settings → Credentials → New → Telegram API → paste Bot Token
3. Update both Telegram nodes: select credential + enter Chat ID
4. Click Execute Workflow → all nodes should turn green
5. Check Telegram for the digest message

---

## Bonus — Uptime Monitor Workflow

**File:** `Bonus_UptimeMonitor_MURARI.json`

Pings `https://angular.realworld.io` every **5 minutes**, checks the HTTP status code, and sends an immediate Telegram alert if the response is anything other than 200.

### Flow

```
Every 5 Minutes (Schedule)
        ↓
Ping angular.realworld.io  [HTTP Request, continueOnFail: true]
        ↓
Check Status Code  [Code Node — extracts statusCode + responseTime]
        ↓
Status is 200?  [IF Node]
    ↓               ↓
Log — Site UP   Format Alert Message
                    ↓
              Telegram — Send Alert
```

### Alert Message Format

```
🚨 DOWNTIME ALERT
URL: https://angular.realworld.io
Status: 404 (or 0 for no response)
Time: 2026-06-01T12:00:00.000Z
Immediate investigation required.
```

### Error Handling

- `continueOnFail: true` on the HTTP ping node — if the site is completely unreachable (timeout/DNS failure), the workflow continues to the alert branch rather than crashing
- Status 0 (no response / timeout) is treated the same as a non-200 — alert fires either way

---

## Brief Documentation of Work Done

**Task 1** — Tested the Conduit RealWorld Angular demo app by manually exercising all user flows. Discovered 8 issues ranging from a complete hosting failure (AWS S3 bucket deleted) to security vulnerabilities (weak passwords, XSS risk via localStorage JWT) to UX issues (silent data loss, broken pagination). Wrote a structured bug report with severity ratings and a detailed root cause analysis for the password enforcement issue, including frontend and backend fix code.

**Task 2** — Built an n8n workflow that fetches the top 5 HackerNews stories every hour using two chained API calls (story IDs → story details), transforms the results with a Code node, branches by score threshold using an IF node, and delivers a formatted Markdown digest to Telegram. All HTTP nodes have continueOnFail enabled and a centralised error handler logs failures without crashing the workflow. No secrets are hardcoded.

**Bonus** — Built a second n8n workflow that pings the tested app every 5 minutes and sends an immediate Telegram alert if HTTP status is not 200, including the status code and timestamp in the message.

---

## Tools & Technologies Used

- **n8n** (self-hosted via npx / n8n Cloud) — workflow automation
- **HackerNews Firebase REST API** — primary data source
- **Telegram Bot API** — notification output
- **Lighthouse** — accessibility and best practices audit
- **angular.realworld.io** — web app under test
