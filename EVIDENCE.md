> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Corpus Poisoning Filter (filtro-corpus) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

Filters a training or RAG corpus for poisoning: near-duplicate clusters, triggers shared across many documents, and per-document attack signals. It quarantines the clear cases, flags the rest for review, and never deletes.

## 2. The honest thesis

Data poisoning is named explicitly in the EU AI Act. A single poisoned document is hard to see; the signal is in the pattern across the corpus — the same trigger seeded into many documents, suspicious near-duplicates. This measures those patterns and quarantines on evidence, leaving ambiguous cases for a human.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (poisoned corpus), reproduced & pinned | **7 cases** | Pinned as permanent regressions. |
| Documents deleted | **0** | By design: quarantine + flag only; a human decides. |
| Test suite | **27/27 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where filtro-corpus maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against data poisoning, model poisoning (both named in EU AI Act Art. 15) — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | LLM04 Data and Model Poisoning, LLM03 Supply Chain. |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | Poison Training Data, ML Supply Chain Compromise. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- Statistical signals: it quarantines clear poisoning and flags ambiguous documents rather than guessing; it does not claim to catch a single, perfectly disguised poisoned document with no corpus-level signal.
- It never deletes; the final call on flagged documents is human.

## 6. How the numbers were produced

The full test suite — **27/27 passing, with 7 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
