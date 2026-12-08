# BriefReady

**Evidence-Grounded Scope Verification & Adaptive Project Readiness Workbench**

BriefReady turns unstructured client inquiries, RFPs, and uploaded documents (`.docx`, `.pdf`, `.md`, `.txt`, `.csv`) into an auditable project brief, an 8-dimension scope readiness score, a 5-perspective risk audit, a conditional project plan, and prioritized client follow-up questions—without ever presenting assumptions as facts.

---

## Key Capabilities

- **Zero-Assumption Verification:** Every confirmed requirement is backed by a verbatim quote from the source text; unverified or ambiguous details remain locked as `To be confirmed`.
- **8-Dimension Readiness Scoring & PM Gates:** Evaluates `SCOPE`, `DELIVERABLES`, `TIMELINE`, `BUDGET`, `CONSTRAINTS`, `CLIENT_INPUTS`, `STYLE_DIRECTION`, and `DONE_CRITERIA` with commercial-risk weighting, `N/A` support for retainers/hourly work, and mandatory Go/No-Go gates for `"Ready to Quote"`.
- **Adaptive 5-Perspective Review Board:** Dynamically adapts specialist lenses to any project vertical (Software & Web, Video & Content, Design & Brand, Writing & Marketing, Architecture & Events, or custom verticals) alongside a dedicated Roadblocker Finder.
- **Evidence Highlighter & Rich Document Editor:** Highlights vague buzzwords (amber) and risky contradictions/blunders (red) in Evidence mode, and provides a full formatting toolbar, Find & Replace, and `.docx`/`.pdf` export in Edit mode.
- **Interactive BriefReady Assistant & Context:** Always-available conversational chat that answers scoping questions, flags non-brief uploads, appends client updates, and re-evaluates the full brief on demand.
- **Firebase Auth & Cloud Firestore Persistence:** Google and email/password authentication with per-user session history, uploaded file tracking, conversation subcollections, and local draft caching.

---

## Repository Structure

```text
BriefReady/
├── frontend/          # Next.js (App Router) + React + TypeScript + Tailwind CSS UI
├── backend/           # Express + TypeScript API (analysis, chat, document parse/export)
├── firestore.rules    # Cloud Firestore owner-only security rules
├── LICENSE            # Proprietary All Rights Reserved license
└── package.json       # Monorepo build & dev scripts
```

---

## Quick Start

### 1. Backend
```bash
cd backend
cp .env.example .env   # Add your AI provider API key(s) and CORS_ORIGIN
npm install
npm run dev            # Runs on http://localhost:4000
```

### 2. Frontend
```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev            # Runs on http://localhost:3000
```

### 3. Monorepo Scripts (from root)
- `npm run dev:backend` — Start backend dev server
- `npm run dev:frontend` — Start frontend dev server
- `npm run build` — Build both backend and frontend

---

## License

Copyright (c) 2026 Kiran Lal K (BriefReady). All Rights Reserved. See [LICENSE](./LICENSE).
