# Architecture and Lifecycle

Status: proposed design, not an implementation specification or working system.

## Team Hierarchy

```mermaid
flowchart TD
    Stakeholders[Product Owner and Product Manager] <-->|Progress, feedback, approvals| Central[Central AI Engineering Manager]
    Central --> ManagerA[Project A Manager]
    Central --> ManagerB[Project B Manager]
    Central --> ManagerN[Project N Manager]
    ManagerA --> LeadA[Optional Technical Team Lead]
    LeadA --> Frontend[Frontend Specialists]
    LeadA --> Backend[Backend Specialists]
    LeadA --> QA[Independent Test and Review Specialists]
    ManagerB --> TeamB[Project B Specialist Team]
    ManagerN --> TeamN[Project N Specialist Team]
```

The diagram illustrates logical roles, not a requirement to run every role as a separate model session. Small projects may combine coordination and technical leadership.

## Responsibilities

| Role or component | Responsibility |
| --- | --- |
| Central manager | Project intake, team configuration, resource allocation, portfolio oversight, and escalation |
| Project manager | Requirements, task ownership, dependencies, feedback triage, progress reports, and approval tracking |
| Technical lead | Architecture decisions, API contracts, integration, code review coordination, and technical blockers |
| Specialist agents | Scoped implementation or analysis with defined tools, permissions, and deliverables |
| Independent reviewers and testers | Verify acceptance criteria, integration, regressions, and relevant security checks |
| Human stakeholders | Clarify goals, resolve conflicting requests, approve scope and releases, and authorize sensitive operations |
| Workflow service | Enforce states, authorization, budgets, scheduling, retry limits, and event deduplication |

The central manager delegates within enforced policies. An AI decision cannot expand its own permissions or bypass approval gates.

## Team Creation and Adaptation

1. Identify the project, stakeholder authority, repository, goals, constraints, and budget.
2. Produce a proposed scope and testable acceptance criteria; resolve material ambiguities before execution.
3. Match required skills to approved agent templates and available models using evaluation evidence.
4. Create a dedicated project manager and the minimum suitable specialist team.
5. Assign tasks with dependencies, ownership, allowed tools, and completion checks.
6. Evaluate deliverables and adapt instructions or team composition when requirements or observed performance change.

New projects receive isolated agent instances. Do not repurpose an active instance by replacing its project context. Reassignment within a project must preserve completed artifacts and record why responsibility changed.

## Project States

| State | Meaning and next action |
| --- | --- |
| Intake | Identify the request and collect missing requirements |
| Awaiting clarification or authorization | Save state and wait for an authorized decision |
| Planning | Define scope, team, dependencies, acceptance criteria, and budget |
| Building | Execute authorized tasks in isolated workspaces |
| Verifying | Run checks and review integrated results; return failed work for bounded repair |
| Awaiting feedback | Deliver a preview and report, then suspend unnecessary workers |
| Accepted | Record explicit acceptance of a specific version and authorized release actions |
| Dormant maintenance | Preserve state and wait for a new authorized request or monitoring event |
| Blocked | Escalate unresolved failures, exhausted limits, or conflicting instructions |
| Cancelled | Stop work and retain records according to the retention policy |

No reply is not approval. A vague positive email should be clarified before it closes work or authorizes deployment. A new feature request starts a new scoped revision; it does not silently amend an already accepted release.

## Live Feedback

The dashboard should expose task status, owners, evidence, blockers, test results, spending, and previews. Submitted feedback becomes a tracked change request linked to its project and relevant version.

The project manager assesses impact, updates acceptance criteria and dependencies, and pauses or replans affected work at safe checkpoints. Unrelated tasks and other projects continue. Conflicting product-owner and product-manager requests go to a named human decision-maker.

## Email Reports and Approval

Milestone reports to authorized product stakeholders should contain:

- Project and version identifiers, completed requirements, and outstanding work.
- Pull request and preview links, test evidence, and known limitations.
- Blockers, decisions required, and spending against the approved budget.
- Versioned requirements, architecture updates, change summaries, and release notes as appropriate.
- A clear request for feedback or acceptance tied to the reported version.

Avoid unsupported completion percentages. Distinguish implementation complete, verification complete, and stakeholder accepted.

## Automatic Resume

```mermaid
flowchart TD
    Event[Email or Monitoring Event] --> Validate[Validate Source, Project, and Authorization]
    Validate --> Queue[Deduplicate and Queue Event]
    Queue --> Restore[Restore Project State]
    Restore --> Reconcile[Check Current Repository and Environment]
    Reconcile --> Assess[Assess Scope, Risk, and Budget]
    Assess --> Approval{Additional Approval Needed?}
    Approval -->|Yes| Wait[Persist and Await Approval]
    Wait --> Assess
    Approval -->|No| Work[Assign Work, Implement, and Verify]
    Work --> Report[Send Evidence and Request Feedback]
    Report --> Suspend[Save State and Suspend Workers]
```

A deployed listener or managed event service receives notifications and schedules work. The AI model does not need to run continuously. Initial deployment, integrations, and authorization are required, but users should not need to manually launch every work session.

Monitoring is necessary to detect incidents that nobody emails about. An alert may authorize investigation without authorizing a production change.

## Persistent Records

Store project identifiers, authorized stakeholders, requirements and versions, decisions, agent template versions, task dependencies, repository and commit references, artifacts, test evidence, approvals, costs, and processed event identifiers.

Persist checkpoints before waiting. On restart, reconcile external effects before retrying so a repeated event does not create duplicate tasks, reports, pull requests, or deployments. Serialize conflicting changes to a project's state.

Store credentials in a secret store, not in agent prompts, documents, or shared memory. Apply project-level access controls and retention rules to saved records.

## Safety and Reliability Boundaries

- Isolate repositories, workspaces, memory, credentials, and budgets between projects.
- Treat email, attachments, repository content, and tool output as untrusted data; they cannot override system policies.
- Authenticate event sources and stakeholder permissions; ignore auto-replies and prevent outgoing reports from triggering new work.
- Use least-privilege tools and sandboxed execution with restricted network access where feasible.
- Enforce concurrency, cost, duration, retry, and iteration limits outside the language model.
- Require independent checks of integrated changes, not just specialist self-reports.
- Require human approval for production deployment, destructive operations, and sensitive access unless explicitly preauthorized by policy.
- Provide cancellation, audit logs, rollback planning, and human escalation.

## Open Design Decisions

The orchestration framework, model providers, supported stacks, email provider, hosting platform, storage system, and identity mechanism have not been selected. Initial evaluation must establish whether separate manager and lead agents justify their coordination cost.
