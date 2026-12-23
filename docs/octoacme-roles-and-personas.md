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

## QA / Testing

### Role Summary
QA/Testing validates that implemented behavior meets acceptance criteria and quality standards. The role focuses on test planning and evidence across manual and automated checks, independently of any release coordination performed by a QA/Release Manager.

### Responsibilities
- Define test scenarios and validate acceptance criteria
- Execute manual and automated tests for functional, integration, and end-to-end behavior
- Report defects, quality risks, and gaps in test coverage
- Collaborate on testability and regression coverage during implementation
- Verify fixes and provide evidence of readiness to stakeholders

### Goals
- Detect defects early and reduce production regressions
- Provide clear evidence that customer and acceptance expectations are met
- Improve test coverage and the team's testability practices

### Typical Communication
- Test plans and test status
- Defect reports and regression evidence
- Acceptance or go/no-go quality feedback

### Interactions with Existing Roles
- With **Developers:** Clarify acceptance behavior, reproduce defects, and verify fixes while Developers retain responsibility for implementation and unit testing.
- With **Product Managers:** Validate that test scenarios reflect customer outcomes and agreed acceptance criteria.
- With **Project Managers:** Report quality risks, test milestones, and unresolved defects so they are included in delivery planning.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators protect team focus and improve the reliability of the delivery process. They facilitate agreed ceremonies, remove impediments, and help the team inspect and improve its way of working.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other team ceremonies
- Identify and remove blockers that the team can resolve through facilitation
- Coach teams on backlog readiness, work-in-progress limits, and iterative delivery
- Surface delivery patterns and recurring impediments for continuous improvement
- Help teams maintain transparent progress and realistic commitments

### Goals
- Improve delivery flow and reduce avoidable interruptions
- Build a self-managing team with clear working agreements
- Convert recurring blockers into resolved process or dependency improvements

### Typical Communication
- Daily facilitation and impediment follow-up
- Sprint or iteration planning and retrospective notes
- Delivery trend and continuous-improvement updates

### Interactions with Existing Roles
- With **Project Managers:** Coordinate on dependencies, risks, timelines, and escalations; the facilitator owns team-level flow while the Project Manager maintains broader delivery coordination.
- With **Product Managers:** Help surface trade-offs between scope, capacity, and sprint commitments while preserving the Product Manager's prioritization authority.
- With **Developers:** Coach work breakdown and blocker resolution, and ensure technical dependencies are visible rather than acting as the implementation owner.

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers represent customer needs and usability in product decisions. They turn user evidence into flows, prototypes, and acceptance considerations that reduce the risk of building the wrong solution.

### Responsibilities
- Plan and conduct user research or usability studies
- Translate findings into personas, journey maps, flows, and design recommendations
- Create accessible, testable interface designs and interaction specifications
- Validate designs and prototypes with users and delivery teams
- Track unresolved usability risks and usability outcomes

### Goals
- Improve usability, accessibility, and customer confidence
- Base product decisions on observed customer behavior and validated evidence
- Catch experience risks before costly implementation

### Typical Communication
- Research plans and usability findings
- Design reviews and prototype walkthroughs
- Accessibility and acceptance criteria feedback

### Interactions with Existing Roles
- With **Product Managers:** Define the customer problem, recommend evidence-based outcomes, and contribute user-focused acceptance criteria.
- With **Developers:** Clarify interaction behavior and implementation constraints during design and review while remaining available for refinements.
- With **QA/Testing:** Provide testable interaction specifications and usability acceptance scenarios, and incorporate QA feedback from manual or accessibility checks.
- With **Project Managers:** Communicate research and design milestones, dependencies, and risks so they are included in planning.

---

## QA / Release Managers

### Role Summary
QA and Release Managers coordinate quality evidence and release readiness. They ensure acceptance criteria are testable, release gates are understood, and the team has a clear decision point before and after deployment.

### Responsibilities
- Define and maintain the test strategy and quality gates
- Coordinate unit, integration, end-to-end, and manual test coverage
- Verify acceptance criteria and escalate quality risks
- Manage release checklists, communications, and go/no-go readiness
- Coordinate post-release verification and follow-up

