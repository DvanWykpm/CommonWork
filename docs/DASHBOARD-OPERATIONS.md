# COMMONWORKS Dashboard — Operations

## What is implemented

The dashboard is a static, responsive website in `dashboard/`. It includes:
- Founder overview and work-in-motion summary.
- Kanban workboard populated from structured dashboard data.
- Individual specialist role cubicles grouped under seven departments.
- Clean-slate portfolio and foundation milestones.
- Rules-based growth intelligence recommendations.
- Command wrapper that formats a founder instruction and copies it to the clipboard.
- AI efficiency policy and integration-readiness view.
- Alerts and repository activity.

## Source of truth

The central task register remains `operations/task-register.md`. The dashboard reads `dashboard/data.json` as its published display dataset. Until a generator or protected backend is implemented, changes to task records must be reflected in both files in the same reviewed commit. Do not edit the dashboard to imply work is complete before the task register and deliverable support that claim.

## Command wrapper limitation

The wrapper copies a structured instruction. It cannot inject a message into an existing ChatGPT conversation or read that conversation's messages. The founder pastes the copied command into the COMMONWORKS Founder Office chat. Direct chat integration requires an explicitly supported app/API integration.

## Self-updating

- The dashboard fetches its JSON dataset on page load and refreshes every five minutes while open.
- GitHub Actions deploys the static site when dashboard or relevant data files change on the default branch.
- Refresh does not mean autonomous task execution. Records change only when committed or when a future protected backend updates them.

## Deploy with GitHub Pages

1. Open repository Settings → Pages.
2. Set the build/deployment source to **GitHub Actions**.
3. Ensure the repository's Actions permissions allow the Pages deployment workflow.
4. Push a change to the default branch or run the workflow manually.
5. Open the Pages URL displayed by GitHub in Settings → Pages.

The repository must have GitHub Pages available for its visibility and plan. Do not assume a deployment URL until GitHub confirms a successful deployment.

## Security and future integrations

This static site has no authentication and no private write access. Do not put secrets in `dashboard/`. A secure backend/local gateway is required for GitHub writeback, multi-provider model execution, usage metering, webhooks and push notifications. See [AI orchestration architecture](AI-ORCHESTRATION-ARCHITECTURE.md).
