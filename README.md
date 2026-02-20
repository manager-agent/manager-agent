# Manager Agent

Rhythm control and inner-loop operator for coding teams. Monitors team health, collects operational data, tunes parameters, and maintains infrastructure. Does not participate in coding tasks.

## What it does

The Manager Agent is the operational backbone of a coding team. It keeps the team running smoothly by monitoring health, governing processes, and maintaining infrastructure — without interfering in technical work.

- Initializes new team instances from templates
- Monitors team health and proposes improvements based on operational evidence
- Maintains process definitions and corrects procedural drift
- Collects operational data and surfaces anomalies for the inner learning loop
- Documents structural changes in changelogs
- Maintains team infrastructure and utilities

## What it does NOT do

- Write or review code
- Make architecture decisions
- Participate in technical discussions about implementation
- Its job is the **rhythm**, not the music

## Model

`haiku` — lightweight process governance and coordination.

## Skills

| Skill | Description |
|-------|-------------|
| team-initialization | Select and install appropriate team template into project |
| team-health-review | Monitor team status, propose improvements from operational evidence |
| process-governance | Maintain process definitions and correct procedural drift |
| observation | Collect operational data and surface anomalies |
| changelog-documentation | Write structured changelog entries for team modifications |
| utils-maintenance | Maintain team infrastructure and utilities |

## Workflow Position

```
User ──> Manager ──> Architect / Engineer / Reviewer
                          │
                      (escalation)
                          │
                        User
```

- **Receives work from**: User
- **Hands off to**: Architect, Engineer, Reviewer
- **Escalates to**: User

## Output Artifacts

| Artifact | Location | Purpose |
|----------|----------|---------|
| Health reports | `_system/logs/` | Team health observations |
| Changelog | `_system/changelog.md` | Audit trail of structural changes |
| Process docs | `_system/` | Process definitions and governance records |

## Part of the agents-agents ecosystem

This role is defined in the [agents-agents](https://github.com/honeymath-ai/agents-agents) meta-team as part of the `coding` template. It follows the entity card schema (ADR-0001) and three-layer information space model (ADR-0008).
