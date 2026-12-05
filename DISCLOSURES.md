# Disclosures

## Frameworks & Libraries
- **Next.js (App Router), React, TypeScript** — Application framework and type safety.
- **Tailwind CSS** — Utility-first styling.
- **Lucide React** — Minimalistic vector icons.
- **@google/genai** — Official Google Gen AI SDK for structured JSON output.

## AI Usage & Guardrails
- **Single-Pass Structured Extraction:** `/api/analyze` executes a single structured-output call to Gemini (`gemini-3.8-flash` by default, configurable via `GEMINI_MODEL`) to evaluate all 7 scope dimensions and 5 Virtual Review Board perspectives simultaneously.
- **Zero-Assumption Verification:** All `exactQuote` citations returned by Gemini are verified deterministically on the server via `rawRequest.toLowerCase().includes(exactQuote.toLowerCase())`. Any non-verbatim citation is automatically downgraded to `MISSING` (`To be confirmed`).
- **Stateless Processing:** Pasted client requests are processed transiently in memory and held in browser session state without persistent database storage.
