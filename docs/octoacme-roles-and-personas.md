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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators support team flow, reinforce working agreements, and help the team continuously improve delivery practices.

### Responsibilities
- Facilitate ceremonies, planning, and retrospectives
- Identify and remove team-level impediments
- Coach the team on backlog readiness, flow, and accountability
- Make risks and dependencies visible without taking over delivery ownership

### Goals
- Improve predictable team flow and cycle time
- Encourage self-management and psychological safety
- Continuously reduce recurring process friction

### Typical Communication
- Daily standups and sprint or iteration planning
- Retrospectives and working-group discussions
- Delivery flow and impediment summaries

### Interactions with Existing Roles
- With Project Managers, coordinate on cross-team dependencies and delivery risks.
- With Product Managers, promote backlog readiness while preserving the Product Manager's prioritization authority.
- With Developers and QA/Testing, remove blockers and reinforce shared commitments to the Definition of Done.

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent customer needs in the product experience and turn research and product intent into usable, testable designs.

### Responsibilities
- Lead user research, experience strategy, and design quality
- Create interaction flows, prototypes, and accessibility guidance
- Translate customer evidence into design requirements and acceptance expectations
- Participate in design reviews and usability validation

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or untested experiences
- Keep designs aligned with product outcomes

### Typical Communication
- Design critiques and usability sessions
- Discovery workshops with Product Managers and stakeholders
- Design handoffs, implementation reviews, and acceptance discussions

### Interactions with Existing Roles
- With Product Managers, clarify problem statements and customer outcomes.
- With Developers, assess feasibility and provide implementation-ready design guidance.
- With QA/Testing, define usability and accessibility acceptance expectations.
- With Project Managers, communicate design dependencies, decisions, and review timing.

---

## DevOps / Site Reliability Engineers

### Role Summary
DevOps and Site Reliability Engineers help teams deliver and operate reliable, observable, and securely deployable systems.

### Responsibilities
- Improve deployment automation and environment consistency
- Define service-level objectives, monitoring, and alerting
- Support capacity, resilience, and operational readiness
- Participate in incident response and root-cause follow-up

### Goals
- Reduce deployment risk and recovery time
- Improve reliability and observability
- Automate repeatable operational work

### Typical Communication
- Operational readiness and release reviews
- SLO, incident, and post-incident discussions
- Runbooks and deployment documentation

### Interactions with Existing Roles
- With Developers, improve operability, telemetry, and failure recovery.
- With QA/Testing, define and validate performance, resilience, and release checks.
- With Project Managers, identify operational readiness and release risks.
- With Security Leads, apply controls and coordinate incident prevention.

---

## Security Leads / Security Engineers

### Role Summary
Security Leads and Security Engineers define and validate security requirements and help teams reduce and respond to security risk.

### Responsibilities
- Coordinate threat modeling and security reviews
- Define security requirements and remediation priorities
- Support security testing and secure implementation practices
- Assist with security incident triage and escalation

### Goals
- Reduce security exposure across the delivery lifecycle
- Enable consistent, evidence-based security decisions
- Improve timely remediation and incident response

### Typical Communication
- Threat-model and security-review sessions
- Vulnerability, remediation, and risk reports
- Security incident coordination

### Interactions with Existing Roles
- With Developers, review designs and implementation for security risks.
- With QA/Testing, align security test coverage with acceptance criteria.
- With Project Managers, track remediation and escalate exceptions or blocking risks.
- With DevOps/SRE, coordinate secure delivery controls and operational incident handling.

---

## Release Managers / Deployment Coordinators

### Role Summary
Release Managers and Deployment Coordinators make releases repeatable and ensure that readiness, approvals, rollback, and communication are complete.

### Responsibilities
- Coordinate release schedules and deployment windows
- Verify release gates, dependencies, and rollback plans
- Facilitate go/no-go decisions and release communications
- Maintain release records and post-deployment follow-up

### Goals
- Reduce failed or improperly communicated releases
- Improve release predictability and rollback readiness
- Provide a clear, auditable release process

### Typical Communication
- Release-readiness reviews and go/no-go meetings
- Deployment plans, release notes, and status updates
- Rollback and post-deployment verification summaries

