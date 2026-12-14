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

## Engineering Leads / Technical Leads

### Role Summary
Engineering Leads set technical direction, guide architectural decisions, and help delivery teams understand technical risk and capacity.

### Responsibilities
- Establish and communicate technical direction and design principles
- Lead architectural decisions and evaluate significant trade-offs
- Identify technical risks, dependencies, and capacity constraints
- Coordinate technical estimates and implementation approaches across teams
- Mentor Developers and promote maintainable, observable solutions

### Goals
- Deliver scalable, reliable, and maintainable systems
- Surface technical dependencies and feasibility concerns early
- Keep implementation aligned with architectural standards

### Typical Communication
- Architecture and technical design reviews
- Planning discussions with the Project and Product Managers
- Engineering risk reviews and delivery-team technical syncs

### Interaction with Existing Personas
- Partners with the **Product Manager** on technical trade-offs and delivery options
- Works with the **Project Manager** on feasibility, sequencing, risks, and team capacity
- Reviews and unblocks **Developers**, while remaining accountable for implementation quality through the established engineering process
- Coordinates with QA, Release, Operations, and Security roles on cross-cutting requirements

### Project-Stage Involvement
- **Initiation and planning:** advise on feasibility, architecture, estimates, and major risks
- **Execution:** guide design decisions, remove technical blockers, and monitor technical quality
- **Release:** confirm technical readiness and rollback considerations
- **Retrospective:** identify systemic technical lessons and improvement actions

---

## QA Leads / Test Managers

### Role Summary
QA Leads own the test strategy and quality gates, making quality expectations visible throughout delivery.

### Responsibilities
- Define test strategy, coverage expectations, and quality gates
- Coordinate acceptance, integration, regression, and end-to-end testing
- Advise on test environments, data, automation, and defect priorities
- Track quality risks and release-readiness evidence
- Improve testability and shared quality practices

### Goals
- Detect meaningful defects before release
- Maintain consistent, measurable quality standards
- Provide clear and timely release-quality signals

### Typical Communication
- Test planning and defect triage
- Quality-readiness reviews with the Project Manager
- Testability discussions with Developers and Engineering Leads

### Interaction with Existing Personas
- Works with **Developers** on testability, automation, and defect resolution
- Aligns acceptance coverage with the **Product Manager's** success criteria
- Provides quality status and risks to the **Project Manager**, who coordinates readiness and escalation
- Coordinates security testing with the Security Lead and deployment validation with the Release Manager

### Project-Stage Involvement
- **Initiation and planning:** contribute quality, test-data, and environment requirements
- **Execution:** coordinate testing activities and defect resolution
- **Release:** verify acceptance and regression evidence against quality gates
- **Retrospective:** recommend quality-process improvements

---

## Release Managers / Delivery Leads

### Role Summary
Release Managers coordinate planned deployments and the evidence needed to release safely.

### Responsibilities
- Coordinate deployment windows and release sequencing
- Maintain release checklists, notes, approvals, and evidence
- Ensure rollback and incident-mitigation plans are ready
- Communicate release status to affected teams and stakeholders
- Track incomplete work and release dependencies

### Goals
- Make releases predictable and observable
- Minimize deployment risk and customer disruption
- Ensure stakeholders receive accurate release communication

### Typical Communication
- Release-readiness reviews and go/no-go coordination
- Deployment status updates and stakeholder announcements
- Rollback and incident handoffs

### Interaction with Existing Personas
- Aligns with the **Project Manager** on schedule, dependencies, and readiness
- Coordinates technical deployment details with **Engineering and Developers**
- Confirms quality evidence with the **QA Lead**
- Works with Operations and Support on production readiness and with the Security Lead on required controls
- Uses **Product Manager** priorities to communicate scope and customer impact

### Project-Stage Involvement
- **Initiation and planning:** identify deployment constraints, environments, and release milestones
- **Execution:** maintain release evidence and coordinate dry runs
- **Release:** run or coordinate the release process and post-deploy verification
- **Retrospective:** document release lessons and improve the release checklist

