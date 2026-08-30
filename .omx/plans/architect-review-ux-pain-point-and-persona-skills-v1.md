# Architect Review v1: UX Pain-Point Audit and Persona Interview Simulator

Verdict: ITERATE

The proposed architecture is sound: two independent skills, one reference file per skill, and no shared runtime, scripts, dependencies, or persistence. It is not yet implementation-ready because evidence traceability, URL authority, persona lifecycle/selection, and real-research separation need explicit contracts and tests.

## Required revisions

1. Replace the cross-skill wording with: the simulator accepts personas generated in the current session or user-supplied persona artifacts; this creates no dependency on `ux-pain-point-audit`.
2. Add a read-only URL boundary: do not submit forms, enter credentials, place orders, or trigger state-changing actions without separate authorization.
3. Add principle provenance/source fields; mark built-ins as locally defined and allow only explicitly supplied compatible entries in the active pack. Do not add a registry, loader, persistence, or automatic discovery.
4. Define modality-specific evidence locators: URL plus element/state or selector, code plus file/line/symbol/component, screenshot plus identifier/region/visible label, and inference linked to source IDs with explicit reasoning.
5. Define severity as plausible task obstruction and confidence as evidence strength; do not infer occurrence rates or use false numeric precision.
6. Standardize provenance categories as supplied fact, derived hypothesis, explicit assumption, and unknown.
7. Define the minimum persona artifact: stable ID/label, context, goal, relevant behavior, constraints, provenance, and unknowns.
8. Make the simulation gate explicit: obtain personas, show a roster even for one persona, require an explicit selection before the first simulated response, and run one selected persona unless comparison is explicitly requested.
9. Add a generation stop condition: user confirmation ends interviewing; unresolved gaps remain unknown rather than being invented.
10. Separate supplied research evidence from model-generated simulation; real transcripts/observations may be analyzed only as separately labeled evidence.
11. Add tests for UX traceability, URL authority, single-persona selection, missing persona, generation completion, real-data separation, and metadata/reference validation.
12. Keep the one-reference-per-skill layout; do not split further until real usage creates maintenance pressure.

## Rationale and synthesis

The strongest alternative is two self-contained `SKILL.md` files for strict YAGNI. The real tension is that safety, selection, and research-boundary invariants must be present at entry while detailed principles/protocols should remain extensible and out of the default context. Keep one reference per skill: put non-negotiable routing and safety in `SKILL.md`, and keep data-shaped principle/protocol detail in the single reference file.
