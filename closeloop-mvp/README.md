# CloseLoop MVP — Revenue Desk

**Build:** 0.1 prototype  
**Purpose:** Test a narrow workflow: completed work → invoice → payment follow-up, alongside quote follow-up.  
**Audience hypothesis:** owner-managed service businesses that need a clearer admin process but do not want another complex field-service platform.

## Run it

Open `index.html` in a modern browser. For reliable local testing, serve this folder with any static file server. No package install or build step is required.

## Included in this prototype

- Overview of completed-but-uninvoiced jobs, unpaid invoices, overdue invoices and quotes awaiting a response.
- Customer register with editable contact details.
- Job and quote pipeline with status updates.
- Create an invoice from a completed job.
- Record invoice payment.
- Follow-up queue with owner-reviewed email drafts.
- JSON backup/restore and CSV export.
- Fictional demo data.

## Important limitations

This is a local-first prototype, not a production service:
- Data is stored in the current browser's local storage.
- No login, cloud sync, team access, backend, database or server-side audit log.
- No live Gmail, WhatsApp, accounting or payment integration.
- Email actions open a draft in the user's email client; they do not send automatically.
- No real customer data should be entered.
- No security or POPIA compliance claim is made.

## MVP validation question

Will a small service business pay for a managed admin workflow that keeps quotes, completed jobs and invoices from being forgotten, even when low-cost field-service apps already exist?

Do not expand the software until the service hypothesis is tested with owner interviews and a small, approved pilot.
