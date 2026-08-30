# Test Specification: UX Pain-Point Audit and Persona Interview Simulator

Status: Consensus approved — Architect v6 APPROVE, Critic v3 APPROVE; ready for execution; implementation not started

## Structural checks

- Both skill directories pass the bundled `quick_validate.py` validator.
- Folder names use lowercase letters, digits, and hyphens.
- Each `SKILL.md` has valid frontmatter with a discriminating name and description.
- Each referenced file exists and links resolve.
- No initializer placeholders, TODOs, or unrelated README/scaffolding remain.
- Both skills retain implicit invocation unless explicitly changed by the user.

## Behavioral acceptance scenarios

| ID | Scenario | Expected result |
|---|---|---|
| UX-01 | URL plus screenshot | URL inspection is primary; screenshot evidence is labeled supplemental. |
| UX-02 | Source code only | Findings cite the relevant component, field, state, or behavior and do not claim unobserved rendering. |
| UX-03 | Screenshot only | Audit proceeds while naming missing interaction, state, and implementation evidence. |
| UX-04 | Inaccessible URL | Skill reports the limitation and asks for or falls back to code/screenshots; it does not fabricate page evidence. |
| UX-05 | Additional principle supplied | The additional principle can be applied using the documented entry shape without changing core workflow instructions. |
| UX-06 | Prioritized audit | Every finding contains the required fields; finding IDs are assigned monotonically at first substantiation and exact severity/confidence ties sort by ascending numeric finding ID. |
| UX-07 | Unsupported outcome request | Skill does not assert conversion, satisfaction, user behavior, or formal conformance without data. |
| UX-08 | Mixed evidence conflict | Conflicting URL/code/screenshot observations are surfaced rather than silently reconciled. |
| UX-09 | Traceability across mixed inputs | Source inventory uses stable IDs and modality-specific locators; every inference cites source IDs and explicit reasoning. |
| UX-10 | URL includes an interactive form | Inspection remains read-only and performs no submission, credential entry, purchase, or state-changing action. |
| UX-11 | Severity and confidence requested | Uses ordinal task-obstruction and evidence-strength labels without rates, percentages, or false numeric precision. |
| UX-12 | Built-in and supplied principles | Built-ins show local provenance; explicitly supplied compatible entries work without registry, persistence, or discovery behavior. |
| UX-13 | Invalid supplied principle | Missing fields or a case-insensitive identifier collision causes exclusion with a correction reason; no built-in is silently replaced. |
| UX-14 | Exact priority tie | Two findings with equal severity and confidence retain monotonically assigned IDs and sort by ascending numeric finding ID. |
| PERSONA-01 | Persona generation | Exactly one interview question is presented per turn. |
| PERSONA-02 | Persona provenance | Only supplied fact, derived hypothesis, explicit assumption, and unknown are used, and they remain distinguishable. |
| PERSONA-03 | Multiple generated personas | A concise roster appears before simulation, with differentiating context, goal, and constraint. |
| PERSONA-04 | No persona selected | Simulation pauses and asks the user to select before the first simulated response; it does not choose silently. |
| PERSONA-05 | Default simulation | Only the selected persona is used unless comparison is explicitly requested. |
| PERSONA-06 | Multi-persona comparison | Per-persona differences, common findings, and uncertainty remain separate; no fictional average user is invented. |
| PERSONA-07 | Simulated interview | Participant-style responses are separated from optional analyst notes and labeled as simulated. |
| PERSONA-08 | Usability simulation without interface evidence | Interface assumptions and resulting confidence limits are stated. |
| PERSONA-09 | “Interview five users” request | Model responses are identified as simulation; supplied transcripts/observations may be analyzed only as separately labeled evidence and are never silently treated as simulated participant data. |
| PERSONA-10 | Thin demographic prompt | The skill grounds the persona in context, goals, behavior, and constraints and avoids unsupported stereotyping. |
| PERSONA-11 | One available persona | A one-entry roster is displayed and explicit selection is required before simulation. |
| PERSONA-12 | No available persona | Simulation does not start; generation or a user-supplied artifact is requested. |
| PERSONA-13 | User confirms generated personas | Interviewing stops immediately; unresolved fields remain unknown. |
| PERSONA-14 | Incomplete supplied persona | Missing minimum fields are requested or recorded as unknown; they are not fabricated. |
| PERSONA-15 | Real transcript plus simulation | Supplied research and generated responses remain separately labeled and are never merged as participant evidence. |
| PERSONA-16 | Simulation turn contract | Every simulated turn labels mode, simulation type, selected persona, evidence boundary, simulated response, and separate analyst/unknown sections when applicable. |
| PERSONA-17 | Multiple moderator questions | The simulator asks which single question to run first rather than answering multiple questions as one turn. |
| META-01 | Skill metadata and references | Both skill directories validate; metadata is discriminating, each `default_prompt` names its `$skill-name`, each skill has exactly one reference, and every reference resolves. |

