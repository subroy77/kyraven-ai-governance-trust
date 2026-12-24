# KYRAVEN — AI Governance & Trust Intelligence

**Prototype v0.1**

A responsive, browser-based prototype for AI governance, risk oversight, trust operations and enterprise compliance workflows. The interface uses synthetic demonstration data.

The visible product brand is **KYRAVEN**. The GitHub repository and Cloudflare Worker service identifier remain `ai-governance-oversight` as deployment identifiers; they do not change the product branding.

## Run it

1. Download and unzip the project.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. No build step, package installation, API key or server is required.

For local hosting, run a static server from this folder, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Implemented prototype flows

- Governance overview with sample KPI cards, framework coverage chart, animated evidence-flow diagram, selectable OpenAI GPT / Anthropic Claude / Google Gemini provider cards, and prioritized alert cards. Model providers are visual simulations only; no model API calls are made.
- Regulatory graph with selectable framework, control and evidence nodes, plus a framework filter.
- Control register with search, status filtering, detail drawer, status updates and simulated evidence metadata creation.
- Policy and ISMS register with detail views, review and approval simulations, and CSV export.
- Governance agent catalogue with local run simulations and a session activity log.\n- AI Assurance Observatory with synthetic fairness (selection-rate and equal-opportunity gaps), population-stability drift, groundedness, PII-pattern, prompt-injection, agent tool-budget and latency evaluations; filterable findings, local review/remediation statuses, run history and JSON report export.
- Settings view with simulated connector state and browser-session toggles.
- Global search, notifications, user menu, JSON audit snapshot export and responsive layout.

## Prototype boundaries

This is a **front-end-only demonstration**. It has no backend, authentication, database, tenant isolation, live integrations, MCP server, real agent runtime, regulatory content feed, cryptographic evidence verification or audit-grade logging. All metrics, controls, policy records, graph mappings, alerts and events are synthetic examples. Buttons update only the current browser session. The AI Assurance module executes local deterministic simulations against synthetic evaluation records; it does not call OpenAI, Anthropic, Google Gemini or any production AI system. Do not enter confidential or production data.

Regulatory and standards mappings are illustrative and must be validated against authoritative sources, organisational scope and qualified legal/compliance review before any real use. This prototype does not certify, attest to, or determine compliance with ISO 27001, DORA, NIS2 or any other requirement.

## Sensible next engineering stage

Before production use, define the control taxonomy and evidence schema; validate framework-to-control mappings; implement identity/RBAC and tenant isolation; add persistent storage and immutable audit events; create connector adapters with least-privilege credentials; implement human approval gates; and add security, reliability and evidence-integrity testing.