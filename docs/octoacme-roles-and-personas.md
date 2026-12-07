# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional personas and roles

The following personas may be assigned to dedicated people or combined with another role, depending on project size and context. Teams should designate the accountable owner explicitly, while avoiding unnecessary handoffs.

### Business Analyst / Requirements Lead

**Purpose:** Clarify scope and translate business needs into testable requirements.

**Key responsibilities:**
- Facilitate discovery and clarify business, user, and functional needs.
- Document requirements, dependencies, assumptions, and acceptance criteria.
- Maintain the requirements backlog and trace approved changes.
- Support prioritization and impact analysis.

**Interactions and handoffs:** Works with the Product Manager to align requirements with product value and priorities, Developers to validate feasibility, and stakeholders to resolve ambiguous needs. Requirements approved for delivery are handed to the Product Manager and delivery team as backlog items with acceptance criteria.

**Decision and escalation boundaries:** Can clarify and document requirements but does not independently change product priority or committed scope. Escalate priority conflicts or significant scope changes to the Product Manager, and schedule or resource impacts to the Project Manager.

### Scrum Master / Delivery Facilitator

**Purpose:** Improve flow, facilitate team ceremonies, and remove delivery impediments.

**Key responsibilities:**
- Facilitate Agile ceremonies and team working agreements.
- Identify and remove impediments or coordinate their escalation.
- Coach the team on Agile practices and continuous improvement.
- Help maintain predictable delivery flow and transparent work status.

**Interactions and handoffs:** Partners with the Project Manager on delivery coordination and risks, the Product Manager on backlog readiness, and Developers on impediments and improvement actions. Handoff points include ready backlog items entering delivery and retrospective actions becoming tracked work or process changes.

**Decision and escalation boundaries:** Facilitates team decisions and may propose process improvements, but does not own product priority or unilaterally change delivery commitments. Escalate cross-team dependencies and commitment risks to the Project Manager.

### UX / Research Lead

**Purpose:** Represent user needs and validate usability and design assumptions.

**Key responsibilities:**
- Plan and conduct discovery or usability research.
- Translate findings into personas, journeys, interaction patterns, and design guidance.
- Validate prototypes and incorporated evidence into product decisions.
- Communicate user risks and research limitations.

**Interactions and handoffs:** Partners with the Product Manager on problem discovery and outcomes, Developers on implementation feasibility, and stakeholders or customers for feedback. Research insights are handed to the Product Manager and delivery team as requirements, design updates, or validation results.

**Decision and escalation boundaries:** Advises on user experience and evidence quality but does not set business priority alone. Escalate unresolved usability risks or conflicting user needs to the Product Manager and Project Manager.

### QA Lead / Test Manager

**Purpose:** Own the quality strategy and confirm that releases meet agreed quality expectations.

**Key responsibilities:**
- Define test strategy, coverage, environments, and entry/exit criteria.
- Coordinate manual and automated quality activities.
- Identify quality risks and defect trends.
- Confirm release readiness with relevant delivery and release leads.

**Interactions and handoffs:** Works with Developers on test coverage and defect resolution, the Product Manager on acceptance criteria, and the Project Manager on quality schedules and risks. QA hands verified results and unresolved defects to the Release Manager, Project Manager, and Product Manager for release decisions.

**Decision and escalation boundaries:** Can block release from a quality perspective when agreed criteria are unmet, but cannot change scope or acceptance criteria unilaterally. Escalate unresolved defects or quality trade-offs to the Product Manager and Project Manager.

### Release Manager / Deployment Lead

**Purpose:** Coordinate safe, predictable releases and deployments.

**Key responsibilities:**
- Plan releases, approvals, deployment windows, verification, and rollback steps.
- Coordinate implementation, test, security, and operational readiness.
- Communicate release status and outcomes to stakeholders.
- Maintain release evidence and post-deployment checks.

**Interactions and handoffs:** Partners with Developers and QA on technical and quality readiness, the Project Manager on schedules and risks, and communications or stakeholder roles on release announcements. Delivery artifacts move from the development team through QA and release approval into deployment and verification.

**Decision and escalation boundaries:** Owns deployment coordination and rollback execution within approved plans. Escalate go/no-go conflicts, missed approvals, or significant operational risks to the Project Manager and Product Manager.

### Security / Compliance Lead

**Purpose:** Identify security and compliance requirements and advise on risk controls.

**Key responsibilities:**
- Identify applicable security, privacy, and compliance obligations.
- Assess threats and control gaps.
- Review designs and guide remediation.
- Coordinate required approvals and evidence.

**Interactions and handoffs:** Collaborates with Developers on secure implementation, QA on security validation, and the Project Manager on dependencies and governance. The role hands requirements, risk findings, and approval decisions to delivery owners and records unresolved risks for escalation.

**Decision and escalation boundaries:** Defines or advises on mandatory controls and may require remediation, but does not implement all fixes or accept residual risk outside delegated authority. Escalate acceptance of residual risk and unresolved compliance issues to accountable security, product, or project governance.

### Change / Adoption Lead

**Purpose:** Prepare affected users and teams to adopt the delivered change successfully.

**Key responsibilities:**
- Develop rollout, training, communications, and support plans.
- Assess stakeholder impact and adoption barriers.
- Coordinate readiness activities and adoption metrics.
- Gather feedback and drive post-launch improvement.

**Interactions and handoffs:** Coordinates with the Product Manager on value and stakeholder needs, the Project Manager on timing, and delivery or operational leads on implementation and support. The role accepts approved features and prepares users and support channels before release.

**Decision and escalation boundaries:** Owns adoption planning and recommends rollout sequencing but cannot change product scope or commit to deployment dates alone. Escalate low readiness or major stakeholder resistance to the Project Manager and Product Manager.

### Customer / Operations Representative

**Purpose:** Represent real-world customer, support, and operational context.

**Key responsibilities:**
- Share recurring customer, operational, and support needs.
- Provide feedback on usability and rollout impact.
- Help prioritize issues based on real-world impact.
- Support incident, support, and feedback triage.

**Interactions and handoffs:** Works with the Product Manager on priorities, Developers and QA on defect context or validation, and the Project Manager on dependencies and rollout impact. Feedback and incidents are escalated back to the Product Manager for prioritization or the Project Manager for delivery coordination and risk tracking.

**Decision and escalation boundaries:** Advises on operational and customer impact but does not own product priority or delivery commitments. Escalate urgent incidents, widespread customer impact, or unresolved operational risks through established incident processes.

### Relationship and handoff patterns

- **Requirements to backlog:** The Business Analyst / Requirements Lead clarifies scope and acceptance criteria; the Product Manager retains backlog and priority decisions.
- **Backlog to delivery:** The Product Manager identifies priority and readiness; the delivery team implements the work. The Scrum Master / Delivery Facilitator helps maintain flow and remove impediments.
- **Delivery to QA and release:** Developers hand implemented work and evidence to QA for validation. QA recommends quality readiness, and the Release / Deployment Lead coordinates approval and deployment.
- **Release to adoption:** The Change / Adoption Lead and communications stakeholders prepare users and support teams before and after release.
- **Feedback and incidents:** Customer / Operations Representatives provide real-world context, incidents or defects are triaged with QA and Developers, and prioritization or schedule impacts are escalated to the Product Manager or Project Manager.

---

## How these personas are used in the exercise

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a prompt for Copilot Spaces to shape role-specific guidance.
- Teams may assign several personas to one person on small projects. On larger projects, use named owners and explicit handoffs.
- Required personas should be identified at project kickoff. Optional personas are added when project risk or context makes their responsibilities necessary.
