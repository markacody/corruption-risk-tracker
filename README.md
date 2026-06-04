# Conflict-of-Interest Radar

The **Executive Branch Conflict-of-Interest Radar** is an evidence-grounded
agentic oversight system that helps human investigators triage potential
conflicts of interest in the U.S. executive branch. The relevant evidence is
public but badly fragmented: an official's holdings live in OGE financial
disclosures, the federal awards that might benefit those holdings live in
USAspending, the corporate identities linking them live in SEC filings, and the
timing that makes a pattern suspicious is scattered across the Federal Register
and market data. No single source answers the question *"did an official's
agency act in ways that benefited their disclosed interests?"* — answering it
requires resolving entities across mismatched datasets and reasoning over the
links.

This project does that linkage and produces **risk memos, not accusations**. It
ingests public data, resolves people, companies, and agencies across sources,
builds a graph connecting officials → assets → agencies → decisions →
beneficiaries, and scores candidate conflicts with a combination of legal-rule
checks and statistics. Every finding is framed as a *risk indicator that
requires review*, and every claim carries source citations, a confidence level,
and an explicit list of the evidence that is still missing. A human approves,
rejects, or annotates each finding — the system prioritizes attention, it does
not pass judgment.

The MVP focuses on one defensible slice: **detecting potential conflicts between
senior executive-branch financial disclosures and federal contract awards.**
Suspicious-timing detection, market-event abnormal-return analysis, and a
continuously-running watchlist agent are captured as a forward roadmap. The
framing is intentional — not "an app that finds corruption," but an
evidence-grounded triage system that helps oversight professionals decide where
to look.

## Documentation

- **[Product specification](docs/spec.md)** — full spec, scope, requirements, architecture, and roadmap.
- **[Workplan](docs/admin/plan.md)** — dependency-ordered phase plan (design → ingest → extract → resolve → link → score → memo → review → eval).

## Status

Early planning. Implementation begins with a **design phase** (`docs/design.md`)
that fixes product functionality and tech stack.

> **Note on intent:** This is a defensive oversight / accountability research
> tool. It surfaces *risk indicators from public data for human review* and is
> explicitly designed never to assert that wrongdoing occurred.