### Interactions with Existing Roles
- With Project Managers, align schedules, stakeholder communication, and delivery risks.
- With Developers and DevOps/SRE, confirm implementation, automation, and deployment execution.
- With QA/Testing, verify acceptance, smoke test, and sign-off requirements.
- With Support/Operations Leads, prepare customer and operational go-live support.

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent customer-impact, operational readiness, and the operational feedback needed to improve the product.

### Responsibilities
- Prepare support processes, documentation, and escalation routes
- Gather recurring issues and customer-impact trends
- Participate in incident communication and coordination
- Feed operational feedback into prioritization and improvement work

### Goals
- Improve customer support readiness and response quality
- Reduce repeated operational issues
- Keep incident and release communication accurate

### Typical Communication
- Support-readiness reviews and incident updates
- Customer-impact summaries and escalation reports
- Recurring-issue and feedback reviews

### Interactions with Existing Roles
- With Product Managers, share customer needs and recurring issues for prioritization.
- With Developers, provide reproduction evidence and coordinate fixes.
- With DevOps/SRE, participate in operational triage and recovery.
- With Project Managers, contribute stakeholder and customer-impact updates.

---

## Data Analysts / Data and Analytics Leads

### Role Summary
Data Analysts and Analytics Leads ensure that project outcomes are measurable, evidence is trustworthy, and decisions are informed by data.

### Responsibilities
- Define measurement plans and success-metric baselines
- Validate instrumentation and analysis methods
- Report delivery and product outcomes
- Support experiments and post-release evaluation

### Goals
- Make success criteria measurable and verifiable
- Improve the quality and consistency of project reporting
- Connect data findings to actionable decisions

### Typical Communication
- Metric definitions and dashboard reviews
- Experiment and evaluation readouts
- Product and delivery outcome updates

### Interactions with Existing Roles
- With Product Managers, refine success metrics and interpret customer and product outcomes.
- With Developers and DevOps/SRE, specify instrumentation and validate telemetry.
- With Project Managers, provide evidence for status, risk, and milestone decisions.
- With UX/Design Leads, evaluate usability research and experiment results.

---

## Business Stakeholders / Sponsors

### Role Summary
Business Stakeholders and Sponsors provide organizational context, confirm strategic alignment, and support decisions that affect scope or project outcomes.

### Responsibilities
- Clarify business needs, constraints, and success expectations
- Resolve high-impact priority or funding decisions
- Support cross-organizational alignment and escalation
- Review outcomes and approve major tradeoffs when required

### Goals
- Ensure delivery remains aligned with business strategy
- Accelerate decisions that unblock significant delivery work
- Maintain sponsorship and organizational support

### Typical Communication
- Milestone and executive status reviews
- Decision and escalation meetings
- Sponsor briefings and approval checkpoints

### Interactions with Existing Roles
- With Project Managers, resolve scope, schedule, resource, and risk decisions.
- With Product Managers, align outcomes, prioritization, and investment.
- With Developers and UX/Design Leads, provide business context for major tradeoffs.
- With the delivery team, confirm approvals and reinforce the project's success measures.

---

## Role Interaction Guide

| Activity | Primary accountability | Key contributors |
|---|---|---|
| Discovery and customer outcomes | Product Manager | UX/Design Lead, Data Analyst, Business Sponsor |
| Backlog and prioritization | Product Manager | Project Manager, Scrum Master, UX/Design Lead |
| Implementation | Developers | UX/Design Lead, DevOps/SRE, Security Engineer |
| Quality and acceptance | QA/Testing | Developers, UX/Design Lead, Security Engineer |
| Release readiness | Release Manager | Project Manager, QA/Testing, DevOps/SRE |
| Production operations | DevOps/SRE | Developers, Support/Operations Lead, Security Engineer |
| Incident response | DevOps/SRE | Security Engineer, Developers, Support/Operations Lead |
| Outcomes and metrics | Data Analyst | Product Manager, UX/Design Lead |
| Stakeholder escalation | Project Manager | Business Sponsor, Product Manager |

This table indicates typical accountability and should be adapted for the project's size, governance, and team structure.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

