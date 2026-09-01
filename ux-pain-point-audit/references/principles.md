# Evaluation bases

Use this reference for every audit. It has no loader, registry, scoring model,
or persistence.

## 1. Laws of UX — heuristic findings

Source: [Laws of UX](https://lawsofux.com/).

- Select only a law directly relevant to the observed pain point.
- Record `basis_type: laws-of-ux`, law name, canonical Laws of UX URL, and the
  source evidence that connects the law to the finding.
- Cite an individual law page only when its URL is verified in the current
  session. Otherwise cite the Laws of UX index with the exact law name; never
  invent a page path.
- State the law mechanism and the observed UI condition that matches it. If the
  connection cannot be stated without guessing, do not use that law.
- In the final finding, add one Korean plain-language `원칙 설명` sentence that
  connects this mechanism to the observed UI condition.
- Treat a law as a design hypothesis. It does not prove user behavior,
  conversion, prevalence, or causal impact.
- Do not select a law merely to support a preferred recommendation. For example,
  use Doherty Threshold only with observed or measured response-time evidence;
  absent inline validation does not establish response speed.
- If no relevant law and no WCAG criterion apply, report the observation or
  unknown without manufacturing a finding.

## 2. WCAG 2.2 — accessibility findings

Source: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

- Use only for an accessibility finding supported by supplied or inspected
  evidence.
- Record `basis_type: wcag-2.2`, exact success criterion number and name,
  level, canonical W3C URL, and evidence locator.
- Cite the success-criterion anchor when verified in the current session.
  Otherwise cite the WCAG document with exact criterion number and name; never
  infer an anchor.
- In the final finding, add one Korean plain-language `원칙 설명` sentence that
  states the expected accessible condition and the observed gap. It is not a
  conformance claim.
- Do not claim conformance, certification, or legal status from an audit.

## 3. Supplied product/task contract

- Use only an exact requirement, acceptance criterion, policy, or task goal
  supplied by the requester or present in an inspected source.
- Record `basis_type: product-task-contract`, its `출처 n`, the exact requirement,
  and the directly observed gap. Do not turn a general preference or an inferred
  intent into a contract.
- A contract basis can establish a mismatch with that contract. It cannot
  establish user behavior, prevalence, satisfaction, causal impact, or formal
  accessibility conformance.

## 4. Public ISO context

- [ISO 9241-110:2020](https://www.iso.org/standard/75258.html) is public
  context for interaction-principle scope.
- [ISO 9241-11:2018](https://www.iso.org/standard/63500.html) is public
  context for usability concepts and use context.
- Use only information visible on those public pages. Do not quote, reconstruct,
  map to, or claim compliance with unavailable ISO clauses.
- ISO context does not become a finding basis or severity score.
