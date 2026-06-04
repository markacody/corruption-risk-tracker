# Executive Branch Conflict-of-Interest Radar — Product Specification

| | |
|---|---|
| **Document** | Product Specification |
| **Version** | 1.0 |
| **Status** | Draft |
| **Last updated** | 2026-06-04 |
| **Project type** | Course / academic project |

---

## 1. Overview

The **Conflict-of-Interest Radar** is an evidence-grounded agentic oversight
system that prioritizes executive-branch conflict-of-interest risks for human
investigators. It ingests public data, links **officials → assets → agencies →
decisions → beneficiaries**, and produces **risk memos** — not accusations.

The system is deliberately framed as a *triage engine*: it surfaces and ranks
risk indicators that warrant human review, always with citations, confidence
levels, and an explicit list of missing evidence. It never asserts that
corruption occurred.

This specification defines the product as a whole, then scopes an MVP
(see [§6 Scope](#6-scope)) to a single defensible slice: **detecting potential
conflicts between senior executive-branch financial disclosures and federal
contract awards.** Broader signals (suspicious timing, market-event analysis,
continuous monitoring) are documented as the post-MVP roadmap.

The project is technically rich by design — it combines document extraction,
entity resolution, graph analysis, time-series event studies, legal-rule checks,
and evidence-grounded report generation — which distinguishes it from a basic
CRUD application.

---

## 2. Problem statement

Conflicts of interest in the executive branch are hard to detect because the
relevant evidence is **public but fragmented**. An official's assets appear in
OGE financial disclosures; the awards that might benefit those assets appear in
USAspending; the corporate identities linking them appear in SEC EDGAR; and the
timing that makes a pattern suspicious is spread across the Federal Register,
disclosure dates, and market data.

No single source answers the question *"did an official hold assets in companies
affected by actions taken by their agency, or by contractors their agency
funded?"* Answering it requires resolving entities across datasets that use
different names, identifiers, and formats, then reasoning over the resulting
links and timing. Manual investigation does not scale to the volume of officials,
disclosures, and awards involved.

---

## 3. Goals and non-goals

### 3.1 Goals

1. Ingest public disclosure and award data into a normalized model.
2. Resolve entities (people, companies, agencies) across sources with confidence.
3. Link officials' disclosed interests to federal award recipients via a graph.
4. Apply a rule-based + statistical risk score to candidate conflicts.
5. Generate evidence-backed risk memos with citations, confidence, and
   explicitly-listed missing evidence.
6. Keep a human in the loop to approve, reject, or annotate every finding.
7. Demonstrate entity resolution, graph analysis, and explainable reasoning
   suitable for academic evaluation.

### 3.2 Non-goals

- **Making accusations.** Output is "risk indicator / requires review," never
  "corruption occurred."
- **Real-time / continuous monitoring** of new disclosures and actions (roadmap).
- **Market-event / abnormal-return analysis** (roadmap stretch goal).
- **Coverage of all signal types.** The MVP covers disclosure-vs-award conflicts
  only; suspicious-timing and other signals are roadmap.
- **Legal conclusions.** The system flags risk; it does not adjudicate law.

---

## 4. Target users and personas

| Persona | Description | Primary need |
|---|---|---|
| **Investigator / journalist** (primary) | Oversight professional triaging where to spend limited investigative time. | A ranked, evidence-backed queue of conflicts worth reviewing. |
| **Ethics / compliance analyst** | Reviews disclosures against agency actions. | Systematic linkage of disclosed interests to agency-connected awards. |
| **Evaluator / instructor** | Assesses the project for technique and rigor. | Clear evidence of entity resolution, graph analysis, and explainability. |

---

## 5. User stories

- As an investigator, I can see a ranked list of potential conflicts so I can
  triage where to focus.
- As an investigator, I can open a finding and see the underlying evidence
  (which disclosure, which award, which entity link, which dates) with source
  citations, so I can trust and verify it.
- As an analyst, I can see the confidence level and the *missing* evidence for
  each finding, so I understand its limits.
- As a reviewer, I can approve, reject, or annotate a finding, so human judgment
  governs the output.
- As an evaluator, I can inspect the entity-resolution decisions and the
  conflict graph, so I can assess the techniques used.

---

## 6. Scope

### 6.1 MVP

**Detect potential conflicts between senior executive-branch financial
disclosures and federal contract awards.**

- **Inputs:** OGE public financial disclosures; USAspending award data; a
  company/ticker/entity resolver.
- **Pipeline:** ingest → extract → normalize → link → score → explain → human
  review.
- **Output:** a reviewable list of officials, their disclosed entities, matching
  award recipients, relevant dates and amounts, and a risk score — plus a
  generated memo per match with citations, confidence, and missing-evidence
  notes.

### 6.2 Explicitly deferred (roadmap)

Suspicious-timing detection (disclosure/transaction/action date analysis),
market-event abnormal-return analysis, and a continuously-running watchlist
agent. See [§9](#9-post-mvp-roadmap).

---

## 7. Functional requirements

### FR-1 — Ingestion
- FR-1.1 Ingest OGE public financial disclosures (PDF / structured forms).
- FR-1.2 Ingest USAspending award data via its API.
- FR-1.3 Record the source, retrieval date, and a citation handle for every
  ingested item.

### FR-2 — Extraction
- FR-2.1 Extract structured fields (names, dates, asset ranges, company names,
  tickers, agencies, award IDs); use OCR only when a source is not
  machine-readable.

### FR-3 — Normalization & entity resolution
- FR-3.1 Map company names → tickers / CIKs / UEIs.
- FR-3.2 Map agencies → bureau identifiers.
- FR-3.3 Map people → official roles.
- FR-3.4 Map assets → industries.
- FR-3.5 Resolve entities across sources with fuzzy matching and a confidence
  score; persist the evidence behind each resolution.

### FR-4 — Linking (graph)
- FR-4.1 Build a graph linking officials, disclosed assets/companies, industries,
  agencies, actions, and award beneficiaries.
- FR-4.2 Support shortest-path / connection discovery between an official and an
  award recipient.

### FR-5 — Risk scoring
- FR-5.1 Encode a first-pass rules engine (see [§10.3](#103-rule-engine-first-pass)).
- FR-5.2 Combine rule hits into a calibrated risk score with a low/medium/high
  band.

### FR-6 — Explanation / memos
- FR-6.1 Generate a memo per candidate conflict containing: the pattern,
  supporting evidence (A, B, C), missing evidence (X), confidence level, and
  source citations.
- FR-6.2 Use neutral framing ("risk indicator," "requires review") — never
  assert wrongdoing.

### FR-7 — Human review
- FR-7.1 Present findings ranked by risk score.
- FR-7.2 Allow approve / reject / annotate, and persist the decision.

---

## 8. Non-functional requirements

- **NFR-1 Defensible framing:** all output is risk-triage language with
  citations and confidence; no accusatory claims. (Hard requirement.)
- **NFR-2 Evidence integrity:** every claim traces to a cited public source and
  retrieval date; no unsourced assertions.
- **NFR-3 Explainability:** every score and link is inspectable down to its
  inputs.
- **NFR-4 Reproducibility:** runs are deterministic given the same inputs and
  thresholds; LLM calls (used for extraction/explanation) are cached.
- **NFR-5 Data provenance:** raw source documents are retained and addressable
  for audit.
- **NFR-6 Cost control:** LLM usage is bounded to extraction-where-needed and
  memo generation, not whole-corpus reasoning.

---

## 9. Post-MVP roadmap

1. **Suspicious-timing detector** — compare disclosure, transaction, and agency
   action dates; flag trades before announcements, sales after nomination,
   awards after appointment, late/amended disclosures.
2. **Market-event analysis (stretch)** — abnormal-return / event-study analysis
   around agency actions affecting public companies (1/3/5/10-day windows,
   sector-benchmark z-scores).
3. **Self-dealing watchlist agent** — continuously monitor new disclosures,
   Federal Register actions, and awards; emit memos on new patterns.
4. **Additional sources** — Federal Register, SEC EDGAR, Lobbying Disclosure Act,
   FEC / OpenSecrets, SAM.gov / FPDS, CourtListener.

---

## 10. System architecture

### 10.1 Pipeline

```text
  Public sources
  (OGE PDFs, USAspending API, entity refs)
        │
        ▼
  ┌───────────┐   ┌───────────┐   ┌────────────┐   ┌────────┐
  │  Ingest   │──►│  Extract  │──►│ Normalize  │──►│  Link  │
  └───────────┘   └───────────┘   │ + resolve  │   │ (graph)│
                                  └────────────┘   └────────┘
                                                       │
                                            ┌──────────┴──────────┐
                                            ▼                     ▼
                                       ┌─────────┐          ┌──────────┐
                                       │  Score  │────────► │ Explain  │
                                       │ (rules+ │          │ (memos)  │
                                       │  stats) │          └──────────┘
                                       └─────────┘                │
                                                                  ▼
                                                          ┌───────────────┐
                                                          │ Human review  │
                                                          │ approve/reject│
                                                          └───────────────┘
```

### 10.2 Components

- **Ingest** — fetch/parse OGE disclosures and USAspending awards; retain raw
  docs + provenance.
- **Extract** — structured-field extraction; OCR fallback; LLM-assisted where
  parsing is unreliable.
- **Normalize + resolve** — canonicalize companies, agencies, people, assets;
  cross-source entity resolution with confidence.
- **Link** — graph model of officials, interests, agencies, and beneficiaries.
- **Score** — rules engine + statistical signals → banded risk score.
- **Explain** — evidence-grounded memo generation with citations.
- **Human review** — ranked queue with approve/reject/annotate.

### 10.3 Rule engine (first pass)

```text
- Covered official has a disclosed asset, income source, board role,
  spouse asset, or liability.
- An agency action plausibly affects that asset / company / industry.
- The action occurs within N days before/after a financial transaction.
- A contract/grant recipient is linked to the official's former employer,
  client, donor, family interest, or disclosed entity.
- A transaction report appears late relative to required timing.
- A recusal / ethics agreement names an entity that later agency action involves.
- A similar action is rare versus baseline agency behavior.
```

### 10.4 Knowledge graph (MVP subset)

- **Nodes:** `Official`, `Asset/Company`, `Industry`, `Agency`, `Award`,
  `Beneficiary`, `SourceDocument`.
- **Edges:** `discloses`, `belongs_to_industry`, `awarded_by`, `received_by`,
  `linked_to` (with confidence), `cited_in`.

---

## 11. Success metrics

- **M-1 Functional:** end-to-end run links real OGE disclosures to USAspending
  awards and produces ranked, cited memos.
- **M-2 Quality:** on a hand-checked sample, candidate-conflict precision meets
  an agreed target; entity-resolution accuracy is measured.
- **M-3 Explainability:** 100% of findings carry evidence, confidence, missing
  evidence, and citations.
- **M-4 Framing compliance:** no output asserts wrongdoing (reviewed sample).
- **M-5 Deliverable:** working demo + write-up.

---

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Defamation / accusatory framing | Serious real-world + ethical harm | Hard "risk indicator" framing (NFR-1); neutral-language review; missing-evidence always shown. |
| Entity resolution errors | False links → false findings | High-precision deterministic matching first; confidence scores; human review gate. |
| Messy OGE PDFs | Extraction unreliable | Prefer structured fields; OCR only as fallback; LLM-assisted extraction with caching; manual spot-checks. |
| API limits / data volume | Stalls ingestion | Cache aggressively; scope to a defined set of officials/awards for the MVP. |
| Scope creep into timing/market signals | Misses deliverable | Hard scope freeze at disclosure-vs-award; everything else roadmap. |
| Over-reliance on LLM | Cost, hallucinated evidence | Bound LLM to extraction/memo; every claim must cite a source; cache results. |

---

## 13. Open questions

- Which set of officials / award window defines the MVP corpus?
- Graph store: dedicated graph DB vs. relational adjacency model?
- Which company/entity resolver (ticker/CIK/UEI) source(s) to standardize on?
- Evaluation: how is the hand-checked ground-truth sample built?
- LLM/provider choice for extraction and memo generation.
