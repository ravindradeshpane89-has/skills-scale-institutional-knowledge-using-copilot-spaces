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

## Delivery / Technical Leads

### Role Summary
Delivery or Technical Leads guide technical implementation and align the delivery approach across developers and components. They provide technical direction while remaining accountable to the Project Manager and Product Manager for delivery feasibility.

### Responsibilities
- Coordinate technical implementation and sequencing
- Resolve cross-component and integration dependencies
- Participate in planning, design reviews, and code reviews
- Identify technical risks and recommend mitigations
- Help ensure engineering decisions support acceptance criteria and maintainability

### Goals
- Deliver a coherent, reliable technical solution
- Reduce technical debt and integration risk
- Improve engineering predictability across the team

### Typical Communication
- Technical planning and dependency discussions
- Architecture and design reviews
- Risk updates to the Project Manager and Product Manager

### Interactions with existing roles
- Work with **Developers** on implementation, standards, and code reviews
- Clarify delivery trade-offs with the **Product Manager**
- Coordinate schedules and technical dependencies with the **Project Manager**
- Help **QA/Testing** understand integration points and technical acceptance risks
- Engage stakeholders when technical decisions affect scope, schedule, or constraints

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities. They own the operational checklist and help the team deliver production changes safely and consistently.

### Responsibilities
- Maintain the release checklist and deployment coordination plan
- Confirm acceptance criteria, CI, security checks, and smoke tests are complete
- Coordinate staging and production deployments
- Ensure rollback and incident procedures are documented
- Facilitate release verification and stakeholder announcements

### Goals
- Reduce deployment risk and release variability
- Improve observability and rollback readiness
- Deliver predictable, well-communicated releases

### Typical Communication
- Release planning and readiness reviews
- Deployment coordination and status updates
- Post-deployment verification summaries

### Interactions with existing roles
- Coordinate implementation and deployment readiness with **Developers**
- Work with **QA/Testing** on acceptance, smoke testing, and known issues
- Confirm timelines and communication with the **Project Manager**
- Verify release scope and customer impact with the **Product Manager**
- Partner with on-call, support, and stakeholder teams for rollout and rollback communication

---

## UX / Design Leads

### Role Summary
UX or Design Leads represent customer needs in interaction and visual design decisions. They ensure proposed solutions are usable, consistent, and aligned with product outcomes.

### Responsibilities
- Define user experience goals and interaction standards
- Conduct or synthesize user research where applicable
- Create and review designs, prototypes, and usability criteria
- Collaborate on feasibility, scope, and acceptance criteria
- Identify usability risks and recommend improvements

### Goals
- Improve usability, accessibility, and customer satisfaction
- Create consistent experiences across features
- Resolve design ambiguity before implementation

### Typical Communication
- Design reviews and usability sessions
- Requirements and acceptance-criteria workshops
- Feedback and research summaries for product and delivery teams

### Interactions with existing roles
- Partner with the **Product Manager** on customer problems and success criteria
- Work with **Developers** on feasibility and implementation details
- Collaborate with **QA/Testing** on usability and acceptance validation
- Coordinate scope and schedule impacts with the **Project Manager**
- Incorporate stakeholder and user feedback from relevant stakeholder groups

---

## Data / Analytics Leads

### Role Summary
Data or Analytics Leads define and validate how project outcomes are measured. They connect product decisions, delivery activity, and evidence from data and experiments.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate that analytics events and dashboards support decisions
- Analyze experiments, adoption, quality, and usage trends
- Translate findings into recommendations and trade-offs
- Identify measurement risks or gaps

### Goals
- Improve decision quality with reliable evidence
- Ensure outcomes are measurable and tracked
- Detect customer, quality, and adoption issues early

### Typical Communication
- Metrics planning and dashboard reviews
- Experiment and analysis readouts
- Data-informed prioritization discussions

### Interactions with existing roles
- Help the **Product Manager** define success metrics and interpret evidence
- Work with **Developers** to implement telemetry and reporting
- Coordinate reporting and review cadence with the **Project Manager**
- Support **QA/Testing** with quality and operational indicators
- Share findings with stakeholders in concise, decision-oriented updates

---

## Support / Customer Success Liaisons

### Role Summary
Support or Customer Success Liaisons represent customer and operational needs throughout planning, delivery, and release. They communicate feedback and help teams prepare for adoption and support.

### Responsibilities
- Surface customer feedback, support trends, and operational concerns
- Identify user impacts and training or enablement needs
- Support release communications and documentation
- Coordinate incident updates and customer-facing timelines
- Feed recurring issues into prioritization and retrospectives

### Goals
- Improve customer readiness and satisfaction
- Reduce avoidable support volume and escalation
- Connect customer evidence to product and delivery decisions

### Typical Communication
- Customer and support feedback reviews
- Release readiness and enablement briefings
- Incident and post-release communications

### Interactions with existing roles
- Provide customer evidence to the **Product Manager** for roadmap and backlog decisions
- Raise operational risks and dependencies with the **Project Manager**
- Help **Developers** and **QA/Testing** understand real-world usage and support cases
- Coordinate release announcements and known-issue guidance with the **Release Manager**
- Consolidate stakeholder and customer feedback for planning and retrospectives

---

## Security / Compliance Leads

### Role Summary
Security or Compliance Leads ensure projects account for applicable security, privacy, and regulatory requirements. They help teams identify risk early and demonstrate readiness before release.

### Responsibilities
- Define relevant security, privacy, and compliance controls
- Review high-risk designs, integrations, and releases
- Coordinate security assessments and required approvals
- Maintain threat, privacy, or compliance considerations in the risk register
- Advise on remediation and acceptance criteria

### Goals
- Reduce security and compliance exposure
- Integrate controls into normal delivery practices
- Produce clear evidence of risk acceptance and mitigation

### Typical Communication
- Security and compliance reviews
- Risk and control updates
- Release-readiness and incident coordination

### Interactions with existing roles
- Advise **Developers** on secure implementation and remediation
- Help **QA/Testing** define applicable security and compliance validation
- Work with the **Project Manager** to track controls, approvals, and risks
- Partner with the **Product Manager** on scope, trade-offs, and customer commitments
- Escalate significant security or compliance risks to Security on-call and relevant stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign personas when useful to clarify accountability, but avoid duplicating ownership. The named Project Manager, Product Manager, and delivery team retain overall coordination and delivery responsibilities.
