# OctoAcme Project Management Documentation

This directory contains OctoAcme's lightweight, shared project-management processes. Use these documents together as the starting point for planning and delivering cross-functional product work.

## Process overview

OctoAcme projects follow a consistent lifecycle: initiate and validate an idea, plan scope and responsibilities, execute iteratively, release with verification and rollback readiness, and finish with a retrospective and follow-up improvements. Initiation confirms the business need, measurable outcomes, stakeholders, initial timeline, resources, and go/no-go decision. Planning turns approved work into a prioritized backlog with acceptance criteria, estimates, dependencies, milestones, a release plan, and a documented Definition of Done.

During execution, teams use a project board and a regular delivery rhythm of standups, weekly syncs, reviews, and demos. The Project Manager coordinates plans, schedules, risks, dependencies, and communications; the Product Manager defines outcomes and priorities; Developers implement and test features; and QA, stakeholders, and other cross-functional partners validate quality and provide input and approvals. Pull requests should be small, linked to requirements, tested in CI, and reviewed before merging.

Risks and dependencies are recorded in a risk register and reviewed regularly. Status and decisions should use a single source of truth, with clear escalation paths from team-level triage to the Project Manager, Product Lead, and sponsor. Release preparation includes satisfying acceptance criteria, passing CI and security checks, drafting release notes, documenting rollback plans, and running smoke tests. After deployment, teams verify the release, announce it to stakeholders, and revert or mitigate if needed.

Retrospectives capture what worked, what could improve, and actionable follow-ups after sprints, releases, or incidents. Improvement items need owners, due dates, and success criteria, and they should be tracked and reviewed alongside normal delivery work.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, roles, lifecycle, key artifacts, and communication cadence.
- [Project Initiation](octoacme-project-initiation.md) — validate and authorize work, align stakeholders, define goals, and decide whether to proceed to planning.
- [Project Planning](octoacme-project-planning.md) — turn approved work into a prioritized backlog, release plan, milestones, and delivery approach.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — coordinate day-to-day delivery, quality checks, progress reporting, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — maintain risks and dependencies, communicate status, and escalate issues.
- [Release & Deployment](octoacme-release-and-deployment.md) — prepare, deploy, verify, announce, and roll back releases when needed.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — capture learnings and track improvement actions after sprints, releases, or incidents.
- [Roles & Personas](octoacme-roles-and-personas.md) — responsibilities and communication patterns for developers, product managers, and project managers.
