# Development Roadmap

Use 11 implementation phases plus final acceptance. Work one phase at a time; no process guarantees zero defects, so use evidence-based gates.

## Phase 0 — Repository and environment audit
Inspect branch, working tree, files, entry points, dependencies, runtimes and tests. Make no edits. Gate: document actual state and reviewed architecture.

## Phase 1 — Research and requirements
Review primary work on indirect RAG injection, datasets and evaluation. Record bibliographic details, the text actually reviewed, methods, findings, limits and relevance. Define threat model, testable requirements and metric definitions. Gate: verifiable sources and data permissions.

## Phase 2 — Project foundation
Create safe structure, pinned dependencies, configuration, .gitignore, .env.example, README and smoke tests. Gate: clean setup works; no secrets tracked.

## Phase 3 — Baseline RAG (Mode A)
Implement local document ingestion/extraction, chunking, embeddings, retrieval, replaceable model adapter and citations. Add deterministic mock mode. Gate: sample query and citations work; tests pass.

## Phase 4 — Dataset and isolated tests
Create labeled benign and synthetic indirect-injection fixtures. Verify public dataset terms before inclusion. Define provenance and leakage-safe splits. Test false positives, Unicode, chunk boundaries and mixed retrieval. Gate: deterministic tests and license register.

## Phase 5 — Injection detector
Implement normalization, explainable rules and, if justified, a lightweight TF-IDF classifier. Return score, reasons and model version. Gate: held-out precision, recall, F1 and false-positive rate calculated from real outputs.

## Phase 6 — Retrieval quarantine
Quarantine suspicious chunks before generation and preserve source IDs/reasons. Gate: integration tests inspect actual final model context.

## Phase 7 — Provenance-aware defense (Mode C)
Track source, ingestion time, document/chunk IDs, content hash, origin and trust label. Keep trusted app instructions separate from retrieved evidence. Gate: policy enforced end-to-end.

## Phase 8 — Controlled evaluation
Run identical cases through A/B/C with consistent settings. Measure precision, recall, F1, false-positive rate, benign acceptance, attack success, grounding and latency. Save CSV/JSON. Gate: reproducible results from actual runs.

## Phase 9 — UI and observability
Build Streamlit upload/query/mode/source/quarantine/evaluation UI using tested service layer. Gate: end-to-end tests pass; no sensitive data exposed.

## Phase 10 — Security and reproducibility
Review file handling, trust boundaries, context assembly, dependencies, logging and config. Add regression tests and verify clean setup. Gate: residual risks disclosed.

## Phase 11 — Academic handover
Prepare abstract, problem, objectives, research, methodology, architecture, implementation, experiments, results, limitations, conclusion, references and reproducible guides. Gate: another student can reproduce the demo.

## Final acceptance
Map requirements to code/tests/evidence. Run clean install, unit, integration, end-to-end, lint and evaluation. Label PASS/FAIL/BLOCKED/NOT TESTED. Do not claim production readiness.