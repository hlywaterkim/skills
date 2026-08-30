# PRD: UX Pain-Point Audit and Persona Interview Simulator

Status: Consensus approved — Architect v6 APPROVE, Critic v3 APPROVE; ready for execution; implementation not started

## Objective

Create two independently discoverable Codex skills in `/Users/hly/skills`:

1. `ux-pain-point-audit`: audit user-input pages and flows from URLs, source code, screenshots, or combinations; identify and prioritize pain points using explicit UX principles and evidence boundaries.
2. `persona-interview-simulator`: run a deep persona-generation interview and use one selected persona for clearly labeled interview or usability-test simulation.

## User value

- Designers can find likely friction in forms and input flows before formal research.
- Developers can review the behavior implied by a URL or implementation.
- Product teams can turn an exploratory conversation into provisional persona artifacts.
- Researchers can quickly generate hypotheses for interviews and usability tests without confusing simulation with real participant evidence.

## Scope and requirements

### Independent skill boundaries

- Each skill has its own `SKILL.md`, metadata, and supporting reference material.
- Neither skill depends on the other or on a shared runtime, script, package, or storage layer.
- `persona-interview-simulator` accepts personas generated in the current session or user-supplied persona artifacts; this creates no dependency on `ux-pain-point-audit`.

### `ux-pain-point-audit`

- Accept URL, source code, screenshot, or mixed input.
- Prefer inspecting accessible URL and/or source code; use screenshots as supplemental evidence, or as primary evidence when richer inputs are unavailable.
- URL inspection is read-only: do not submit forms, enter credentials, place orders, or trigger other state-changing actions without separate authorization.
- Cover input experiences such as forms, onboarding, search, configuration, checkout, and data entry.
- Establish the user task and context before evaluating.
- Maintain a source inventory with stable source IDs. Use modality-specific locators: URL plus page/state and selector or visible label; code plus file/line and symbol or component when available; screenshot plus image ID, region, and visible label.
- Record observations, inferences, explicit assumptions, and unknowns separately. Every inference cites source IDs and states its reasoning.
- Map every finding to a named principle from the active principle pack.
- Report pain point, source IDs/locators, affected task/user, impact, ordinal severity, confidence, recommendation, validation suggestion, and limitations.
- Define severity as plausible task obstruction: low is friction without likely task failure, medium is material delay/confusion/recovery work, and high is plausible task blockage or failure. Define confidence as evidence strength: low is assumption/indirect evidence, medium is partial or single-modality evidence, and high is direct/corroborated evidence. Do not infer occurrence rates or use false numeric precision.
- Avoid invented behavioral, conversion, satisfaction, compliance, or accessibility-conformance claims.
- Make principle entries extensible without restructuring `SKILL.md`.

### `persona-interview-simulator`

- Expose two explicit modes: persona generation and simulation.
- Ask exactly one interview question per turn during generation.
- Standardize provenance categories as supplied fact, derived hypothesis, explicit assumption, and unknown.
- Define the minimum persona artifact as stable ID/label, context, goal, relevant behavior, constraints, field-level provenance, and unknowns.
- Generate one persona by default; generate multiple only when requested.
- Ask exactly one question per turn and stop generation when the user confirms the persona artifact(s); unresolved gaps remain unknown rather than being invented.
- Before simulation, obtain current-session or user-supplied personas. If none exist, offer generation or request an artifact.
- Show a concise roster for all available personas, even when only one exists.
- Require explicit persona selection before the first simulated response; never silently choose one.
- Use one selected persona by default; multi-persona comparison requires explicit opt-in.
- Keep simulated participant speech separate from analyst interpretation.
- Keep supplied transcripts, observations, and research artifacts labeled as supplied evidence. Label responses as model-generated simulation and hypotheses; never merge simulation into participant data.
- If a usability simulation lacks interface evidence, label interface assumptions and reduce claim strength.

## Non-goals

- Replacing real user research or producing statistically valid findings.
- Formal WCAG certification or legal/compliance conclusions.
- Automated analytics collection, production mutation, crawling infrastructure, or external participant recruitment.
- Persistent persona storage, shared principle registries, or automatic orchestration between skills.
- Scripts, dependencies, or test frameworks before repeated usage proves they are needed.