---

## Support / Operations Representatives

### Role Summary
Support and Operations Representatives represent production readiness, supportability, and the operational experience of users.

### Responsibilities
- Contribute service, monitoring, runbook, and support requirements
- Review known issues and operational risks before release
- Prepare support teams for new behavior or incidents
- Provide incident, service, and customer feedback to delivery teams
- Help route production issues to the appropriate owners

### Goals
- Improve production stability and supportability
- Reduce time to detect, understand, and resolve incidents
- Feed operational and customer insight back into prioritization

### Typical Communication
- Operational-readiness reviews
- Incident updates and handoffs
- Support and user-feedback summaries

### Interaction with Existing Personas
- Partners with **Engineering and Developers** on monitoring, runbooks, diagnostics, and remediation
- Shares operational evidence and user impact with the **Product Manager** for prioritization
- Alerts the **Project Manager** to release or operational blockers
- Works with the QA Lead on production scenarios and the Release Manager on go-live and rollback readiness
- Escalates security concerns to the Security Lead

### Project-Stage Involvement
- **Initiation and planning:** identify operational constraints and support needs
- **Execution:** review observability and support preparation
- **Release:** participate in readiness checks and post-deploy verification
- **Retrospective:** contribute incident, support, and user-impact findings

---

## Security Leads

### Role Summary
Security Leads establish security requirements and review criteria, and help teams identify and mitigate threats.

### Responsibilities
- Define applicable security requirements and review criteria
- Advise on threat models, vulnerabilities, and mitigations
- Coordinate security reviews and remediation priorities
- Monitor security findings and approved exceptions
- Guide incident escalation for security concerns

### Goals
- Reduce security risk throughout the delivery lifecycle
- Ensure security findings have clear owners and completion paths
- Preserve consistent, risk-based security decisions

### Typical Communication
- Threat modeling and security review sessions
- Vulnerability triage and remediation planning
- Security incident escalation and guidance

### Interaction with Existing Personas
- Works with **Engineering Leads and Developers** to integrate controls and remediate findings
- Partners with the **QA Lead** on security test coverage and scanning
- Advises the **Project Manager** on security risks, dependencies, and release gates
- Coordinates with the **Release Manager** on approvals, evidence, and mitigations
- Alerts Operations and Support to relevant production risks or incident procedures

### Project-Stage Involvement
- **Initiation and planning:** identify security constraints, requirements, and threat areas
- **Execution:** review designs and findings and advise on remediation
- **Release:** confirm required security gates and exceptions
- **Retrospective:** identify recurring risks and prevention actions

---

## Stakeholder / Sponsor Liaisons

### Role Summary
Stakeholder and Sponsor Liaisons clarify priorities and decisions for groups represented by sponsors or other affected stakeholders.

### Responsibilities
- Clarify sponsor priorities, constraints, and decision criteria
- Coordinate approvals and timely stakeholder decisions
- Communicate stakeholder commitments and changes
- Help surface cross-group impacts and unresolved dependencies
- Represent stakeholder concerns to project leadership

### Goals
- Keep sponsor decisions visible and traceable
- Maintain alignment across affected stakeholder groups
- Resolve priority or approval issues before they become delivery blockers

### Typical Communication
- Sponsor and stakeholder briefings
- Decision and approval tracking
- Escalations involving cross-group commitments or constraints

### Interaction with Existing Personas
- Aligns with the **Product Manager** on outcomes, scope, and trade-offs
- Gives the **Project Manager** clear decision owners, approval status, and stakeholder dependencies
- Provides context to Engineering and QA about sponsor constraints without replacing delivery ownership
- Works with the Release Manager on timing, impact, and stakeholder communication

### Project-Stage Involvement
- **Initiation:** confirm priority, sponsorship, success expectations, and approval boundaries
- **Planning:** resolve cross-group commitments and dependency decisions
- **Execution:** provide timely decisions and communicate changing constraints
- **Release:** support approvals and stakeholder announcements
- **Retrospective:** confirm whether outcomes and stakeholder expectations were met

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

