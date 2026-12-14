# From a Working Agent to a Production Capability

*Part 7 of 7 | Engineering reliability, governance, and measurable value*

A prototype that successfully prepares one B2B quotation tells us something useful: the approach may work.

It does not prove that the system is ready for real customers, changing inventory, service outages, unauthorized requests, or financial consequences.

**A working agent is a technical demonstration. A production capability is an accountable business service.**

That difference should shape both the architecture and the rollout plan.

## Production is about the full workflow

Imagine a quotation agent identifies the right product but retrieves an outdated price. Or it creates a correct draft twice because a tool call was retried. Or a product description includes text that attempts to override the agent’s instructions.

Each failure exposes a different engineering requirement. Model quality alone cannot solve all of them.

The service needs independent business validation, access controls, safe tool design, idempotency, error handling, and a way to trace what happened.

## Practical artifact: Production Readiness Checklist

Before approving a release, collect evidence for each gate.

| Gate | Evidence required |
|---|---|
| Business ownership | Named owner, success metrics, support process |
| Security and privacy | Identity checks, scoped permissions, data controls |
| Trusted tools and data | Verified sources, schema validation, least privilege |
| Evaluation | Representative normal, edge, and adversarial test cases |
| Transaction safety | Idempotency, policy validation, approval checks |
| Reliability | Timeouts, retries, fallback, recovery procedures |
| Observability | Correlated traces, tool outcomes, errors, and cost |
| Human oversight | Escalation, stop conditions, and approval records |
| Financial controls | Cost budget and comparison with the baseline |
| Operational ownership | Incident response, deployment, rollback, change control |

Mark each gate **Pass, Conditional, Fail, or Unknown**. A failed mandatory control must block the affected action or release, even when the agent performs well in demos.

## Roll out autonomy in stages

I recommend a controlled sequence:

**1. Offline evaluation:** Run synthetic and historical test scenarios without production writes.

**2. Shadow mode:** Observe real workflow inputs where permitted, but do not execute business actions. Compare recommendations with existing decisions.

**3. Assisted production:** Let employees review agent recommendations and draft work products.

**4. Bounded execution:** Permit selected actions only after permissions, policy checks, approval rules, and recovery mechanisms have been verified.

**5. Expand selectively:** Increase coverage only where observed results justify it.

Not every workflow should reach autonomous execution. Some are most valuable as reliable assistance.

## Measure the business outcome

For the B2B pilot, measure valid draft completion rate, quote turnaround time, pricing correctness, manual intervention, latency, and total cost per completed quote. Include the cost of model calls, tool infrastructure, monitoring, and human review.

Compare the result with the manual process and the simpler AI-enabled workflow. If the agent adds complexity without improving the outcome, choose the simpler design.

## What changes for Enterprise Architecture?

Enterprise Architects must connect business capabilities with data authority, domain boundaries, security, orchestration, and operational accountability.

The central design question is no longer just *which applications integrate?* It is also *which decisions can be delegated, under what conditions, and with what evidence?*

Agentic transformation is not a big-bang replacement of enterprise software. It is a staged evolution of capabilities, with autonomy earned through evaluation and trust.

**The goal is not to build more agents. It is to build better business capabilities where AI reasoning, governed workflows, and trusted enterprise systems work together.**

*This concludes Chapter 1: From AI Readiness to Agentic Transformation. The next chapter introduces the Agentic Suitability Assessment Framework, with measurable criteria, weights, decision rules, and case studies.*
