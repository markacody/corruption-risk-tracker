# Conflict-of-Interest Radar — Workplan

| | |
|---|---|
| **Spec** | [../spec.md](../spec.md) |
| **Scope** | MVP: link senior executive-branch financial disclosures to federal contract awards; produce ranked, cited risk memos |
| **Sequencing** | Dependency-ordered phases (no fixed dates) |

---

## 1. Goal

Ship a working, demoable conflict-of-interest triage engine: ingest OGE
disclosures + USAspending awards, resolve entities, link them in a graph, score
candidate conflicts, and generate evidence-backed memos with human review.

---

## 2. Phase sequence

Phases are ordered by start/finish dependency. Each phase lists its **entry
dependency** and **exit criterion**. Later phases must not start until their
dependencies' exit criteria are met.

```text
P0 Design ─► P1 Ingestion ─► P2 Extraction ─► P3 Normalize+Resolve ─► P4 Linking
                                                                          │
                                          P7 Review ◄─ P6 Memos ◄─ P5 Scoring
                                                                          │
                                                              P8 Eval & Write-up
```

---

### P0 — Design (entry: none)

**Deliverable:** `docs/design.md` — product functionality + tech stack, signed
off before implementation.

- [ ] Define MVP corpus precisely: which officials, which award window/agencies.
- [ ] Detail product functionality: the seven pipeline stages, the memo format,
      the review workflow, and the ranked-queue UX.
- [ ] Decide tech stack: language/runtime, graph store (graph DB vs. relational
      adjacency), extraction/OCR tooling, entity-resolution libraries, LLM
      provider, persistence, and how the deliverable is surfaced (CLI / notebook
      / minimal web).
- [ ] Resolve spec §13 open questions (corpus, graph store, entity resolver,
      eval ground truth, LLM choice).
- [ ] Define the data/provenance schema and citation handle format.

**Exit:** `docs/design.md` approved; stack and corpus fixed.

---

### P1 — Ingestion (entry: P0)

**Deliverable:** raw OGE disclosures + USAspending awards fetched, stored, and
provenance-tagged.

- [ ] Project scaffold per chosen stack; secrets/data excluded from VCS.
- [ ] OGE disclosure fetcher/loader for the MVP corpus.
- [ ] USAspending award client for the chosen window/agencies.
- [ ] Provenance store: source, retrieval date, citation handle, raw-doc
      retention (FR-1.3, NFR-5).

**Exit:** corpus ingested and re-loadable with provenance intact.

---

### P2 — Extraction (entry: P1)

**Deliverable:** structured fields extracted from ingested documents.

- [ ] Structured-field parsers (names, dates, asset ranges, companies, tickers,
      agencies, award IDs).
- [ ] OCR fallback only for non-machine-readable sources.
- [ ] LLM-assisted extraction where parsing is unreliable; cache responses.
- [ ] Extraction QA on a sample.

**Exit:** disclosures + awards represented as structured records.

---

### P3 — Normalize & resolve (entry: P2)

**Deliverable:** canonical entities resolved across sources with confidence.

- [ ] Canonicalizers: company → ticker/CIK/UEI; agency → bureau ID; person →
      role; asset → industry.
- [ ] Cross-source entity resolution (fuzzy company/person matching) with
      confidence scores and persisted evidence.
- [ ] Resolution QA on a labeled sample.

**Exit:** a clean canonical entity set with resolution confidence + evidence.

> Highest-risk phase alongside P5. Bad resolution → false links downstream.

---

### P4 — Linking / graph (entry: P3)

**Deliverable:** the conflict graph.

- [ ] Build graph: officials, assets/companies, industries, agencies, awards,
      beneficiaries, source docs.
- [ ] Connection / shortest-path discovery between officials and award
      recipients.
- [ ] Graph QA / sanity queries.

**Exit:** queryable graph linking disclosed interests to award beneficiaries.

---

### P5 — Risk scoring (entry: P4)

**Deliverable:** candidate conflicts scored and banded.

- [ ] Implement the first-pass rules engine (spec §10.3).
- [ ] Combine rule hits + statistical signals into a banded (low/med/high) score.
- [ ] Calibrate thresholds against the eval sample.

**Exit:** candidate conflicts produced with inspectable, banded scores.

---

### P6 — Explanation / memos (entry: P5)

**Deliverable:** evidence-grounded memo per candidate conflict.

- [ ] Memo generator: pattern, supporting evidence, missing evidence, confidence,
      citations.
- [ ] Enforce neutral "risk indicator / requires review" framing (NFR-1).
- [ ] Cache LLM memo generation; verify every claim carries a citation.

**Exit:** each candidate conflict has a cited, neutrally-framed memo.

---

### P7 — Human review (entry: P6)

**Deliverable:** reviewable ranked queue.

- [ ] Ranked findings surface (per chosen UI from P0).
- [ ] Approve / reject / annotate, persisted.
- [ ] Drill-down from finding → evidence → source citation.

**Exit:** a human can triage, inspect, and record decisions end to end.

---

### P8 — Evaluation & write-up (entry: P7; can begin partially after P5)

**Deliverable:** measured quality + academic write-up.

- [ ] Build hand-checked ground-truth sample.
- [ ] Measure candidate-conflict precision (M-2) and entity-resolution accuracy.
- [ ] Framing-compliance review of generated memos (M-4).
- [ ] End-to-end demo run.
- [ ] Write-up: techniques (extraction, entity resolution, graph analysis,
      rules+stats scoring, explainable memos), architecture, results,
      limitations, roadmap.

**Exit:** working end-to-end demo + metrics + write-up.

---

## 3. Critical path & dependencies

```text
P0 ─► P1 ─► P2 ─► P3 ─► P4 ─► P5 ─► P6 ─► P7 ─► P8
                   ▲                          (P8 eval can start
            riskiest (resolution)              once P5 scores exist)
```

- **P3 (resolution)** and **P5 (scoring)** are the riskiest, highest-value
  phases; protect them by finishing upstream phases cleanly.
- **P8 evaluation** can begin building ground truth in parallel once P5 produces
  scored candidates, but its final numbers require P7.

---

## 4. Definition of done

- End-to-end: ingest → extract → normalize/resolve → link → score → memo →
  review runs on the defined MVP corpus.
- Every finding carries evidence, missing evidence, confidence, and source
  citations (NFR-2/3, M-3).
- No output asserts wrongdoing (M-4).
- Precision / resolution accuracy measured on a ground-truth sample (M-2).
- `docs/design.md` exists and matches what was built; write-up + demo ready.
