# Research Foundations and Reference Architecture

This document records external projects and concepts that informed the COMMONWORKS design. They are references, not dependencies. COMMONWORKS does not copy their code or assume their features are available.

## 1. ChiefOfStaff — organisational blueprint

Repository: https://github.com/prateekjain/ChiefOfStaff

**What is useful:**
- A central office coordinating specialist work.
- Distinct venture-level workspaces and teams.
- Explicit task lifecycle and continuity practices.
- A reason/act/reflect/verify approach to execution.
- Founder approval boundaries and anti-sycophancy principles.

**COMMONWORKS application:** use a central Founder Office, separate project contexts, documented handoffs and verification. Keep the system tool-agnostic and simpler at the start.

## 2. Agency Agents — specialist role library

Repository: https://github.com/msitarzewski/agency-agents

**What is useful:**
- Specialist role definitions across strategy, research, design, engineering, finance, marketing and operations.
- Clear role responsibilities and expected outputs.
- A library that can be selectively adapted to assignments.

**COMMONWORKS application:** use specialist mandates as reusable capability descriptions. Do not deploy every role or create agents for work that does not exist.

## 3. Paperclip — agent management concept

Repository: https://github.com/paperclipai/paperclip

**What is useful:**
- Explicit task ownership and status.
- Organisational visibility, budgets, approvals and audit history.
- A model for managing multiple agents and workstreams.

**COMMONWORKS application:** treat this as a possible future direction for dashboarding and agent orchestration. It is not required for Foundation v1 and should not be installed until manual workflows are proven and the cost/security implications are understood.

## 4. ChatGPT Projects — context workspace

Official help centre: https://help.openai.com/en/articles/10169521-projects-in-chatgpt

**What is useful:**
- Grouping related chats, files and project instructions.
- Maintaining context around a workstream.
- Separating central coordination from project-specific work.

**COMMONWORKS application:** ChatGPT Projects can act as working contexts, while this GitHub repository remains the durable written source of truth. A Project is not assumed to be an autonomous background employee.

## 5. Design decisions

The references collectively support these design choices:

- Central coordination with specialist capabilities.
- Projects separated from the organisation's permanent operating structure.
- Explicit task ownership, status and acceptance criteria.
- Approval and budget controls.
- Documented continuity and decision history.
- Selective adoption of tools only after the operating process is understood.

## 6. Limitations and verification

Repository features, maintenance status, licences and product capabilities can change. Before adopting code or installing a platform:
- Inspect the current repository and licence.
- Review dependencies, permissions and security posture.
- Confirm whether it solves a demonstrated COMMONWORKS problem.
- Check hosting, maintenance and usage costs.
- Obtain founder approval before deployment or paid usage.

## 7. Research log

Add new references with the date checked, source URL, relevant findings, limitations and the decision they informed. Do not treat a reference as an endorsement or as proof that its implementation is suitable.
