# Planner Revision v4: UX Pain-Point Audit and Persona Interview Simulator

This revision incorporates Critic v2's plan-only requirements.

- PRD and test-spec status now state: Architect v3 approved; pending Critic v2 consensus.
- Finding IDs are assigned monotonically at first substantiation, retained permanently, and used as the ascending numeric tie-break after severity and confidence.
- Each `agents/openai.yaml` must include `display_name`, a 25–64-character `short_description`, a one-sentence `default_prompt` containing the exact skill name, implicit invocation, and no dependencies.

The six-file architecture, ten-principle pack, persona contracts, validation commands, manual matrix, acceptance criteria, and handoff remain unchanged.
