# HackSphere '26 — two rounds, two agent systems

COMBITS HackSphere 2026, team AXIONS. Round 1: **7th of 20+, 88.5/100**.
Round 2: **10th of 12 finalists** with Apna Kiryana.

## Round 1 (4 Dec) — Flood Relief agent
- **Design law: the model only reads; code plans, counts and validates.** One
  LLM call per message returns JSON facts; conflict resolution and an 8-check
  self-check run in deterministic code.
- Verified demo numbers: 112 families, Rs 974,800, 8,955 tokens.
- Token-efficiency experiments REJECTED with evidence: a smaller model used
  MORE tokens and garbled Roman Urdu; a terser prompt missed a road closure.
  **Correctness outranks token rank.**

## Round 2 (5 Dec) — Apna Kiryana
WhatsApp kiryana/wholesale ordering: text, voice-note and handwritten-photo
orders, live stock, customer memory, credit guardrails, an owner decision
queue. 47/47 tests.
- Vision-model lesson: the first vision model 404'd on the live key; the
  fallback worked. Reasoning models need max-tokens ~1500 or answers truncate.
- Renamed to Apna Kiryana; the WhatsApp webhook project was deliberately left
  untouched — **renaming a webhook project breaks the webhook.**
- 6 Dec: counter-billing mode added (barcode scan, same stock/ledger, 63/63 tests).
- Lesson kept generic: any token pasted into chat gets rotated, immediately.
