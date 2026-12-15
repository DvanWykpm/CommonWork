# CW-005 — Build CloseLoop MVP

**Status:** In progress  
**Priority:** P1  
**Lead:** Founder Office  
**Departments:** All seven  
**Founder instruction:** Start CloseLoop and swarm it hard until MVP.

## Objective
Build and verify a usable MVP for the CloseLoop revenue desk, then prepare a controlled validation pilot. The first product is a local-first prototype supporting the workflow from customer and job records to invoice tracking and follow-up.

## Product hypothesis
Small owner-managed service businesses may pay for a managed administrative workflow that reduces forgotten quote follow-ups, completed-but-uninvoiced jobs and overdue-payment admin. The prototype should support that service before attempting to become a full field-service SaaS platform.

## Department workstreams
- Research & Intelligence: refine the segment, interview questions, competitor map and evidence register.
- Business Strategy: positioning, service offer, target customer, pricing tests and go/no-go criteria.
- Product & Technology: usable prototype, data model, reliability, privacy, backup and deployment.
- Creative & Design: clear identity, usable mobile-first interface and plain-language workflow.
- Finance & Commercial: delivery-time model, price sensitivity, contribution economics and pilot measurement.
- Marketing & Distribution: customer discovery channels, landing-page copy and referral hypotheses; no publishing or outreach without approval.
- Operations & QA: SOP, onboarding checklist, issue log, test plan, data controls and pilot readiness.

## Current MVP scope
- Customer register.
- Job and quote pipeline.
- Completed-job-to-invoice workflow.
- Invoice status and overdue visibility.
- Follow-up queue with owner-reviewed message drafts.
- JSON backup/restore and CSV export.
- Fictional demo data.

## Not in scope yet
Authentication, cloud database, team roles, live WhatsApp or email sending, accounting/payment integrations, AI automation, paid infrastructure, multi-tenant SaaS and real customer data.

## Acceptance criteria
1. Core workflows function without a paid API or subscription.
2. JavaScript passes syntax validation and core UI paths are manually exercised before calling the MVP verified.
3. Data can be exported and restored.
4. Limitations and privacy risks are visible in the product.
5. No external message is sent and no customer account is changed without approval.
6. At least two target users can complete the core workflow in a supervised usability test before product scope expands.

## Dependencies and access
- Public browser research is available through the research workflow.
- GitHub repository writes are limited to reviewed project branches until merge.
- Gmail and Google Calendar can be connected by the founder if desired; suggestions have been issued but connection is not confirmed.
- Google Drive connector is unavailable in the current workspace. WhatsApp and accounting connectors require separate capability discovery and explicit connection.
- Browser and account access is not automatically granted to each specialist role. Use only confirmed, authorised tools and minimum required scopes.

## Approval boundaries
No customer outreach, public launch, paid plan, external communication, live customer data, or production credential use without explicit founder approval.
