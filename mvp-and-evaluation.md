# Proposed MVP and Evaluation

Status: recommended validation plan; no implementation or measured results yet.

## MVP Goal

Demonstrate that a central manager can configure and supervise two independent project teams, accept mid-project feedback, and automatically resume a saved project without mixing context or bypassing approvals.

The full vision includes creating new applications. The initial evaluation should use small changes to existing applications on one supported technology stack to constrain risk and make outcomes measurable.

## Initial Scope

- One central coordinator and a dedicated coordinator for each project.
- Developer and independent reviewer/tester roles selected from approved templates.
- Two repositories with isolated state and credentials.
- A task and evidence dashboard with live feedback submission.
- One email integration for authorized requests, reports, and explicit acceptance.
- Pull requests and working previews; no automatic production deployment.
- Durable checkpoints, bounded retries, spending limits, and cancellation.

The demo may combine project-management and team-lead responsibilities. Add additional specialists only when the work requires them.

## Demonstration Sequence

1. Receive a scoped change request for Project A and resolve any missing acceptance criteria.
2. Configure its team and begin work in an isolated branch or workspace.
3. Receive Project B while Project A is active and create a separate project team.
4. Submit live feedback changing Project A's requirements.
5. Show the manager updating only Project A's affected tasks while Project B continues.
6. Run independent checks and send each project's stakeholders a preview, report, and supporting documents.
7. Receive explicit acceptance for a named Project A version and suspend its workers.
8. Restart the orchestration service to demonstrate persisted state rather than in-memory continuity.
9. Receive a later authorized Project A email and resume from its stored context after checking the current repository.
10. Demonstrate blocked behavior for an unauthorized request, duplicate event, and exhausted budget.

## Acceptance Checks

| Capability | Required evidence |
| --- | --- |
| Project-specific team creation | Logged skill requirements, selected templates, permissions, and task assignments |
| Concurrent projects | Both project workflows advance without shared private state or conflicting repository edits |
| Live changes | Feedback links to revised requirements, affected tasks, and verification evidence |
| Quality oversight | Independent acceptance and integration checks run against the actual proposed changes |
| Evidence-backed reporting | Reported completions map to artifacts and check results, with failures disclosed |
| Explicit closure | Only the authorized acceptance of the named version closes that revision |
| Automatic resume | A later event resumes the correct saved project without a manual launch |
| Durable recovery | Restart preserves decisions and does not duplicate completed external actions |
| Event safety | Duplicates, auto-replies, and unauthorized messages do not trigger unintended work |
| Resource control | Budget and retry limits stop execution and produce an actionable escalation |

## Performance Evaluation

Compare the multi-agent approach against a single coding agent on the same representative tasks, repository snapshots, tools, and budget constraints. Record model and template versions and use repeated runs where practical.

Measure accepted-change rate, regressions, independent check results, time to acceptance, human intervention, cost per accepted change, recovery success, and cross-project isolation failures. Include unsuccessful attempts in the results.

Do not use agent count, message volume, or self-reported confidence as proof of effectiveness. Define success thresholds before running the evaluation. A multi-agent approach should earn its added complexity through better outcomes, not merely a more elaborate demonstration.

## Later Expansion

After the MVP demonstrates useful results, evaluate greenfield projects, more technology stacks, evidence-based specialist replacement, additional stakeholder channels, and monitoring-triggered maintenance. Consider limited preauthorized deployment only after approval, rollback, isolation, and audit controls are validated.

## Remaining Questions

- Which customer segment and task types provide the clearest initial value?
- Who has final authority when stakeholder requests conflict?
- What evidence qualifies an agent template for a particular specialty?
- When should the manager reconfigure, replace, or add an agent?
- What concurrency and spending limits are acceptable per customer and project?
- Which records must be retained or deleted, and for how long?
- Does the measured benefit exceed the cost of a simpler single-agent workflow?