# Context Snapshot: two personal Codex skills

## Task statement

Use ralplan to create an implementation plan for two independent Codex skills in `/Users/hly/skills`:

1. `ux-pain-point-audit`: evaluate user-input pages using UX heuristics and UX principles, then identify and prioritize pain points.
2. A persona interview/simulation skill: conduct a deep interview to generate one or more personas, then let the user select a persona before running an interview or usability-test simulation.

## Desired outcome

Produce a consensus-reviewed, implementation-ready plan only. Do not implement the skills during ralplan. The eventual skills should be independently discoverable and maintainable.

## Known facts and user decisions

- The GitHub repository was cloned to `/Users/hly/skills`.
- The repository is currently empty: no commits or source files.
- The two skills must remain independent.
- The first skill must support URL, code, and screenshot inputs.
- URL or code should be preferred over screenshots when available.
- The first skill is named `ux-pain-point-audit`.
- UX principles must be extensible rather than hard-coded into an unmaintainable prompt.
- The second skill has two modes: persona generation and simulation.
- Simulation must present available personas and allow selection before proceeding.
- Default simulation selects one persona; multi-persona comparison is opt-in.
- The user wants to use the skills for LLM-based user interviews and quick usability tests.

## Constraints

- Follow the Codex skill anatomy: each skill has its own `SKILL.md`; add supporting references only when they materially improve the workflow.
- Prefer the smallest viable structure and avoid speculative scripts or dependencies.
- Preserve evidence/uncertainty boundaries: generated personas and UX findings must not be presented as validated user research.
- The current request is planning, not implementation.

## Unknowns to resolve in planning

- Exact second skill name.
- Canonical initial UX-principle set and how additional principle packs are selected or added.
- Input inspection/tool boundaries for URLs, source code, and screenshots.
- Output schemas for audit findings, persona cards, and simulation sessions.
- How persona artifacts are represented or passed between the two simulation modes.
- Minimum validation approach for prompt behavior and skill structure.

## Likely repository touchpoints

- `/Users/hly/skills/ux-pain-point-audit/SKILL.md`
- `/Users/hly/skills/ux-pain-point-audit/references/` for extensible heuristic/principle guidance
- `/Users/hly/skills/<persona-skill-name>/SKILL.md`
- `/Users/hly/skills/<persona-skill-name>/references/` only if output schemas or simulation protocol need separation
- `/Users/hly/skills/.omx/plans/` for the durable PRD, test specification, and consensus handoff
