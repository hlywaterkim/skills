# Active UX principle pack

Read this Markdown guidance for the current audit; no code loader, registry, discovery mechanism, or persistence is involved. Built-ins are locally synthesized heuristic guidance, not formal conformance standards.

Each entry uses exactly these fields: **Identifier/name**, **Diagnostic question**, **Failure signals**, **Evidence needed**, **Contextual cautions**, and **Provenance/source**.

## Built-in principles

### P01 — Task clarity and expectations
- **Diagnostic question:** Is the purpose, required effort, and expected result clear before input begins?
- **Failure signals:** Unclear purpose, hidden prerequisites, unexplained required fields, or ambiguous completion state.
- **Evidence needed:** Visible instructions, labels, help text, task context, and observed states.
- **Contextual cautions:** Do not treat unfamiliarity or a missing explanation as universal user confusion.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P02 — Match with user language and mental models
- **Diagnostic question:** Do labels, choices, ordering, and concepts match the intended user's understanding?
- **Failure signals:** Jargon, ambiguous labels, surprising grouping, or terms that conflict with supplied domain language.
- **Evidence needed:** UI text, content hierarchy, source labels, and supplied user/domain vocabulary.
- **Contextual cautions:** Language fit depends on the stated audience and task context.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P03 — Visibility of status and system response
- **Diagnostic question:** Can the user tell what is happening, accepted, and remaining?
- **Failure signals:** Missing progress, silent validation, unclear loading, stale values, or invisible success/failure state.
- **Evidence needed:** Status messages, loading/error/success states, source behavior, or screenshots of states.
- **Contextual cautions:** A static screenshot cannot establish dynamic behavior.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P04 — User control and reversibility
- **Diagnostic question:** Can the user revise, cancel, go back, or recover without unintended commitment?
- **Failure signals:** Destructive defaults, no back/cancel path, irreversible actions without review, or lost entries.
- **Evidence needed:** Controls, navigation, confirmation states, and source event/transition behavior.
- **Contextual cautions:** Never infer actual data loss from an absent state alone.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P05 — Error prevention
- **Diagnostic question:** Are avoidable mistakes prevented before submission or commitment?
- **Failure signals:** Invalid options available, unclear format requirements, unsafe defaults, or preventable duplicate entry.
- **Evidence needed:** Constraints, input types, defaults, validation rules, and relevant source logic.
- **Contextual cautions:** Distinguish a potential error path from an observed failure.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P06 — Error identification and recovery
- **Diagnostic question:** Are errors specific, located near their cause, and paired with workable recovery?
- **Failure signals:** Generic errors, misplaced messages, unexplained rejection, or recovery that requires restarting.
- **Evidence needed:** Error copy/state, field association, source validation, and recovery controls.
- **Contextual cautions:** Do not claim assistive-technology behavior without relevant evidence.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P07 — Consistency and predictability
- **Diagnostic question:** Do similar controls, terms, states, and outcomes behave consistently?
- **Failure signals:** Inconsistent labels, control styles, ordering, interaction behavior, or feedback.
- **Evidence needed:** Comparable screens/components, source patterns, and captured states.
- **Contextual cautions:** Differences may be intentional when task context differs.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P08 — Input efficiency and burden
- **Diagnostic question:** Are unnecessary entry, repetition, memory load, and interaction cost avoided?
- **Failure signals:** Repeated data, excessive fields, needless navigation, or poor defaults/autofill support.
- **Evidence needed:** Field inventory, task steps, defaults, source data flow, and supplied workflow context.
- **Contextual cautions:** Fewer fields are not always better when context or risk requires them.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P09 — Accessible and inclusive interaction
- **Diagnostic question:** Are relevant access needs considered for perceiving, understanding, navigating, and operating the input experience?
- **Failure signals:** Low discernibility, unclear focus/order, non-text cues without alternatives, or interaction unavailable through relevant modalities.
- **Evidence needed:** Accessible names, focus/state evidence, semantics, contrast measurements, and stated access context.
- **Contextual cautions:** This is a heuristic review, not WCAG certification or a legal conclusion.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

### P10 — Trust, privacy, and commitment clarity
- **Diagnostic question:** Are information requests, consequences, and commitment timing clear?
- **Failure signals:** Unexpected sensitive fields, vague use statements, hidden cost/commitment, or premature submission.
- **Evidence needed:** Field labels, privacy/cost/commitment copy, confirmation steps, and source transitions.
- **Contextual cautions:** Do not infer policy violations, compliance status, or user distrust without evidence.
- **Provenance/source:** Locally synthesized heuristic guidance; not a formal standard.

## Supplied compatible entries

Users may supply additional entries for the current audit only. Each must contain all six fields above and a case-insensitively unique identifier. Append accepted entries after built-ins in supplied order; never silently replace a built-in. Exclude missing-field or identifier-collision entries with a concise correction reason. Semantic overlap is allowed, but map a finding to its most specific principle to avoid duplicates. Never invent provenance for a supplied entry.
