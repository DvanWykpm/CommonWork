# CloseLoop MVP — QA Checklist

## Automated checks
- [x] JavaScript parsed with the V8 JavaScript compiler during implementation.
- [ ] GitHub Actions Node syntax check passes on the project branch.
- [ ] Required MVP files are present and non-empty.

## Manual browser acceptance
- [ ] Open the prototype in a modern desktop browser.
- [ ] Confirm overview metrics load from fictional seed data.
- [ ] Add a customer and verify it appears in the customer list.
- [ ] Add a job and verify it appears in the job pipeline.
- [ ] Change a job to Completed and create an invoice.
- [ ] Confirm the job moves to Invoiced and the invoice appears.
- [ ] Mark an invoice paid and confirm outstanding totals update.
- [ ] Draft an email reminder and verify that the email client opens with a draft; do not send it during QA.
- [ ] Search and filter customers, jobs and invoices.
- [ ] Export CSV and JSON.
- [ ] Import the exported JSON into a clean browser profile and verify records.
- [ ] Reset fictional demo data.
- [ ] Check layout at a narrow mobile viewport.
- [ ] Confirm the privacy warning is visible and no real customer data is used.

## Known limitations
No browser automation test has yet been run. Syntax validation does not prove that the app renders or that every workflow behaves correctly. Manual acceptance items remain open until actually tested.
