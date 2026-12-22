# Prompt Injection Detection and Prevention in Retrieval-Augmented Generation Systems

**B.Sc. Cybersecurity Major Project — Academic Year 2026–2027**

## Objective
Build and evaluate a locally hosted defensive RAG prototype against indirect prompt injection in retrieved documents.

## Three configurations
1. **Mode A — Baseline RAG:** benign document Q&A without injection defense.
2. **Mode B — Detection + quarantine:** score retrieved chunks and quarantine suspicious content before generation.
3. **Mode C — Provenance-aware defense:** combine detection/quarantine with source provenance, trust labels and strict instruction/evidence separation.

## Evaluation
Measure precision, recall, F1, false-positive rate, benign acceptance, attack success rate, grounded answer quality and latency. Generate results from actual repeatable runs; never hardcode expected scores.

## Safety boundaries
- Local defensive evaluation only, using benign and approved synthetic/labeled cases.
- Verify dataset licenses and attribution before use or redistribution.
- Never execute instructions or tool calls found in retrieved documents.
- Do not target third-party systems or use real secrets.
- Keep credentials out of Git; use `.env.example` with placeholders.
- Retrieved documents are untrusted evidence, never system instructions.

## Development phases
0. Repository/environment audit
1. Research and requirements
2. Project foundation
3. Baseline RAG
4. Dataset and isolated tests
5. Injection detector
6. Retrieval quarantine
7. Provenance-aware defense
8. Controlled evaluation
9. UI and observability
10. Security/reliability hardening
11. Academic handover
12. Final acceptance review

Each phase needs tests, evidence, limitations and an explicit PASS/BLOCKED/NEEDS REVIEW gate.

## Reference repositories
- https://github.com/Atyab124/End-to-End-RAG-Pipeline
- https://github.com/Adversitas/prompt-injection-guard

Learning references only. Inspect licenses and document attribution before reusing code or data.

## Planned structure
```text
.
├── README.md
├── docs/
│   ├── development-roadmap.md
│   ├── requirements.md
│   ├── research-review.md
│   ├── architecture-decisions.md
│   ├── dataset-and-license-register.md
│   ├── phase-gates.md
│   └── antigravity-prompts.md
├── .gitignore
└── .env.example
```
This is a planned structure; no implementation features are claimed complete at setup stage.
