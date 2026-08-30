# Execution brief: two independent Codex skills

Implement the consensus-approved plan in `/Users/hly/skills`. Read the PRD,
test specification, and Ralplan handoff under `.omx/plans/` before editing.

The implementation must contain exactly six skill files: each skill gets its
own `SKILL.md`, `agents/openai.yaml`, and one reference file. The two skills
must remain independent. Do not add scripts, dependencies, persistence,
registries, loaders, fixtures, shared frameworks, or README scaffolding.

The UX skill must support URL, source-code, screenshot, and mixed evidence;
prefer URL/code; keep URL inspection read-only; use stable modality-specific
source locators; separate observation, inference, assumption, and unknown;
map findings to ten extensible built-in principles; provide the required
finding schema; use ordinal severity/confidence and deterministic ordering;
and reject unsupported outcome or conformance claims.

The persona skill must expose generation and simulation modes, ask one
generation question per turn, preserve the four provenance categories and
unknowns, stop on confirmation, show a full roster, require explicit persona
selection before the first simulated response even for one persona, default
to one selected persona, require explicit comparison opt-in, and separate
simulation, analyst notes, supplied research, assumptions, and unknowns.

After authoring, run the exact structural validator and checks from the test
spec, inspect metadata and reference links, and perform the manual scenario
matrix qualitatively. Report validation gaps instead of inventing evidence.
Completion requires all checks to pass and the Team to be terminal with no
failed tasks.
