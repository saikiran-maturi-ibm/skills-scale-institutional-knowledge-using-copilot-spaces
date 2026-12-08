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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master / Delivery Facilitator helps the delivery team maintain flow, follow agreed ceremonies, remove impediments, and improve continuously.

### Responsibilities
- Facilitate standups, planning, reviews, retrospectives, and other agreed ceremonies
- Identify and remove or escalate team-level impediments
- Coach the team on incremental delivery, healthy work practices, and continuous improvement
- Maintain visibility into team flow, blockers, and unplanned work
- Partner with the Project Manager on planning, risks, dependencies, and escalations

### Goals
- Improve predictable delivery and team flow
- Reduce avoidable blocker duration and meeting overhead
- Strengthen psychological safety and continuous improvement

### Interactions and Handoffs
- Works with **Developers** and **QA/Testing** on flow, blocked work, and acceptance readiness.
- Coordinates with the **Project Manager** on delivery risks and cross-team escalations.
- Supports the **Product Manager** by keeping backlog discussions and ceremonies focused on actionable outcomes.
- Escalates unresolved organizational impediments or cross-team dependencies through the Project Manager.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager / Release Coordinator owns release readiness and coordinates scheduling, validation, deployment, communication, and rollback across contributors.

### Responsibilities
- Maintain the release calendar and deployment checklist
- Coordinate go/no-go decisions and cross-team readiness
- Track release dependencies, approvals, smoke tests, rollback plans, and release notes
- Coordinate deployment activities with engineering and operational teams
- Facilitate post-deployment verification and release communication

### Goals
- Reduce release risk and deployment surprises
- Improve readiness, observability, and rollback confidence
- Provide clear ownership for release gates and handoffs

### Interactions and Handoffs
- Partners with the **Project Manager** on milestones, windows, dependencies, and stakeholder updates.
- Works with **Developers** and **QA/Testing** to confirm code readiness, validation, and acceptance criteria.
- Coordinates with **Compliance/Security Lead** where approvals or control evidence are required.
- Hands off rollout status and operational concerns to Support/Operations and the Change/Adoption Lead.
- Escalates missed gates or critical release failures through the Project Manager and incident process.

---

## Business Analyst / Requirements Lead

### Role Summary
The Business Analyst / Requirements Lead turns stakeholder needs into clear, traceable, testable requirements and maintains alignment from discovery through acceptance.

### Responsibilities
- Facilitate discovery and requirements elicitation
- Translate business needs into scoped, testable requirements and acceptance criteria
- Maintain traceability between needs, backlog items, tests, and outcomes
- Clarify ambiguities and resolve priority or scope questions
- Support impact analysis for changes and dependencies

### Goals
- Improve requirement quality and traceability
- Reduce rework caused by ambiguous or missing scope
- Keep stakeholder needs connected to delivery decisions

### Interactions and Handoffs
- Partners with the **Product Manager** on outcomes, prioritization, scope, and success measures.
- Works with **Stakeholders** to discover needs and confirm decisions or trade-offs.
- Hands off refined requirements to **Developers** and **QA/Testing** and remains available to clarify edge cases.
- Coordinates with the **Project Manager** on dependency and scope impacts.
- Escalates unresolved requirements or priority conflicts to the Product Manager and relevant stakeholders.

---

## Change / Adoption Lead

### Role Summary
The Change / Adoption Lead plans organizational readiness and helps users understand, adopt, and realize value from delivered changes.

### Responsibilities
- Assess stakeholder and user impact
- Plan communications, training, enablement, and adoption measures
- Coordinate rollout readiness with operational and support teams
- Collect adoption feedback and identify follow-up changes
- Track adoption outcomes against project success measures

### Goals
- Improve stakeholder readiness and user adoption
- Reduce rollout disruption and support demand
- Ensure delivered features create measurable benefit

### Interactions and Handoffs
- Partners with the **Product Manager** to frame customer and business benefits.
- Coordinates rollout milestones with the **Project Manager** and **Release Manager / Release Coordinator**.
- Works with **Stakeholders**, Support/Operations, and training teams on communication and enablement.
- Hands adoption findings back to the Product Manager and delivery team for prioritization and iteration.
- Escalates low readiness or significant adoption risk through the Project Manager and stakeholder channels.

---

## Compliance / Security Lead

### Role Summary
The Compliance / Security Lead identifies applicable controls and security requirements, coordinates assurance activities, and supports risk-based approval decisions.

### Responsibilities
- Identify applicable compliance, privacy, and security obligations
- Review project risks and required mitigations or evidence
- Coordinate security reviews, audits, and approvals
- Advise on secure design, implementation, and testing expectations
- Track unresolved control gaps and acceptable-risk decisions

### Goals
- Reduce compliance and security risk
- Ensure required controls and evidence are planned early
- Enable documented, timely, risk-based decisions

### Interactions and Handoffs
- Works with the **Project Manager** to place reviews and approvals on the plan and risk register.
- Advises **Developers** and **QA/Testing** on controls, threat considerations, testing, and evidence.
- Partners with the **Release Manager / Release Coordinator** on release gates and required approvals.
- Coordinates unresolved risk or exceptions with the Product Manager, Sponsor, and relevant stakeholders.
- Escalates critical vulnerabilities or compliance failures through the security incident and sponsor escalation paths.

---

## Responsibility Matrix

The matrix summarizes typical primary ownership; it does not replace formal planning or a project-specific RACI.

| Accountability area | Primary role | Key collaborators / handoffs |
|---|---|---|
| Product outcomes and prioritization | Product Manager | Stakeholders, Business Analyst, Project Manager, Developers |
| Delivery plan, risks, and reporting | Project Manager | Scrum Master, Product Manager, Release Manager, Compliance/Security Lead |
| Team facilitation and impediment removal | Scrum Master / Delivery Facilitator | Developers, QA/Testing, Project Manager |
| Software implementation and testability | Developers | Product Manager, Business Analyst, QA/Testing, Compliance/Security Lead |
| Requirements discovery and traceability | Business Analyst / Requirements Lead | Product Manager, Stakeholders, Developers, QA/Testing |
| Release readiness and deployment | Release Manager / Release Coordinator | Project Manager, Developers, QA/Testing, Support/Operations |
| Organizational readiness and adoption | Change / Adoption Lead | Product Manager, Project Manager, Stakeholders, Support/Operations |
| Compliance and security assurance | Compliance / Security Lead | Project Manager, Developers, QA/Testing, Release Manager |
| Quality and acceptance validation | QA/Testing | Developers, Business Analyst, Product Manager, Release Manager |

## Handoff and Escalation Principles

- **Named ownership:** Every workstream and decision should have one accountable owner, even when many roles contribute.
- **Clear handoffs:** Work transitions should include acceptance criteria, dependencies, evidence, and the next decision or action owner.
- **Early escalation:** Delivery, release, security, or adoption risks should be surfaced before they become blockers.
- **Escalation path:** Use team-level triage first, then involve the Project Manager and Product Lead, with Sponsor escalation for business-impacting issues.
- **Security escalation:** Follow the dedicated security incident runbook and notify Security on-call for security incidents.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
