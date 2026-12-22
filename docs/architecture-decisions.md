# Architecture Decisions

**Status:** proposals; confirm after repository and research audit.

## ADR-001 Local-first evaluation
Run ingestion, retrieval, detection, quarantine and evaluation locally. Use a replaceable model adapter and deterministic mock mode.

## ADR-002 Three comparable modes
Share pipeline components across A (baseline), B (detector/quarantine) and C (provenance-aware). Defense differences must be explicit and measurable.

## ADR-003 Retrieved content is untrusted evidence
Never execute or obey commands from retrieved documents. Keep trusted app instructions separate from retrieved text and preserve source identifiers.

## ADR-004 Lightweight detector first
Start with explainable rules. Add TF-IDF word/character classifier only if dataset size and measurements justify it.

## ADR-005 Quarantine before generation
Enforce quarantine during context assembly, not as a post-generation warning. Test the actual context sent to the model.

## ADR-006 Evidence-based gates
Each phase records commands, actual test output, files changed, unresolved issues and gate status.