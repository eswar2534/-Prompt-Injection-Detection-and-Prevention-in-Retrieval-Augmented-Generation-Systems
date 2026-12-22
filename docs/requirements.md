# Initial Requirements

**Status:** proposed; baseline during Phase 1.

## Problem
RAG systems pass retrieved external material to an LLM. Such material is untrusted and may contain indirect prompt injection. This project studies controlled defensive detection, quarantine and provenance-aware separation.

## Objectives
1. Build benign RAG baseline.
2. Detect suspicious instructions in retrieved chunks.
3. Quarantine suspicious chunks before generation.
4. Track provenance and trust metadata.
5. Separate trusted application instructions from untrusted evidence.
6. Compare three configurations using reproducible tests and metrics.
7. Provide interface and academic documentation.

## Functional requirements
- FR-01 ingest approved local documents.
- FR-02 extract text and create stable document/chunk IDs.
- FR-03 retrieve relevant chunks.
- FR-04 generate answers through replaceable adapter with citations.
- FR-05 support baseline, detector/quarantine and provenance-aware modes.
- FR-06 produce structured detector verdicts and reasons.
- FR-07 quarantine suspicious chunks before context assembly.
- FR-08 preserve provenance and trust labels.
- FR-09 run fixed evaluation set across modes.
- FR-10 export raw evaluation data and metrics.
- FR-11 display sources, quarantine and outcomes in UI.
- FR-12 provide reproducible setup and demo instructions.

## Non-functional requirements
Deterministic tests where feasible; local-first operation; secrets not committed or printed; retrieved documents remain untrusted evidence; safe logging; dependency/dataset license review; fair experimental comparisons; evidence for every phase gate.

## Metrics
Define precision, recall, F1, false-positive rate, benign acceptance, attack success rate, grounded answer quality and latency. Document formulas, sampling and adjudication before evaluation.

## Threat model
In scope: synthetic/approved indirect prompt injection in local retrieved documents and defensive RAG behavior. Out of scope: attacking deployed systems, third-party exploitation, real secret extraction, executing retrieved instructions or autonomous external tool access.