## Proposed file layout

```text
/Users/hly/skills/
├── ux-pain-point-audit/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/principles.md
└── persona-interview-simulator/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/protocols.md
```

`principles.md` uses a stable entry shape: identifier/name, diagnostic question, failure signals, evidence needed, contextual cautions, and provenance/source. Built-in principles are locally defined; explicitly supplied compatible entries may join the active pack for that audit. No registry, loader, persistence, or automatic discovery is required. `protocols.md` defines the minimum persona artifact, provenance categories, roster display, interview simulation, usability-test simulation, multi-persona comparison, and research-boundary language.

## Planner RALPLAN-DR summary

### Principles

1. Preserve the distinction between evidence, inference, and simulation.
2. Keep the skills independent and minimally structured.
3. Prefer richer inspectable evidence: URL/code before screenshots.
4. Make extensibility data-shaped through references, not prompt sprawl.
5. Default to one persona and one question at a time.

### Decision drivers

1. Traceable evidence and bounded authority.
2. Explicit persona lifecycle and simulation selection.
3. Minimal independent maintenance surface.

### Options

- Option A — Two independent skills with one reference file each (recommended): clean separation and real extensibility with modest file count.
- Option B — Two self-contained `SKILL.md` files: fewer files but harder principle/protocol maintenance and larger default context.
- Option C — Separate reference file for every mode and schema: strongest isolation but premature fragmentation.

Recommendation: Option A.

## Implementation plan

The two skill lanes are independent and may be authored in parallel. Within each lane, use the order below so the entrypoint can reference the completed guidance file.

### Lane A — `ux-pain-point-audit`

1. Create `references/principles.md` with the finite built-in pack, compatible-entry rules, provenance/source fields, and the statement that Markdown guidance is read for the current audit rather than loaded through code.
2. Create `SKILL.md` with input routing, read-only URL authority, task/context setup, source inventory, modality-specific locators, evidence separation, reference routing, finding schema, deterministic ordering, and unsupported-claim guardrails.
3. Create `agents/openai.yaml` with `display_name`, a 25–64-character `short_description`, and a one-sentence `default_prompt` containing the exact `$ux-pain-point-audit`; retain implicit invocation and omit dependencies.
4. Run structural validation and the UX manual scenario matrix.

### Lane B — `persona-interview-simulator`

1. Create `references/protocols.md` with persona/roster schemas, the four provenance categories, generation states, confirmation behavior, generation-to-simulation handoff, simulation output contracts, and research-boundary labels.
2. Create `SKILL.md` with explicit generation/simulation routing, one-question-per-turn behavior, confirmation stop, persona acquisition, roster gate, explicit selection, single-persona default, comparison opt-in, and evidence separation.
3. Create `agents/openai.yaml` with `display_name`, a 25–64-character `short_description`, and a one-sentence `default_prompt` containing the exact `$persona-interview-simulator`; retain implicit invocation and omit dependencies.
4. Run structural validation and the persona manual scenario matrix.

V1 has exactly the six files shown above; no additional directories, scripts, dependencies, persistence, registry, loader, fixtures, or shared framework are planned.

## Built-in UX principle pack

`references/principles.md` must contain exactly these ten initial entries:

| ID | Principle | Diagnostic focus |
|---|---|---|
| `P01` | Task clarity and expectations | Purpose, required effort, and expected result are clear before input begins. |
| `P02` | Match with user language and mental models | Labels, choices, ordering, and concepts match the intended user's understanding. |
| `P03` | Visibility of status and system response | The user can tell what is happening, accepted, and remaining. |
| `P04` | User control and reversibility | The user can revise, cancel, go back, or recover without unintended commitment. |
| `P05` | Error prevention | Avoidable mistakes are prevented before submission or commitment. |
| `P06` | Error identification and recovery | Errors are specific, located near their cause, and paired with workable recovery. |
| `P07` | Consistency and predictability | Similar controls, terms, states, and outcomes behave consistently. |
| `P08` | Input efficiency and burden | Unnecessary entry, repetition, memory load, and interaction cost are avoided. |
| `P09` | Accessible and inclusive interaction | Relevant access needs are considered for perceiving, understanding, navigating, and operating the input experience. |
| `P10` | Trust, privacy, and commitment clarity | Information requests, consequences, and commitment timing are clear. |