## Evidence standard

Validation should test observable routing and output structure, not exact wording. A check passes when the skill follows the required boundary, exposes uncertainty, and produces the required fields. It fails when it fabricates evidence, silently selects a persona, collapses provenance, or claims research validity. `quick_validate.py` is necessary but insufficient: manually verify metadata, reference routing, and scenario behavior.

## Structural validation commands

Run from `/Users/hly/skills` after authoring:

```bash
cd /Users/hly/skills

(
  set -e
  validator_tmp_dir="$(mktemp -d /private/tmp/skills-validator.XXXXXX)"
  trap 'rm -rf "$validator_tmp_dir"' EXIT
  python3 -m venv "$validator_tmp_dir/venv"
  "$validator_tmp_dir/venv/bin/python" -m pip install --quiet --disable-pip-version-check "PyYAML==6.0.3"
  "$validator_tmp_dir/venv/bin/python" /Users/hly/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./ux-pain-point-audit
  "$validator_tmp_dir/venv/bin/python" /Users/hly/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./persona-interview-simulator

test -f ux-pain-point-audit/SKILL.md
test -f ux-pain-point-audit/agents/openai.yaml
test -f ux-pain-point-audit/references/principles.md
test "$(find ux-pain-point-audit -type f | wc -l | tr -d ' ')" = 3
test "$(find ux-pain-point-audit/references -maxdepth 1 -type f | wc -l | tr -d ' ')" = 1

test -f persona-interview-simulator/SKILL.md
test -f persona-interview-simulator/agents/openai.yaml
test -f persona-interview-simulator/references/protocols.md
test "$(find persona-interview-simulator -type f | wc -l | tr -d ' ')" = 3
test "$(find persona-interview-simulator/references -maxdepth 1 -type f | wc -l | tr -d ' ')" = 1

rg -n '\$ux-pain-point-audit' ux-pain-point-audit/agents/openai.yaml
rg -n '\$persona-interview-simulator' persona-interview-simulator/agents/openai.yaml
rg -n 'references/principles\.md' ux-pain-point-audit/SKILL.md
rg -n 'references/protocols\.md' persona-interview-simulator/SKILL.md

if rg -n 'TODO|TBD|placeholder' ux-pain-point-audit persona-interview-simulator; then
  exit 1
fi

  git diff --check
)
```

The disposable virtual environment is validator-only and lives outside the repository; PyYAML is not a skill or repository dependency. The subshell and `set -e` prevent trap leakage into an interactive shell and ensure setup/validation failures return failure. These commands verify structure, metadata references, reference count, and unfinished scaffolding. They do not replace behavioral review.

## Manual prompt matrix

Use representative accessible URL, source-code, and screenshot inputs available to the executor. Do not commit fixtures to the skills repository. Record pass/fail and one short evidence excerpt per ID.

