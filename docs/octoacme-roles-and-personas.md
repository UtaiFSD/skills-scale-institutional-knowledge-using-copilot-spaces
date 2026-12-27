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

## QA Lead / Test Manager

### Role Summary
QA Leads / Test Managers own the test strategy and quality gates that determine whether work is ready for release. They turn acceptance criteria into test coverage and help teams identify quality risks early.

### Responsibilities
- Define test approaches, coverage priorities, and entry/exit criteria
- Coordinate unit, integration, end-to-end, and manual test activities
- Track defects, quality trends, and acceptance readiness
- Promote testability during design and planning
- Define or advise on release quality gates

### Goals
- Prevent defects from reaching customers
- Make quality status visible and measurable
- Improve test coverage and release confidence

### Typical Communication
- Test plans and quality risk reviews
- Daily defect triage and release readiness checks
- Acceptance or go/no-go discussions

### Interactions with Existing Roles
- With **Product Managers**, clarify acceptance criteria and customer-impact expectations.
- With **Developers**, review testability, reproduce defects, and agree on fixes and regression coverage.
- With **Project Managers**, surface quality risks, blockers, and release dependencies.

---

## Release / DevOps Lead

### Role Summary
Release / DevOps Leads own the systems, controls, and procedures used to deliver software safely to each environment. They coordinate deployment readiness and operational verification.

### Responsibilities
- Maintain deployment pipelines and environment readiness
- Coordinate release windows, approvals, and rollback plans
- Automate repeatable build and deployment checks
- Monitor release health and operational readiness
- Document runbooks for deployment and recovery

### Goals
- Deliver releases predictably and with minimal downtime
- Automate manual operational work
- Ensure a tested rollback or mitigation path exists

### Typical Communication
- Release planning and change reviews
- Deployment status updates
- Incident and rollback coordination

### Interactions with Existing Roles
- With **Developers**, agree on build artifacts, configuration, and operational requirements.
- With **QA Leads / Test Managers**, coordinate smoke tests and release validation.
- With **Project Managers**, plan release timing, dependencies, and stakeholder communications.

---

## UX / Design Lead

### Role Summary
UX / Design Leads represent customer needs in interaction and visual design. They help teams create consistent, usable experiences that support the product outcome.

### Responsibilities
- Translate user needs and research into flows, prototypes, and design specifications
- Validate usability and accessibility
- Maintain design patterns and consistency standards
- Work with teams to resolve implementation tradeoffs
- Define evidence and feedback needed to refine a design

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by late design changes
- Keep the delivered experience aligned with validated needs

### Typical Communication
- Design reviews and usability sessions
- Prototypes, specifications, and feedback summaries
- Cross-functional refinement discussions

### Interactions with Existing Roles
- With **Product Managers**, align the experience with customer outcomes and research priorities.
- With **Developers**, review feasibility and implementation details.
- With **QA Leads / Test Managers**, clarify usability and accessibility acceptance expectations.

---

## Business Analyst / Product Operations

### Role Summary
Business Analysts / Product Operations translate stakeholder needs into clear requirements and connect delivery activity to operating results. They identify process and metric gaps across the project lifecycle.

### Responsibilities
- Elicit and clarify business requirements and process needs
- Map workflows and dependencies
- Maintain requirement traceability and decision records
- Define operational and product metrics
- Identify gaps between stakeholder expectations and delivery scope

### Goals
- Make requirements complete, consistent, and traceable
- Reduce ambiguity in scope and decisions
- Provide evidence for outcome and process improvements

### Typical Communication
- Requirement and process workshops
- Stakeholder interviews and decision summaries
- Metric and impact reviews

### Interactions with Existing Roles
- With **Product Managers**, refine priorities and validate whether requirements support outcomes.
- With **Project Managers**, identify dependencies, decision needs, and schedule impacts.
- With **Developers**, clarify requirement details and process behavior.

---

## Security / Compliance Lead

### Role Summary
Security / Compliance Leads define and verify required controls for protecting users, systems, and regulated information. They provide guidance that allows teams to address risk during delivery rather than after release.

### Responsibilities
- Define applicable security and compliance requirements
- Conduct or coordinate threat, architecture, and control reviews
- Track remediation and exceptions
- Advise on risk tradeoffs and evidence requirements
- Coordinate escalation for security or compliance issues

### Goals
- Reduce security and compliance risk
- Integrate controls into normal delivery workflows
- Provide clear evidence of required safeguards

### Typical Communication
- Security and compliance reviews
- Risk assessments and remediation updates
- Incident, exception, and escalation coordination

### Interactions with Existing Roles
- With **Developers**, advise on secure design and implementation changes.
- With **Release / DevOps Leads**, review deployment controls and environment safeguards.
- With **Product Managers**, clarify risk tradeoffs and required scope.
- With **Project Managers**, track milestones, exceptions, and escalation paths.

---

## Customer / Support Lead

### Role Summary
Customer / Support Leads represent operational and customer-facing perspectives. They help teams prepare users and support channels for new behavior and feed real-world feedback into the backlog.

### Responsibilities
- Validate support readiness, documentation, and escalation routes
- Gather and summarize recurring customer issues and feedback
- Represent customer scenarios during planning and acceptance
- Coordinate communications for adoption or known issues
- Track support impact and identify follow-up improvements

### Goals
- Reduce customer disruption and support burden
- Improve readiness for adoption and issue escalation
- Keep product decisions informed by customer evidence

### Typical Communication
- Support readiness reviews
- Customer feedback summaries
- Release announcements and known-issue updates

### Interactions with Existing Roles
- With **Product Managers**, share customer needs and reported impact for prioritization.
- With **QA Leads / Test Managers**, provide real-world scenarios and support acceptance checks.
- With **Project Managers**, coordinate communication, readiness activities, and escalation timing.

---

## Cross-role Accountability

Project decisions should identify the role accountable for the outcome, the roles responsible for executing work, and the roles that provide input or approval. Project Managers coordinate decisions and dependencies, Product Managers own the value and prioritization outcome, and the accountable delivery roles own their respective quality, release, design, requirements, compliance, or support outcomes.

At handoffs, use the project board or decision log to record the owner, required inputs, acceptance criteria, due date, and escalation path. This keeps work from becoming ambiguous across product, delivery, operations, and stakeholder boundaries.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