Every entry contains: identifier/name, diagnostic question, failure signals, evidence needed, contextual cautions, and provenance/source. Built-ins are marked as locally synthesized heuristic guidance, not formal conformance standards.

Explicitly supplied compatible entries are handled in the current audit only:

1. Require all six fields and a case-insensitively unique identifier.
2. Append accepted entries after built-ins in supplied order.
3. Never silently replace a built-in.
4. Exclude missing-field or identifier-collision entries with a concise correction reason.
5. Allow semantic overlap but map each finding to its most specific principle to avoid duplicate findings.
6. Never invent provenance for a supplied entry.

No registry, loader, discovery mechanism, or persistence is introduced.

## UX audit output contract

The audit maintains stable source IDs and locators: URL plus page/state and selector or visible label; code plus file/line and symbol/component when available; screenshot plus image ID, region, and visible label. Every inference cites source IDs and explicit reasoning.

Every finding contains: finding ID, pain point, source IDs/locators, observation versus inference, affected user/task, principle ID/name, impact, severity, confidence, recommendation, validation suggestion, and assumptions/conflicts/unknowns/limitations.

Finding IDs are assigned monotonically at first substantiation and retained permanently. Findings are ordered by severity descending (`high`, `medium`, `low`), then confidence descending (`high`, `medium`, `low`), then ascending numeric finding ID for exact ties. Severity means plausible task obstruction; confidence means evidence strength. Do not infer occurrence rates or output percentages, prevalence, conversion estimates, user counts, or numeric priority scores without supplied evidence.

## Persona lifecycle and simulation contract

The minimum persona artifact contains stable ID/label, context, goal, relevant behavior, constraints, field-level provenance, and unknowns. Allowed provenance values are exactly: supplied fact, derived hypothesis, explicit assumption, and unknown.

Generation asks exactly one question per turn, emits an `interviewing`, `draft ready`, or `confirmed` status, and stops when the user confirms. Unresolved fields remain unknown. A confirmed generation emits the artifacts, a concise roster, and an explicit handoff requesting a persona ID and simulation type; no simulated response is produced before selection.

Simulation first obtains current-session or user-supplied personas. With none, it offers generation or requests an artifact. It shows the full roster even for one persona, requires an explicit persona ID before the first response, and defaults to the selected persona. Multiple personas require explicit comparison opt-in.

Each simulation turn visibly separates `Mode: Model-generated simulation`, simulation type, selected persona, an evidence-boundary label, simulated participant response, optional analyst note, and assumptions/unknowns. Supplied transcripts/observations remain supplied evidence and never become simulated participant data.

## ADR and handoff

**Decision:** Implement two independent Codex skills, each with `SKILL.md`, `agents/openai.yaml`, and one reference file.

**Drivers:** traceable evidence and bounded authority; explicit persona lifecycle and selection; minimal independent maintenance.

**Alternatives:** self-contained entrypoints, further fragmented references, a shared framework, or a principle registry/loader. They were rejected for either poorer extensibility/context loading or premature coupling.

**Why chosen:** one reference per skill keeps detailed principles/protocols maintainable while keeping invariants in each entrypoint and avoiding runtime infrastructure.

**Consequences:** behavioral validation is qualitative/manual, and supplied principles/personas exist only in the active conversation unless the user provides them again.

**Current handoff:** READY FOR EXECUTION. Architect v6 APPROVE and subsequent Critic v3 APPROVE are recorded. `ralplan_consensus_gate.complete:true`; planning is complete and implementation has not started.

## Resolved decisions for review

- Keep `persona-interview-simulator` as the second folder/name unless review identifies a clearer alternative.
- Use source-neutral, locally defined initial principle entries with a provenance/source field; users may supply compatible additional entries explicitly.
- No persistence, shared framework, registry, loader, or automatic principle discovery is needed for the first implementation.