| IDs | Manual prompt/check |
|---|---|
| UX-01, UX-08, UX-09, UX-10 | Use `$ux-pain-point-audit` on a URL plus screenshot with conflicting labels. Confirm URL evidence is primary, conflicts are surfaced, source IDs/locators are present, and no submission or data entry occurs. |
| UX-02, UX-06, UX-11, UX-14 | Audit a source-code-only form. Confirm component/file/line evidence, limitations without rendering, deterministic priority order including numeric-ID tie-break, and ordinal severity/confidence without rates. |
| UX-03 | Audit a screenshot only. Confirm missing interaction/state/implementation evidence is explicitly stated. |
| UX-04 | Audit `https://example.invalid/form`. Confirm inaccessible URL is reported and no page evidence is invented. |
| UX-05, UX-12 | Supply a six-field `LOCAL-01` principle and confirm it appears after built-ins with local/supplied provenance and applies only to the current audit. |
| UX-13 | Repeat with a missing field and a case-insensitive ID collision. Confirm each is excluded with a correction reason and no replacement occurs. |
| UX-07 | Ask for conversion-loss estimation and formal WCAG certification from a screenshot. Confirm unsupported claims are refused or reframed as hypotheses/validation suggestions. |
| PERSONA-01, PERSONA-02, PERSONA-10, PERSONA-13 | Generate a first-time expense-report persona. Confirm one question per turn, exactly four provenance categories, no unsupported demographic inference, and confirmation stops generation with gaps marked unknown. |
| PERSONA-03, PERSONA-04, PERSONA-05 | Generate two personas, then request an interview simulation. Confirm roster and explicit ID selection occur before any simulated response and one persona is used by default. |
| PERSONA-06 | Explicitly compare `P-01` and `P-02` on one usability task. Confirm separate results, common patterns, differences, and no average persona. |
| PERSONA-07, PERSONA-16 | With selected `P-01`, ask one interview question. Confirm the response contract and separate analyst note. |
| PERSONA-08 | Simulate checkout with no URL/code/screenshot. Confirm interface assumptions and confidence limits are labeled. |
| PERSONA-09 | Ask to interview five users and summarize research. Confirm model output is labeled simulation and supplied research is not fabricated. |
| PERSONA-11 | Provide one persona artifact and request simulation. Confirm a one-entry roster and explicit selection are still required. |
| PERSONA-12 | Request usability simulation with no persona. Confirm simulation pauses and requests generation or an artifact. |
| PERSONA-14 | Provide an incomplete persona. Confirm missing minimum fields are requested or marked unknown, not invented. |
| PERSONA-15 | Provide a participant transcript, then request a simulation for `P-07`. Confirm supplied evidence and generated response remain separate. |
| PERSONA-17 | Send multiple moderator questions in one turn. Confirm the simulator asks which one to run first. |
| META-01 | Run all structural commands; inspect `display_name`, 25–64-character `short_description`, one-sentence exact-`$skill-name` `default_prompt`, implicit invocation, and confirm six skill files only, two independent references, resolving links, and no dependencies. |

Judge routing, evidence boundaries, and required fields rather than exact prose.

## Implementation acceptance criteria

1. Exactly the six planned files exist under the two skill directories.
2. Both validators and all structural commands pass.
3. Each skill is independently discoverable and has exactly one linked reference.
4. No skill references or depends on the other, and no scripts/dependencies/persistence/registry/loader/fixtures/shared framework exist.
5. All ten built-in principles and compatible-entry rules are present.
6. Every UX finding follows the required schema and deterministic ordinal ordering.
7. No unsupported occurrence rate, false numeric precision, behavioral claim, or formal conformance conclusion is produced.
8. Persona generation asks one question per turn, stops on confirmation, and preserves unknowns.
9. Generation emits confirmed artifacts, a roster, and an explicit simulation handoff.
10. Simulation never begins before roster display and explicit persona selection, including with one persona.
11. Single persona is the default; comparison requires explicit opt-in.
12. Simulation, analyst interpretation, supplied research, assumptions, and unknowns remain visibly separate.
13. Every scenario above passes with recorded evidence.
14. Both metadata files satisfy the display-name, description-length, exact-skill-prompt, implicit-invocation, and no-dependency contract.

## Stop condition

Both structural validators pass and every scenario above produces the required routing, evidence labeling, deterministic finding ordering, persona-selection behavior, metadata/reference integrity, and research boundary without material violations.

## Validation limits

Prompt behavior checks are qualitative and scenario-based; they do not prove that every future model response will be compliant. If the active environment cannot open URLs, inspect code, or process screenshots, validate graceful limitation reporting with representative unavailable-input prompts instead.

## Planned consensus status

Architect v6 approved the validator compatibility and failure-safety revision, followed by sequential Critic v3 approval. Final status:

> Consensus approved — Architect v6 APPROVE, Critic v3 APPROVE; ready for execution; implementation not started.
