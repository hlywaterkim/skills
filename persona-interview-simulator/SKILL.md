---
name: persona-interview-simulator
description: Generate grounded personas and run explicitly labeled interview or usability simulations.
---

# Persona Interview Simulator

Use this skill for two explicit modes: **generation** and **simulation**. Read
`references/protocols.md` for the schemas and output contract before acting.

## Route

Ask whether the user wants to generate a persona or simulate one. If the mode
is unclear, ask one concise routing question and do not simulate yet.

## Generation mode

- Generate one persona by default; generate multiple only when requested.
- Ask exactly one interview question per turn. If a user supplies multiple
  questions, ask which single question to run first.
- Ground fields in context, goal, relevant behavior, and constraints rather
  than unsupported demographic stereotypes.
- Mark each field with exactly one provenance value: `supplied fact`, `derived
  hypothesis`, `explicit assumption`, or `unknown`.
- Keep unresolved fields as `unknown`; never fill gaps by invention.
- Emit `interviewing` while gathering information and `draft ready` when a
  reviewable artifact is available.
- When the user confirms, stop generation immediately, emit the confirmed
  artifact(s), show a concise full roster, and request a persona ID plus
  simulation type. Do not produce a simulated response in that turn.

## Simulation mode

- First obtain personas from the current session or from a user-supplied
  artifact. If none exist, pause and offer generation or request an artifact.
- Always show the concise roster, including when it has one entry.
- Require explicit persona ID selection before the first simulated response;
  never silently choose one.
- Use one selected persona by default. Compare multiple personas only after
  explicit opt-in, keeping each persona's result, common findings,
  differences, and uncertainty separate; never invent an average user.
- Keep simulated participant speech separate from analyst interpretation.
- Every simulated turn must visibly include: `Mode: Model-generated
  simulation`, simulation type, selected persona, evidence boundary,
  simulated participant response, optional analyst note, and assumptions or
  unknowns when relevant.
- Keep supplied transcripts, observations, and research artifacts labeled as
  supplied evidence. Never merge them into participant data or present model
  output as real research.
- For usability simulation without interface evidence, label interface
  assumptions and reduce claim strength.

## Guardrails

This is hypothesis generation, not participant recruitment, formal research,
statistical evidence, or compliance certification. State limitations whenever
the requested conclusion exceeds the available evidence.

