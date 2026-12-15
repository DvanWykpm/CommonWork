# CW-004 — Venture Discovery Report

**Prepared:** 15 December 2026  
**Status:** In review — founder decision required  
**Market lens:** South Africa, with Cape Town as a practical first test location  
**Capital constraint:** R0  
**Decision:** Test a managed back-office service before building software.

## 1. Executive recommendation

### Provisional concept: CloseLoop — the admin desk behind the work

**One-line proposition:** CloseLoop helps small service businesses keep every customer job moving from enquiry to quote, completed work, invoice and payment follow-up, using the tools they already have.

The first version is not an app. It is a tightly scoped, human-operated admin service supported by simple free tools and repeatable workflows.

**Initial customer hypothesis:** owner-managed cleaning and property-maintenance contractors with roughly 1–5 workers, recurring client sites, regular WhatsApp enquiries and no dedicated office administrator.

**Problem hypothesis:** the owner is busy delivering the service, while enquiries, quote follow-ups, job completion evidence, invoice dispatch and payment reminders are handled inconsistently across WhatsApp, paper and spreadsheets. This can create lost work, slow invoicing and delayed cash collection.

**Why this wedge:** South African evidence identifies cash flow and late payment as persistent SME problems. At the same time, the market already has multiple field-service software products. The opportunity is therefore not another generic job-management app; it is helping a narrow customer segment implement and maintain a reliable admin process.

This is an opportunity hypothesis, not validated customer demand.

## 2. Opportunity hypotheses considered

| Opportunity | Problem | Commercial angle | Main weakness | Decision |
|---|---|---|---|---|
| A. Managed job-to-payment admin desk | Small service operators lose track of quotes, job records, invoices and follow-ups | Setup fee plus monthly admin support | Existing software competition; labour-intensive delivery | **Advance to validation** |
| B. Funding and tender-readiness support for micro businesses | Application processes and requirements are confusing, time-consuming and fragmented | Fixed-fee readiness pack and document organisation | Irregular demand, trust barrier, accuracy/liability risk, many free support channels | Keep as reserve |
| C. WhatsApp sales and order admin for informal retailers | Customer orders and follow-ups are scattered across chats and manual records | Setup plus recurring support | Highly price-sensitive segment; operational volume and integrations may become complex | Do not prioritise yet |

## 3. Evidence and market signals

### Demand-side signals

- Xero's 2025 State of South African Small Business report, as summarised by BusinessTech Africa, reported 46% of surveyed businesses struggling with late payments and 41% facing cash-flow issues. Source: https://www.businesstechafrica.co.za/article/the-state-of-south-african-small-business-2025
- The OECD's 2026 South Africa SME financing profile reports that digital payments are widely used, while operational digital tools remain underused; it reports 50% of MSMEs have internet access, 49% a social media presence and 32% a website. Source: https://www.oecd.org/en/publications/financing-smes-and-entrepreneurs-2026_075d8058-en/full-report/south-africa_d2ccfda6.html
- A November 2026 report on Visa's Pay and Get Paid research says only four in ten surveyed South African SMEs use an integrated solution connecting payments to wider business management; 27% report difficulty tracking outstanding invoices and 27% keeping financial records organised. Source: https://it-online.co.za/2026/11/10/smes-need-to-integrate-digital-payments-with-business-ops-to-reap-benefits/
- A 2025 Standard Bank study reported WhatsApp was used by 74% of surveyed informal businesses as a marketing and communication tool. Source: https://www.businessday.co.za/bt/business-and-economy/2025-10-19-whatsapps-the-top-tool-for-township-businesses/

These findings are directional, not proof that the proposed target segment will buy this service. Survey samples and definitions differ.

### Competitive reality

There is already direct software competition in South Africa:

- JobCard: jobs, invoices, payments and customer records — https://job-card.co.za/
- JobOS: job management, quotes, invoices and follow-ups — https://jobos.pro/
- Billable: job tracking, quotes, invoicing and WhatsApp sharing — https://mybillable.co.za/
- Operlio: jobs, schedules, quotes and invoices, with a free tier — https://app.operlio.io/south-africa
- Tembaro: job cards, quoting and invoicing, with a published R125/month starter plan — https://tembaro.com/
- SimpleApps Field: field-service workflows and accounting integrations — https://www.simpleapps.co.za/field/

**Implication:** Do not compete by recreating these features. Compete on setup, adoption, process discipline and recurring administrative execution for owners who do not want to run the admin themselves.

## 4. The proposed offer

### Initial service: CloseLoop Admin Reset

A fixed-scope setup that organises the customer's workflow:

1. Capture customer enquiries and job details in one agreed register.
2. Track quotes sent, accepted, declined and awaiting response.
3. Track scheduled, in-progress and completed jobs.
4. Record whether job evidence or customer sign-off is outstanding.
5. Track invoices issued, due dates and payment status.
6. Prepare a weekly outstanding-work and outstanding-payment list.
7. Provide polite, customer-approved reminder drafts for the owner to send.

### Recurring service: CloseLoop Weekly Desk

- Update the agreed job and quote tracker from information supplied by the owner.
- Flag quotes needing follow-up.
- Prepare invoice dispatch and payment-reminder queues.
- Send the owner a weekly status summary.
- Identify missing job information and overdue admin actions.