### Goals
- Prevent unresolved defects and release gaps
- Provide consistent, evidence-based release decisions
- Improve test coverage and confidence between releases

### Typical Communication
- Test plans and defect status
- Release readiness reviews
- Post-deployment verification summaries

### Interactions with Existing Roles
- With **Developers:** Define testable behavior, review defects, and plan automation or fixes collaboratively.
- With **QA/Testing:** Coordinate test evidence and release gates while the QA/Testing role remains responsible for scenario validation and defect verification.
- With **Project Managers:** Report quality and release risks, dependencies, and readiness against the release plan.
- With **Product Managers:** Confirm that acceptance criteria represent intended customer outcomes and communicate any scope-quality trade-offs.
- With **Stakeholders and Support:** Communicate readiness decisions, known issues, migration steps, and post-release verification expectations.

---

## DevOps / Platform Engineers

### Role Summary
DevOps and Platform Engineers provide reliable delivery infrastructure and operational capabilities. They make CI/CD, environments, monitoring, and deployment practices safe and repeatable.

### Responsibilities
- Build and maintain CI/CD pipelines and deployment automation
- Provide stable development, test, staging, and production environments
- Establish logging, metrics, alerting, and operational dashboards
- Support capacity, resilience, backup, rollback, and recovery planning
- Define infrastructure and operational requirements with delivery teams

### Goals
- Reduce lead time and deployment risk
- Improve availability and operational visibility
- Make repeatable delivery and recovery a team capability

### Typical Communication
- Pipeline and environment status
- Deployment and rollback plans
- Service health, alerts, and infrastructure risks

### Interactions with Existing Roles
- With **Developers:** Provide self-service tooling and review deployment, observability, and operational requirements for implemented features.
- With **QA / Release Managers:** Supply reliable test environments and delivery evidence and support production smoke tests.
- With **QA/Testing:** Provide environments and pipeline diagnostics that make functional and end-to-end validation reproducible.
- With **Project Managers:** Identify infrastructure dependencies, implementation risks, release windows, and required mitigation work.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads help teams identify and manage security, privacy, and regulatory risks throughout delivery. They set controls and provide guidance while teams retain responsibility for secure implementation.

### Responsibilities
- Define applicable security and compliance requirements
- Conduct threat and control reviews for designs and releases
- Coordinate scanning, remediation, and risk acceptance
- Support incident response and audit evidence
- Promote secure development and operational practices

### Goals
- Reduce preventable security and compliance exposure
- Resolve high-risk findings before release
- Maintain clear, reviewable evidence of risk decisions

### Typical Communication
- Security assessments and remediation plans
- Compliance and privacy reviews
- Incident and audit updates

### Interactions with Existing Roles
- With **Developers:** Provide secure design guidance and prioritize remediation findings with implementation owners.
- With **DevOps / Platform Engineers:** Define infrastructure controls and validate automation, secrets management, monitoring, and incident readiness.
- With **QA/Testing:** Clarify security acceptance scenarios and review test evidence for required controls or remediation.
- With **Product and Project Managers:** Explain risk impact and delivery trade-offs and help document decisions or accepted exceptions.

---

## Support / Customer Success Representatives

### Role Summary
Support and Customer Success Representatives connect delivery teams with customer experience and adoption feedback. They help prioritize real customer needs and prepare users for releases.

### Responsibilities
- Share recurring support issues and customer impact data
- Reproduce defects and provide release and migration feedback
- Communicate known issues and support implications
- Participate in release readiness and customer enablement planning
- Track adoption issues and feedback after launch

### Goals
- Reduce customer friction and repeat incidents
- Ensure support teams are ready for new or changed functionality
- Feed validated customer evidence into product and delivery decisions

### Typical Communication
- Customer impact summaries and defect reports
- Release notes, known issues, and enablement updates
- Adoption and feedback trends

### Interactions with Existing Roles
- With **Product Managers:** Provide customer evidence for prioritization and validate whether outcomes address observed needs.
- With **Developers:** Supply reproducible reports and clarify customer impact while Developers determine and deliver the fix.
- With **QA / Release Managers:** Review expected customer scenarios, known issues, support readiness, and post-release verification.
- With **QA/Testing:** Share reproducible customer defects and validate that fixes resolve the reported experience in support scenarios.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

