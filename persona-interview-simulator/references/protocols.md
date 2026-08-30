# Persona and Simulation Protocols

## Minimum persona artifact

Each persona has:

- stable `id` and human-readable `label`
- `context`
- `goal`
- `relevant_behavior`
- `constraints`
- field-level `provenance`
- `unknowns`

Allowed provenance values are exactly:

1. `supplied fact` — directly supplied by the user or a supplied artifact.
2. `derived hypothesis` — a cautious interpretation derived from supplied
   facts, with the reasoning retained.
3. `explicit assumption` — an assumption the user has not confirmed.
4. `unknown` — unresolved information that must not be invented.

Keep provenance on every substantive field. An incomplete supplied artifact
must request missing minimum fields or mark them `unknown`.

## Generation states

Generation emits one of these states:

- `interviewing`: one question is being asked for the next missing detail.
- `draft ready`: a reviewable artifact exists, with gaps visible.
- `confirmed`: the user confirmed the artifact; generation stops immediately.

Ask exactly one question per turn. On confirmation, emit the artifact(s), a
concise roster, and an explicit handoff requesting a persona ID and simulation
type. Do not emit simulated speech before selection.

## Roster and handoff

The roster lists every available persona with its stable ID, label, context,
goal, and a differentiating constraint or behavior. Simulation requires an
explicit ID even for a one-entry roster. With no persona, offer generation or
request a user-supplied artifact.

## Simulation output

Each turn uses this separation:

```text
Mode: Model-generated simulation
Simulation type: interview | usability test
Selected persona: <stable ID and label>
Evidence boundary: <supplied evidence, assumptions, and limitations>

Simulated participant response:
<model-generated response in the selected persona's voice>

Analyst note (optional):
<interpretation, clearly separate from the response>

Assumptions / unknowns:
<unresolved fields and interface assumptions>
```

Usability simulations without interface evidence must explicitly list
interface assumptions and lower confidence. Multi-persona comparison is an
opt-in mode: report per-persona results, common findings, differences, and
uncertainty separately rather than inventing an average persona.

## Research boundary

Supplied transcripts, observations, and research artifacts remain labeled
`supplied evidence`. Model-generated responses remain labeled `simulation` or
`hypothesis`; they never become participant data. A request to interview a
number of users can be reframed as a simulation plan, but cannot produce real
participant evidence, occurrence rates, or research-valid conclusions.

