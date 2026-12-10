# BriefReady — Complete Technical & Product Documentation

> **Evidence-Grounded Scope Verification & Adaptive Project Readiness Workbench**  
> Turning unstructured client inquiries, RFPs, and uploaded documents into auditable project briefs, deterministic readiness scores, multi-perspective risk audits, conditional work plans, and client-ready follow-up questions—with **zero hallucinated assumptions**.

---

## Table of Contents

1. [Executive Summary & Value Proposition](#1-executive-summary--value-proposition)
2. [System Architecture & Tech Stack](#2-system-architecture--tech-stack)
3. [Core Verification Engine & Guardrails (`backend/src/lib/guardrails.ts`)](#3-core-verification-engine--guardrails)
4. [Multi-Provider AI Failover Engine (`backend/src/lib/providers.ts`)](#4-multi-provider-ai-failover-engine)
5. [Backend REST API & Document Pipeline (`backend/src/routes/`)](#5-backend-rest-api--document-pipeline)
6. [AI Structured Output Schemas (`backend/src/lib/schema.ts`)](#6-ai-structured-output-schemas)
7. [Frontend Architecture & Core Functions (`frontend/src/`)](#7-frontend-architecture--core-functions)
8. [Rich Document Editor & Utilities (`frontend/src/components/editor/`)](#8-rich-document-editor--utilities)
9. [Firebase Auth, Firestore Persistence & Security](#9-firebase-auth-firestore-persistence--security)
10. [Complete Data Models & Type Reference](#10-complete-data-models--type-reference)
11. [Quick Start, Environment Variables & Scripts](#11-quick-start-environment-variables--scripts)

---

## 1. Executive Summary & Value Proposition

### The Problem
Freelancers, agencies, and product teams lose billions annually to **scope creep, missed assumptions, and under-quoted fixed-price projects**. Clients send vague messages (*"Need a modern website ASAP, make it pop"*), and generic AI assistants happily invent missing timelines, tech stacks, or deliverables—creating dangerous false confidence before a contract is signed.

### The BriefReady Solution
BriefReady is an **evidence-grounded Virtual Review Board** that enforces a strict **Zero-Assumption Rule**:
- **Verbatim-Only Verification:** Every `CONFIRMED` requirement must be backed by an exact verbatim substring (`exactQuote`) from the client's raw request. Any AI claim that fails programmatic quote verification is automatically downgraded to `MISSING` and locked as `"To be confirmed"`.
- **Deterministic Readiness Scoring (0–100%):** Combines 8 weighted commercial-risk dimensions (`SCOPE`, `DELIVERABLES`, `TIMELINE`, `BUDGET`, `CONSTRAINTS`, `CLIENT_INPUTS`, `STYLE_DIRECTION`, `DONE_CRITERIA`) with deterministic regex floors, `N/A` support for retainers/hourly advisory, and mandatory PM Go/No-Go gates before awarding `"Ready to Quote"`.
- **Adaptive 5-Perspective Review Board:** Spins up 4 domain-accurate specialist lenses (across Software & Web, Video & Content, Design & Brand, Writing & Marketing, Architecture & Events, or any custom vertical) plus a dedicated **Roadblocker Finder** in a single AI pass.
- **High-Availability Multi-Provider AI Failover:** Routes across **8 AI providers** (Groq, Gemini, NVIDIA, OpenRouter, HuggingFace, Mistral, DeepSeek, SambaNova) with multi-key rotation, 46-second global deadline enforcement, and zero-key **Demo Mode** fallback.

---

## 2. System Architecture & Tech Stack

```text
BriefReady/
├── frontend/                   # Next.js 16 (App Router) + React 19 + TypeScript + Tailwind CSS v4
│   ├── src/app/
│   │   ├── page.tsx            # Main workbench, state orchestration, chat & session sync
│   │   ├── layout.tsx          # Root layout & metadata
│   │   └── api/[...path]/      # Server-side proxy to Express backend (58s timeout)
│   ├── src/components/         # Review Board tabs, SourceViewer, ZoomedDocumentEditor, Onboarding
│   └── src/lib/                # Firebase Auth/Firestore, session persistence, API URL resolver
├── backend/                    # Express + TypeScript API
│   ├── src/server.ts           # Express app, CORS, /health, route mounting
│   ├── src/routes/             # /api/analyze, /api/chat, /api/parse-document, /api/export-document
│   ├── src/lib/                # guardrails.ts, providers.ts, schema.ts
│   └── src/data/samples.ts     # Sample presets & offline Demo Mode payloads
├── firestore.rules             # Cloud Firestore owner-only security rules
└── package.json                # Monorepo build & dev scripts
```

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js `16.5.0`, React `19.3.1`, TypeScript, Tailwind CSS `4.3.5`, `lucide-react` |
| **Backend** | Node.js, Express `4.21.2`, TypeScript `5.7.3`, `tsx` |
| **AI & Schema** | `@google/genai` (`3.7.0`) + OpenAI-compatible REST clients for 7 additional providers |
| **Document I/O** | `multer` (10 MB upload), `mammoth` (`.docx` parse), `unpdf` (`.pdf` parse), `docx` (`.docx` export), `pdfkit` (`.pdf` export) |
| **Auth & Database** | Firebase Auth (Google + Email/Password), Cloud Firestore (with localStorage fallback) |

---

## 3. Core Verification Engine & Guardrails

File: [`backend/src/lib/guardrails.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/lib/guardrails.ts)

This module is BriefReady's core intellectual property—guaranteeing that LLM outputs are **deterministic, auditable, and free of hallucinated requirements**.

### Key Functions

#### `isVerbatimQuote(rawRequest: string, quote: string | null | undefined): boolean`
Verifies that an AI-cited `exactQuote` actually exists in the client's `rawRequest` using a 3-tier matching pipeline:
1. **Normalized Exact Substring:** Normalizes smart quotes, dashes, hyphenated line breaks, whitespace, and casing (`normalizeForQuote`).
2. **Punctuation-Stripped Match:** Strips punctuation/bullets (`stripPunct`) for minor formatting differences (minimum 4 characters).
3. **Ordered Token Overlap:** For quotes with 3+ words, verifies that at least **80%** of tokens appear in order within 120-character windows.

#### `applyZeroAssumptionGuardrails(rawRequest, payload, meta): AnalysisResponse`
Post-processes raw LLM output and enforces all safety invariants:
- **Lens Normalization:** Maps `lensId` and `lensIds` to valid IDs from `activeLenses` (with fallback to the first non-roadblocker lens).
- **Dimension & Status Normalization:** Normalizes fuzzy LLM dimension/status strings via `normalizeDimension` and `normalizeStatus`.
- **Quote Verification & Downgrade:** Checks every `CONFIRMED` or `UNCLEAR` audit item with `isVerbatimQuote()`. If the quote is not verbatim, increments `guardrailsDowngradedCount`, downgrades `status` to `MISSING`, sets `exactQuote = null`, and locks `briefFieldValue = "To be confirmed"`.
- **Deliverable Verification:** Verifies every `confirmed` deliverable's `exactQuote`; unverified deliverables are downgraded to `confirmed: false`.
- **Roadblocker & Question Integrity:** Normalizes `questions` (`P1`/`P2`/`P3`) and `roadblockers` (`HIGH`/`MEDIUM`), auto-synthesizing missing unblocking questions if a roadblocker references a non-existent `unblockingQuestionId`, or synthesizing starter questions from `MISSING`/`UNCLEAR` audit items if `questions` is empty.
- **Conditional Project Plan Sync:** Validates `blockedByQuestionId` references and synthesizes starter `READY` / `BLOCKED` tasks if `projectPlan` is empty.
- **Deterministic Vague-Term Scanner:** Runs 7 regex rule families (`DETERMINISTIC_VAGUE_RULES`, capped at 24 terms) to catch unflagged subjective terms (*"ASAP"*, *"quickly"*, *"modern"*, *"make it pop"*, *"simple"*, *"TBD"*, *"etc."*) while ignoring false positives followed by concrete metrics (e.g., *"fast load"*, *"approx. $5,000"*).
- **Brief Field Synchronization:** Syncs `EditableBrief` fields (`timeline`, `budgetOrTier`, `constraintsOrFormats`, `signOffOwner`) against verified `auditItems`.

#### `detectDeterministicDimensionFloor(rawRequest, brief)`
Computes minimum dimension scores using deterministic regex signals and verified brief fields:
- `BUDGET` (floor `65` / `75`): Detects currency symbols/codes (`$`, `€`, `£`, `₹`, `USD`, `EUR`, etc.) and rate patterns (`/hr`, `/month`).
- `TIMELINE` (floor `65` / `75`): Detects durations (`days`, `weeks`, `months`), ISO/slash dates, month names, `Q1–Q4`, and deadline phrases.
- `DELIVERABLES` (floor `65`): Detects quantified deliverables (`3 pages`, `5 reels`, `landing page`, `mobile app`, `pitch deck`, etc.).
- `CONSTRAINTS` (floor `50` / `75`): Detects file extensions (`.fig`, `.mp4`, `.docx`), specs (`4K`, `1080p`, `WCAG`, `GDPR`, `React`, `Next.js`), and revision counts.
- `DONE_CRITERIA` (floor `75`): Cross-checks verified `signOffOwner` against `rawRequest`.

#### `evaluateReadiness(params)` & `calculateReadinessScore(items, roadblockers, hasConfirmedDeliverable)`
Computes the `0–100` readiness score, `readinessLabel`, and full `ReadinessBreakdown`:
- **8-Dimension Commercial Weights:**
  - `SCOPE`: **18%** | `DELIVERABLES`: **18%**
  - `TIMELINE`: **15%** | `BUDGET`: **15%**
  - `CONSTRAINTS`: **12%** | `CLIENT_INPUTS`: **10%**
  - `STYLE_DIRECTION`: **6%** | `DONE_CRITERIA`: **6%**
- **Status Points:** `CONFIRMED` = `100`, `UNCLEAR` = `35`, `MISSING` = `0`. Dimensions where all items are `NOT_APPLICABLE` (common in retainers/advisory) are excluded from `totalApplicableWeight`.
- **Penalties:**
  - `highBlockerPenalty`: `min(15, highBlockers * 5)`
  - `vagueTermPenalty`: `min(6, uncompensatedVagueCount)` (skips vague terms whose corresponding dimension is already `CONFIRMED` to prevent double-jeopardy).
- **Mandatory PM Go/No-Go Gates:**
  - Any unresolved `HIGH` roadblocker caps the score at `74` and blocks `"Ready to Quote"`.
  - Missing `SCOPE`, missing `DELIVERABLES`, or missing both `TIMELINE` & `BUDGET` are recorded in `missingGates` and block `"Ready to Quote"`.
- **Labels:**
  - `>= 75` and `missingGates.length === 0` → `"Ready to Quote"`
  - `>= 40` → `"Needs Clarification"`
  - `< 40` → `"High Risk — Do Not Start"`

---

## 4. Multi-Provider AI Failover Engine

File: [`backend/src/lib/providers.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/lib/providers.ts)

Ensures uninterrupted analysis during rate limits, regional outages, or quota exhaustion.

### Supported Providers (`ProviderId`)
1. `groq` (`openai/gpt-oss-120b`, `llama-3.3-70b-versatile`, `llama-3.1-8b-instant`)
2. `gemini` (`GEMINI_MODELS` list including `gemini-3.8-flash`, `gemini-4-hydrogen`, `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-3.7-flash`, `gemini-2.5-flash`, etc.)
3. `nvidia` (`meta/llama-3.3-70b-instruct`, `qwen/qwen2.5-72b-instruct`)
4. `openrouter` (`openai/gpt-4o`, `openai/gpt-4o-mini`, `meta-llama/llama-3.3-70b-instruct:free`)
5. `huggingface` (`meta-llama/Llama-3.3-70B-Instruct`, `Qwen/Qwen2.5-72B-Instruct`)
6. `mistral` (`mistral-small-latest`, `open-mistral-nemo`)
7. `deepseek` (`deepseek-chat`, `deepseek-reasoner`)
8. `sambanova` (`Meta-Llama-3.3-70B-Instruct`, `Meta-Llama-3.1-8B-Instruct`)

### Key Functions
- `hasAnyConfiguredProvider(): boolean` — Checks single (`*_API_KEY`) and comma-separated multi-key (`*_API_KEYS`) environment variables across all 8 providers.
- `runWithMultiProviderFailover(preference, systemInstruction, rawRequest, options?): Promise<ProviderResult>` — Orders providers by `preference` (`auto` or a specific `ProviderId` or `gemini:<model>`), rotates through all configured keys and models under a **46-second global deadline**, skips keys immediately on billing/auth errors (`isKeyFatalError`: `401`, `402`, `403`, invalid key, insufficient credits), and validates structural completeness (`activeLenses` and `auditItems`).
- `tryGemini(...)` — Calls `@google/genai` with `responseMimeType: 'application/json'`, `responseSchema`, `temperature: 0`, and a 24s timeout.
- `tryOpenAICompatible(...)` — Calls OpenAI-compatible `/v1/chat/completions` endpoints with `response_format: { type: 'json_object' }`, `temperature: 0`, `max_tokens: 4096`, and a 22s timeout.

---

## 5. Backend REST API & Document Pipeline

Entry point: [`backend/src/server.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/server.ts)

| Method & Path | Handler File | Purpose |
| :--- | :--- | :--- |
| `GET /health`, `GET /api/health` | `server.ts` | Health check returning `{ status: 'ok', service: 'briefready-backend' }`. |
| `POST /api/analyze` | `routes/analyze.ts` | Runs single-pass 5-lens audit + zero-assumption guardrails + readiness scoring. |
| `POST /api/chat` | `routes/analyze.ts` | Conversational Review Board assistant with automatic re-analysis triggers. |
| `POST /api/parse-document` | `routes/parseDocument.ts` | Extracts clean text from `.docx`, `.pdf`, `.md`, `.markdown`, `.txt`, `.csv` (max 10 MB). |
| `POST /api/export-document` | `routes/exportDocument.ts` | Exports edited brief content as downloadable `.docx` or `.pdf`. |

### Route Details

#### `POST /api/analyze` ([`backend/src/routes/analyze.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/routes/analyze.ts))
- **Request Body:** `{ rawRequest, domainMode?, customDomainHint?, providerPreference?, sampleId?, forceRefresh? }`
- **Caching:** Computes a SHA-256 `getCacheKey()` over `(domainMode, customDomainHint, providerPreference, rawRequest)` with a **30-minute TTL** and **100-entry** LRU cap (`analysisCache`).
- **System Prompting (`buildSystemInstruction`):** Enforces domain locking (`DOMAIN_HINTS` or custom hint), engagement classification (`FIXED_PROJECT`, `RETAINER_ONGOING`, `HOURLY_ADVISORY`), brief validity detection (`isValidBrief` / `nonBriefReason`), 5 active lenses, 8 audit dimensions, and the 10-point Zero-Assumption Rule.
- **Demo Mode Fallback:** If no AI provider keys are configured, matches `sampleId` or preset text against `DEMO_ANALYSES` in [`backend/src/data/samples.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/data/samples.ts) and still runs `applyZeroAssumptionGuardrails()`.

#### `POST /api/chat` ([`backend/src/routes/analyze.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/routes/analyze.ts))
- **Request Body:** `{ message, rawRequest?, uploadedFiles?, blockerNotes?, pastSessionsContext?, analysis?, history?, providerPreference? }`
- **Behavior:** Uses `CHAT_RESPONSE_SCHEMA` to return `{ reply, shouldReanalyze, reanalyzeMode, model }` where `reanalyzeMode` is `'none'`, `'append'` (new client facts added), or `'full_chat'` (user requested full re-evaluation with chat context).

#### `POST /api/parse-document` ([`backend/src/routes/parseDocument.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/routes/parseDocument.ts))
- Uses `multer.memoryStorage()` (10 MB limit).
- Parses `.docx` via `mammoth.extractRawText`, `.pdf` via `unpdf`'s `extractText(..., { mergePages: true })`, and UTF-8 text files directly. Returns `{ filename, text, charCount }`.

#### `POST /api/export-document` ([`backend/src/routes/exportDocument.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/routes/exportDocument.ts))
- **Request Body:** `{ title?, content, format?: 'docx' | 'pdf' }`
- Builds `.docx` using `docx` (`Document`, `Packer`, `Paragraph`, `TextRun`, `HeadingLevel`) or `.pdf` using `pdfkit` (`A4`, 48pt margins, automatic pagination) and streams binary attachment headers.

---

## 6. AI Structured Output Schemas

File: [`backend/src/lib/schema.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/lib/schema.ts)

Exports `ANALYSIS_RESPONSE_SCHEMA` (using `@google/genai` `Type` and `Schema`), enforcing strict property ordering and required fields across:
- `detectedDomain`, `engagementType`, `isValidBrief`, `nonBriefReason`
- `activeLenses[]` (4 specialist roles + `ROADBLOCKER_FINDER`)
- `auditItems[]` (covering `DIMENSION_ENUM` across `CONFIRMED` | `UNCLEAR` | `MISSING` | `NOT_APPLICABLE`)
- `roadblockers[]` (`HIGH` | `MEDIUM` with `blockedLensIds` and `unblockingQuestionId`)
- `questions[]` (`P1` | `P2` | `P3` with `unlocksPhase`)
- `projectPlan[]` (`READY` | `BLOCKED` with `blockedByQuestionId`)
- `brief` (`projectTitle`, `summary`, `deliverables[]`, `timeline`, `budgetOrTier`, `constraintsOrFormats`, `signOffOwner`)
- `vagueTerms[]` (`phrase`, `reason`, `lensId`)

---

## 7. Frontend Architecture & Core Functions

### API Routing & Proxy
- [`frontend/src/lib/api.ts`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/lib/api.ts): `getApiUrl(path)` routes directly to `http://localhost:4000${path}` in local development and uses relative `/api/...` on deployed hosts.
- [`frontend/src/app/api/[...path]/route.ts`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/app/api/[...path]/route.ts): Next.js catch-all API proxy (`GET`, `POST`, `maxDuration = 60`, 58s upstream timeout) forwarding requests to `process.env.BACKEND_URL`.

### Main Workbench ([`frontend/src/app/page.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/app/page.tsx))
`HomePage` orchestrates the split-pane workspace, authentication state, onboarding, tour, and session persistence:
- `runAnalysis(textToAnalyze, options?)` — Calls `POST /api/analyze`, updates active lenses, calculates readiness, appends assistant summary message, and persists to Firestore/localStorage.
- `handleAnalyze()` — Triggers `runAnalysis` on the current `rawRequest`.
- `handleAppendContext(appendText)` — Appends client updates or chat context, calls `POST /api/chat`, and automatically triggers `runAnalysis` in `append` or `full_chat` mode when `shouldReanalyze` is true.
- `handleFileUploaded(fileMeta, extractedText)` & `handleRemoveUploadedFile(fileId)` — Manages uploaded `.docx`/`.pdf`/`.md`/`.csv` files and appends extracted text into the active brief.
- `handleNewAudit()`, `handleSelectHistory(item)`, `handleRenameHistory(id, newTitle)`, `handleDeleteHistory(id)` — Full session lifecycle management.
- `handleJumpToQuestion(questionId)` — Switches to the Client Questions tab and scrolls/highlights the target question.
- `handleSaveBlockerNote(blockerTitle, note)` — Marks roadblockers as intentional with user rationale (persisted in session & passed to AI chat).
- `handleBriefChange(updated)` — Updates `EditableBrief` inline and syncs session state.

### Review Board & Interactive Components
| Component | File | Key Exports & Capabilities |
| :--- | :--- | :--- |
| **Role Lens Bar** | [`RoleLensBar.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/RoleLensBar.tsx) | `getLensIcon()`, `RoleFilterPills`, `TeamProfileToggles` — Toggle virtual team members and filter findings by specialist lens. |
| **Roadblocker Radar** | [`RoadblockerRadar.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/RoadblockerRadar.tsx) | `RoadblockerRadar` — Collapsible critical-path alert panel with `HIGH`/`MED`/`INTENTIONAL` badges, inline note editor, and 1-click jump to unblocking questions. |
| **Scope Audit Tab** | [`ScopeAuditTab.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/ScopeAuditTab.tsx) | `ScopeAuditTab` — Displays 8-dimension findings, status badges, verbatim quote cards (click to highlight in `SourceViewer`), and roadblock impact. |
| **Project Plan Tab** | [`ProjectPlanTab.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/ProjectPlanTab.tsx) | `ProjectPlanTab` — Splits tasks into **Ready-to-Start** (`READY`) and **Clarification-Gated** (`[BLOCKED]`) with jump-to-question links. |
| **Client Questions Tab** | [`ClientQuestionsTab.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/ClientQuestionsTab.tsx) | `ClientQuestionsTab` — Prioritized `P1`/`P2`/`P3` questions with **Formal Email** and **Chat / WhatsApp** tone toggle + 1-click clipboard copy. |
| **Editable Brief Tab** | [`EditableBriefTab.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/EditableBriefTab.tsx) | `EditableBriefTab` — `toggleDeliverable()`, `addDeliverable()`, `updateField()`, Email & Fields view modes, and Markdown/Email copy. |
| **Source Viewer** | [`SourceViewer.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/SourceViewer.tsx) | `SourceViewer`, `findQuoteSpan()`, `renderInlineMarkdown()`, `escapeRegExp()` — Evidence mode (highlights vague buzzwords in amber and selected audit quotes), Edit mode, file upload, and integrated Chat Composer. |
| **App Drawer** | [`AppDrawer.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/AppDrawer.tsx) | `AppDrawer`, `AuditHistoryItem`, `ProviderPreference` — Collapsible left rail for session history, New Audit, Settings (domain preset, custom vertical hint, AI provider/model selector), and Firebase Auth. |
| **Onboarding & Tour** | [`OnboardingFlow.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/OnboardingFlow.tsx), [`SpotlightTour.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/SpotlightTour.tsx) | `OnboardingFlow` (Google/Email auth + vertical selection) and `SpotlightTour` (`WORKSPACE_TOUR_STEPS`, `ANALYSIS_TOUR_STEPS`). |
| **Brand & Icons** | [`BriefReadyLogo.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/BriefReadyLogo.tsx), [`FigmaIcon.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/FigmaIcon.tsx) | `BriefReadyLogo`, `BriefReadyMark`, `FigmaIcon` (22 Figma-sourced SVG icons via CSS `mask-image`). |

---

## 8. Rich Document Editor & Utilities

Files:
- [`frontend/src/components/editor/ZoomedDocumentEditor.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/editor/ZoomedDocumentEditor.tsx)
- [`frontend/src/components/editor/editorUtils.tsx`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/components/editor/editorUtils.tsx)

`ZoomedDocumentEditor` provides a full-page, Google Docs-style editing experience with live outline navigation, horizontal/vertical rulers, page-wise pagination, Find & Replace, text/highlight color pickers, keyboard shortcuts, and `.docx`/`.pdf` export via `POST /api/export-document`.

### Exported Editor Utility Functions (`editorUtils.tsx`)
- `parseDocumentHeadings(text)` — Extracts Markdown headings (`#`–`###`) for the live document outline.
- `paginateDocumentLines(...)` — Splits document lines into paginated `PaginatedPage[]` blocks based on page height and line metrics.
- `computeWrapSelectionEdit(...)` — Wraps/unwraps selections with inline Markdown markers (`**`, `*`, `~~`, `` ` ``).
- `computePrefixLinesEdit(...)` — Toggles block prefixes (`# `, `## `, `- `, `1. `, `> `) across selected lines.
- `computeIndentEdit(...)` — Indents/outdents selected lines.
- `computeClearFormattingEdit(...)` — Strips inline and block Markdown formatting from the selection.
- `computeSmartEnterEdit(...)` — Continues bulleted/numbered lists or exits empty list items on `Enter`.
- `renderPreviewInline(text, light)` — Renders inline Markdown tokens (bold, italic, code, links, highlights) as React nodes.
- `markdownToEditorHtml(markdown)` & `editorHtmlToMarkdown(root)` — Bidirectional lossless conversion between Markdown and `contentEditable` HTML.

---

## 9. Firebase Auth, Firestore Persistence & Security

### Firebase Initialization ([`frontend/src/lib/firebase.ts`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/lib/firebase.ts))
- `getFirebaseApp()` — Singleton `FirebaseApp` initializer.
- `getFirebaseAuth()` & `googleProvider` — Firebase Authentication (Google OAuth + Email/Password).
- `getFirebaseDb()` — Cloud Firestore with `experimentalAutoDetectLongPolling: true`.
- `initFirebaseAnalytics()` — Browser-only Firebase Analytics initializer.

### Session & Draft Persistence ([`frontend/src/lib/sessions.ts`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/lib/sessions.ts))
- `saveActiveDraftCache(uid, draft)`, `loadActiveDraftCache(uid)`, `clearActiveDraftCache(uid)` — Instant `localStorage` draft recovery so work is never lost on refresh.
- `saveUserProfile(profile)` — Persists user preferences (`domainMode`, `customDomainHint`) to `users/{uid}`.
- `loadUserSessions(uid)` — Loads the 25 most recent sessions ordered by `updatedAt` from Firestore with automatic `localStorage` fallback (`readLocalSessions` / `writeLocalSessions`).
- `loadSessionMessages(uid, sessionId)` — Loads up to 100 chat messages from `users/{uid}/sessions/{sessionId}/messages`.
- `saveUserSession(uid, session)` — Atomically commits the session document, `messages` subcollection, and `files` subcollection via `writeBatch` (after stripping `undefined` fields with `stripUndefined`).
- `renameUserSession(uid, sessionId, newTitle)` & `deleteUserSession(uid, sessionId)` — Updates/deletes both `localStorage` cache and Firestore.

### Owner-Only Security Rules ([`firestore.rules`](file:///Users/kiranlalk/Desktop/BriefReady/firestore.rules))
Enforces strict `request.auth != null && request.auth.uid == userId` across `users/{userId}`, `sessions/{sessionId}`, `messages/{messageId}`, and `files/{fileId}`.

---

## 10. Complete Data Models & Type Reference

Defined in [`backend/src/types/brief.ts`](file:///Users/kiranlalk/Desktop/BriefReady/backend/src/types/brief.ts) and [`frontend/src/types/brief.ts`](file:///Users/kiranlalk/Desktop/BriefReady/frontend/src/types/brief.ts):

- **Enums / Union Types:**
  - `DomainPreset`: `'AUTO' | 'SOFTWARE_WEB' | 'VIDEO_PRODUCTION' | 'GRAPHIC_BRAND' | 'COPYWRITING_MARKETING' | 'ARCHITECTURE_EVENTS'`
  - `AuditDimension`: `'DELIVERABLES' | 'SCOPE' | 'CLIENT_INPUTS' | 'STYLE_DIRECTION' | 'TIMELINE' | 'BUDGET' | 'CONSTRAINTS' | 'DONE_CRITERIA'`
  - `EngagementType`: `'FIXED_PROJECT' | 'RETAINER_ONGOING' | 'HOURLY_ADVISORY'`
  - `AuditStatus`: `'CONFIRMED' | 'UNCLEAR' | 'MISSING' | 'NOT_APPLICABLE'`
  - `QuestionPriority`: `'P1' | 'P2' | 'P3'`
- **Core Interfaces:**
  - `DynamicRoleLens`, `PerspectiveAuditItem`, `RoadblockerAlert`, `ClientQuestion`, `ProjectTask`, `DeliverableItem`, `EditableBrief`, `VagueTermHighlight`, `ReadinessDimensionBreakdown`, `ReadinessBreakdown`, `AnalysisResponse`, `UploadedFileMeta`, `SessionMessage`
- **Helper:** `getLensById(lenses, lensId)` in `frontend/src/types/brief.ts`.

---

## 11. Quick Start, Environment Variables & Scripts

### Monorepo Scripts ([`package.json`](file:///Users/kiranlalk/Desktop/BriefReady/package.json))
```bash
npm run dev:backend    # Starts Express API on http://localhost:4000
npm run dev:frontend   # Starts Next.js UI on http://localhost:3000
npm run build          # Compiles backend TypeScript + builds Next.js production bundle
```

### Key Environment Variables
- **Backend (`backend/.env`):** `PORT` (default `4000`), `CORS_ORIGIN` (default `http://localhost:3000`), and any combination of `GEMINI_API_KEY` / `GEMINI_API_KEYS`, `GROQ_API_KEY`, `SAMBANOVA_API_KEY`, `NVIDIA_API_KEY`, `OPENROUTER_API_KEY`, `HUGGINGFACE_API_KEY`, `MISTRAL_API_KEY`, `DEEPSEEK_API_KEY` (plus optional `*_MODEL` overrides).
- **Frontend (`frontend/.env.local`):** `BACKEND_URL` (for production API proxy), `NEXT_PUBLIC_FIRESTORE_DATABASE_ID` (default `'default'`).
