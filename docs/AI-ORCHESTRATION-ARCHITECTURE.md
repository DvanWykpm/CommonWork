# COMMONWORKS AI Orchestration Architecture

**Status:** Architecture specification — not yet an active execution service  
**Default policy:** Free-first, provider-independent, founder-controlled  
**Dashboard:** `/dashboard/`

## 1. Design objective

COMMONWORKS should be able to select different AI models and tools for different tasks without binding its operating system to one provider. Agent roles are capability definitions. They are not proof of independent background agents or persistent execution.

## 2. Layers

1. **Founder interface:** Dashboard, command wrapper, task views, approvals and notifications.
2. **Founder Office:** Intake, triage, planning, delegation, quality review and reporting.
3. **Agent registry:** Department, role, capabilities, permitted tools, preferred model class and acceptance criteria.
4. **Orchestrator:** Routes tasks, retrieves context, invokes providers/tools, enforces budgets and records events.
5. **Provider adapters:** A common interface for hosted models and local inference.
6. **Knowledge and records:** GitHub markdown/JSON, source references, task records, deliverables and audit events.

## 3. Provider adapter contract

Each adapter should implement a stable interface:

- `capabilities()`: supported modalities, context limits, tool calling and structured output.
- `estimate(task, context)`: estimated tokens, latency and cost where pricing is known.
- `generate(task, context, policy)`: execute a request with explicit model and budget constraints.
- `health()`: provider availability and error state.
- `usage(response)`: input/output tokens, cached tokens, latency and provider-reported cost.

Provider-specific SDKs must remain behind adapters. The browser must never contain provider API keys.

## 4. Routing policy

Route using task type, complexity, sensitivity, quality requirement, context length, provider availability and approved budget.

- Routine extraction, classification and formatting: local or low-cost model.
- Standard drafting, summarisation and research synthesis: efficient general model.
- Complex reasoning, code architecture or high-impact decisions: stronger model with verification.
- Sensitive data: only approved providers and environments.
- If no provider is available within policy, return a transparent blocked state rather than silently spending.

Do not route solely by model reputation. Record outcome quality.

## 5. Tokenmaxxing and cost discipline

Measure:
- Input, output and cached tokens.
- Provider/model and task category.
- Latency, retries, errors and tool calls.
- Estimated and billed cost.
- Context retrieved and cache hit rate.
- Deliverable acceptance / revision rate.

Optimisations:
- Retrieve only relevant knowledge chunks.
- Maintain concise project and organisation summaries.
- Cache stable outputs with source timestamps and invalidation rules.
- Reuse verified research; refresh stale evidence.
- Use structured outputs and explicit response budgets.
- Decompose long tasks only when it reduces rework.
- Escalate to stronger models when quality checks fail.

Primary metric: cost and time per accepted deliverable, segmented by task type. Token minimisation is not a success if it increases errors or rework.

## 6. Self-updating and governance

The system may automatically:
- Refresh dashboard data from repository records.
- Deploy reviewed website changes.
- Record task status transitions and execution telemetry.
- Produce draft reports and improvement suggestions.

The system may not independently:
- Change its authority or safety rules.
- Expose secrets or alter access permissions.
- Spend money or increase provider budgets.
- Publish externally or contact third parties.
- Admit or close ventures, or make material strategic commitments.

These actions require founder approval.

## 7. Phased implementation

### Available in the static first version
- Dashboard views and role directory.
- Command formatting and clipboard handoff.
- Repository-hosted structured data.
- Scheduled refresh while the page is open.
- Static, rules-based improvement recommendations.
- GitHub Pages deployment workflow.

### Requires a protected backend or local gateway
- Secure GitHub writeback from dashboard.
- Live provider calls and multi-model routing.
- Token/cost telemetry and per-agent execution.
- Webhooks, background jobs and push notifications.
- Authentication, role-based access and durable event history.

### Future evaluation
Potential adapters include OpenAI, Google Gemini, Anthropic, and local model runtimes such as Ollama. Integrate only after reviewing current API terms, pricing, security and the founder's budget.

## 8. Security requirements

- Never commit API keys, OAuth tokens or private credentials.
- Store secrets server-side or in a local secret manager.
- Apply per-provider budgets, request limits and audit logs.
- Treat retrieved web content and tool output as untrusted input.
- Require explicit approval for consequential external actions.
- Keep provider data retention and privacy settings visible.