The owner retains control of customer relationships, invoice approval, sending messages, bank accounts and receiving payments.

### Explicit exclusions in version one

- No bookkeeping, tax, payroll, legal or debt-collection services.
- No handling customer money or bank credentials.
- No guarantee that customers will pay faster.
- No custom software build.
- No sending external messages without the owner's explicit approval.
- No storage of sensitive customer information until an appropriate privacy and security process is in place.

## 5. Business model hypotheses

These are test prices, not market-validated rates.

| Offer | Price hypothesis | Purpose |
|---|---:|---|
| Admin Reset setup | R350–R750 once-off | Configure the workflow and train the owner |
| Weekly Desk Lite | R500–R900/month | Limited weekly admin support for a solo operator |
| Weekly Desk Plus | R1,000–R1,500/month | Higher job volume or a small team; scope to be defined |

Pricing must be tested against actual time required. If delivery takes too many hours, the service must be narrowed, repriced or stopped.

**Unit economics rule:** calculate contribution per client as fee less direct costs and the value of delivery time. Do not accept clients whose workload makes the offer structurally unprofitable.

## 6. R0 MVP

Use only tools with free access already available to the operator and customer. The first prototype can be:

- A structured Google Sheets or LibreOffice tracker.
- A simple intake form or standard WhatsApp message template.
- A shared folder controlled by the customer.
- A one-page weekly report.
- A short operating checklist for every job.

No paid API, website, custom app, advertising or subscription is required to test the service.

The MVP is a service workflow, not a software product. Only build software after repeated customer usage reveals a specific unmet need.

## 7. First-customer validation experiment

### Goal

Establish whether the problem is frequent, costly and important enough for a small service business to pay for help.

### Research sample

Speak with 10 owner-managers of small cleaning, maintenance or similar service businesses. Do not pitch first. Ask them to walk through their last five completed jobs.

### Questions to investigate

1. Where do new customer enquiries arrive?
2. How do they record and follow up quotes?
3. What happens between a completed job and an invoice being sent?
4. How do they know which invoices remain unpaid?
5. How much time does the owner spend on these tasks each week?
6. What currently falls through the cracks?
7. What tools or people have they already tried?
8. Would they pay someone to take a clearly defined part of this process off their hands? What would make that worthwhile?

### Pass criteria

Proceed to a small pilot only if:

- At least 5 of 10 owners describe a recurring admin problem in the workflow.
- At least 3 can identify a measurable consequence such as lost quotes, delayed invoices, repeated admin work or forgotten follow-ups.
- At least 2 agree to a defined pilot and indicate credible willingness to pay at or above the lowest proposed price.
- The service can be delivered safely and within a manageable weekly time budget.

If these thresholds are missed, revise the customer segment or abandon the concept. Do not build software to compensate for weak demand.

### Pilot design

Run a 14-day pilot with up to two businesses, subject to founder approval and appropriate customer consent. Use anonymised or minimum-necessary information during initial testing. Compare the baseline with the pilot on:
- Time from job completion to invoice dispatch.
- Number of quotes awaiting follow-up.
- Number and value of overdue invoices recorded.
- Owner time spent on admin.
- Completeness of job records.

The pilot should not claim that the service caused payments to arrive sooner unless the evidence supports that conclusion.

## 8. Department swarm assessment

### Research & Intelligence
The problem category is supported by South African SME research. Direct segment-level demand remains unproven. Competitor density in field-service software is high.

### Business Strategy
The service-first route reduces capital and build risk. The differentiation is execution and adoption, not software features. Start with one narrow customer type.

### Product & Technology
A spreadsheet-backed workflow is sufficient for validation. Avoid APIs, custom dashboards and integrations until the workflow is proven. Protect customer data and keep the customer in control of their records.

### Creative & Design
Position around operational relief and visibility, not AI. The promise should be concrete: “Know what needs quoting, doing, invoicing and following up.” The name CloseLoop is provisional and requires brand/domain checks before use.

### Finance & Commercial
A setup fee plus recurring support is plausible but unvalidated. Track actual delivery time from the first pilot. The offer must have clear job-volume limits and exclusions.

### Marketing & Distribution
Start with founder-led conversations and referrals through local service-business networks, suppliers and small-business communities. No paid ads. External outreach requires founder approval.

### Operations & Quality Assurance
Use written scope, customer permission, a weekly checklist, an audit trail and clear responsibility boundaries. Do not promise collections, accounting outcomes or legal compliance.

## 9. Key risks and controls

| Risk | Control |
|---|---|
| Customer sees it as a task they can do themselves | Demonstrate time saved and missed actions prevented; test willingness to pay |
| Software competitors already solve the problem | Sell implementation and execution, not another app |
| Too much manual work per client | Cap job volume and measure delivery time |
| Customer data/privacy exposure | Minimise data, obtain consent, define access and retention before handling live records |
| Scope drifts into accounting or debt collection | Keep version-one service strictly administrative |
| Customers will not pay recurring fees | Test paid commitment before building a product |
| Service depends entirely on founder time | Document repeatable workflows and automate only after the process stabilises |

## 10. Founder decision required

**Recommendation:** approve validation research only, not venture admission or software development.

The next authorised step would be to prepare a short interview script and a simple demo tracker. Customer outreach, live pilots and use of real customer data require separate founder approval.

**Portfolio status:** evaluation only. No active venture has been created.
