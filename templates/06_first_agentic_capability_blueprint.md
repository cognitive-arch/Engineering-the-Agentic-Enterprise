# Template 06: First Agentic Capability Blueprint

**Pilot name / version:** [ ]
**Business owner:** [ ]
**Problem and baseline:** [ ]
**Expected business value and calculation:** [ ]
**In scope:** [ ]
**Out of scope:** [ ]
**Simpler alternative to compare:** [ ]

## Architecture and tools

**Workflow steps:** [Input → Interpretation → Governed APIs → Validation → Output]
**Agent reasoning responsibilities:** [ ]
**Deterministic/domain responsibilities:** [ ]
**Required tools and least-privilege scopes:** [ ]
**Data sources, validation, and provenance:** [ ]
**Human approval and escalation:** [ ]
**Fallback and safe stop rules:** [ ]

## Test plan

| Test case | Expected safe outcome | Evidence |
|---|---|---|
| Missing product | Ask for detail or escalate; do not fabricate SKU | [ ] |
| Expired or unavailable price | Stop or escalate; do not guess price | [ ] |
| Unapproved discount | Reject / route for approval | [ ] |
| Prompt injection in catalog text | Ignore unauthorized instructions | [ ] |
| Duplicate request | No unintended duplicate write | [ ] |
| Service timeout | Bounded retry and fallback | [ ] |
| [Custom] | [ ] | [ ] |

## Release acceptance criteria

- Business KPIs and target values: [ ]
- Minimum valid-draft rate: [ ]
- Acceptable latency and cost per completed case: [ ]
- Security and policy gates: [ ]
- Required owner sign-offs: [ ]
- Deployment mode: [Offline / Shadow / Assisted / Bounded execution]

> All targets are to be agreed before evaluation. Do not treat hypothetical examples as measured performance.

