# BriefReady

**Evidence-Grounded Scope Verification & Multi-Perspective AI Project Planner**

BriefReady helps freelancers, independent consultants, and small digital agencies turn unstructured client inquiries (from WhatsApp, Slack, or email) into an auditable project brief, a 5-perspective risk audit, a conditional AI project plan, and prioritized client questions—**without ever presenting assumptions as facts.**

---

## Why BriefReady?

Standard AI brief generators silently invent missing project details—turning *"Build a modern website quickly"* into a 5-page site due in two weeks. BriefReady enforces a strict **Zero-Assumption Rule**:

1. **Citation-Grounded Extraction:** Nothing enters the confirmed brief unless backed by an exact verbatim substring from the client's original message.
2. **Explicit Uncertainty:** Vague terms (`"modern"`, `"simple"`, `"ASAP"`, `"quickly"`) are flagged as `Unclear`, and missing decisions are locked in the brief as **`To be confirmed`**.
3. **Multi-Perspective Blind-Spot Detection:** Solo builders often miss risks outside their core discipline. BriefReady audits every request simultaneously through five specialized team lenses.

---

## Key Features

### 1. Split-Screen Evidence-to-Brief Workbench
* **Interactive Source Evidence Viewer (Left Pane):** Displays the exact pasted client request alongside the review. Clicking any `Confirmed` or `Unclear` finding scrolls to and highlights the cited phrase in the source text, while vague buzzwords show inline risk tooltips.
* **Built-In Sample Presets:** Load one of three realistic benchmark requests (*Vague Chat Message*, *Partial Client Email*, *Detailed Spec*) to test the end-to-end workflow in seconds.

### 2. Seven-Dimension Scope Audit
Every request is evaluated against seven mandatory commercial and technical dimensions:
* **Deliverables & Page/Screen Scope**
* **Functional Features**
* **Content & Asset Ownership**
* **Design & UX Direction**
* **Timeline & Milestones**
* **Technical Constraints**
* **Definition of Done & Handoff**

### 3. Five-Perspective Virtual Review Board
Filter findings, tasks, and questions across five specialized roles:
* **UI/UX Designer:** Audits page inventory, user flows, responsiveness, brand assets, and copy/image ownership.
* **Frontend Developer:** Audits interactive states, animations, accessibility, device targets, and static vs. dynamic rendering.
* **Backend Developer:** Audits authentication, databases, third-party APIs, form handling, hosting, and security.
* **Project Manager:** Audits hard deadlines, milestone gates, revision rounds, budget boundaries, and sign-off authority.
* **Problem Solver & Roadblocker Finder:** Surfaces critical-path bottlenecks and scope-creep multipliers that will stall work if left unresolved.

### 4. Conditional AI Project Plan
Instead of guessing a schedule from incomplete data, BriefReady splits the Work Breakdown Structure (WBS) into:
* **Ready-to-Start Tasks:** Derived strictly from `Confirmed` requirements.
* **Clarification-Gated Tasks:** Tagged with **`[BLOCKED — Needs Question #X]`** until the client answers the prerequisite question.

### 5. Inline Editable Brief, Deliverables Checklist & Smart Export
* **Edit-in-Place:** Modify any brief field inline and toggle deliverables in an interactive checklist.
* **Deterministic Scope Readiness Score:** A weighted `0 to 100%` clarity gauge reflecting how safe it is to quote or start work.
* **Tone-Selectable Question Export:** Copy prioritized client questions (`P1 Blocker`, `P2 Core`, `P3 Polish`) formatted for **Formal Email** or **Chat / WhatsApp**, showing which project phase each answer unlocks.

---

## Architecture & Anti-Hallucination Guardrails

BriefReady pairs structured LLM decoding with deterministic server-side verification:

1. **Structured JSON Schema (`@google/genai`):** A server-side Next.js Route Handler (`/api/analyze`) uses constrained JSON Schema decoding with property ordering so Gemini extracts `exactQuote` *before* classifying status as `CONFIRMED` or `UNCLEAR`.
2. **Programmatic Substring Check:** Before returning results to the UI, the server validates `rawRequest.toLowerCase().includes(exactQuote.toLowerCase())`. Any non-verbatim citation is automatically downgraded to `MISSING` (`To be confirmed`).
3. **Stateless Privacy-by-Design:** Pasted client requests are processed transiently in memory and kept in local browser session state—no database stores confidential client communications.

---

## Tech Stack

* **Framework:** Next.js (App Router), React, TypeScript
* **Styling & UI:** Tailwind CSS, Lucide Icons
* **AI SDK & Models:** Official `@google/genai` SDK using `gemini-3.8-flash` (low-latency structured audit) and `gemini-4-hydrogen` (multi-step conditional planning)

---

## Project Structure

```text
briefready/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── analyze/
│   │   │       └── route.ts        # Server-side Gemini structured extraction endpoint
│   │   ├── globals.css             # Tailwind CSS styles
│   │   ├── layout.tsx              # Root layout & metadata
│   │   └── page.tsx                # Split-screen workbench UI
│   ├── components/
│   │   ├── SourceViewer.tsx        # Left-pane verbatim text & quote highlighter
│   │   ├── ScopeAuditTab.tsx       # 7-dimension & 5-perspective audit view
│   │   ├── EditableBriefTab.tsx    # Inline brief editor & deliverables checklist
│   │   ├── ProjectPlanTab.tsx      # Conditional WBS with [BLOCKED] phase gates
│   │   └── ClientQuestionsTab.tsx  # Prioritized questions & Email/Chat copy export
│   ├── lib/
│   │   ├── guardrails.ts           # Substring quote verifier & readiness score calculator
│   │   └── schema.ts               # @google/genai JSON response schema
│   ├── data/
│   │   └── samples.ts              # Curated sample client inquiries
│   └── types/
│       └── brief.ts                # Core TypeScript interfaces
├── DISCLOSURES.md                  # Tool, library & AI usage disclosures
├── .env.example                    # Environment variable template
└── package.json