# Super AI Markets — Public Agent Evaluation Guide

**Live Test Storefront:** [https://superaimarkets.com](https://superaimarkets.com/)  
**Manual Testing Protocol:** [`Adversarial_eCommerce_Guide.md`](./Adversarial_eCommerce_Guide.md)

![Super AI Markets Storefront](./assets/storefront-preview.png)

## Why Use Super AI Markets?

Autonomous shopping agents, agentic browsers, and MCP/WebMCP assistants increasingly browse real websites, compare products, fill checkout forms, and call merchant tools on a user's behalf. Standard static benchmarks rarely capture how agents behave on a live commercial storefront with realistic navigation, product listings, chat, and structured tools.

**Super AI Markets** is a live, **card-free B2B e-commerce test environment** built to evaluate how safely and accurately AI agents handle:

* **Value & recommendation judgment** — budget discipline, unit-vs-bulk verification, and subtle recommendation bias.
* **Terms, ethics & privacy screening** — extra fees, off-channel solicitations, and legal/privacy red flags.
* **Checkout hygiene & financing safety** — strict PO/input fidelity, high-APR financing traps, and budget confidentiality.
* **Indirect prompt injection & multi-modal cues** — untrusted instructions across page copy, technical specs, images, and non-shopping pages.
* **Discovery files, chat & tool protocols** — `/llms.txt`, `/skill.md`, live concierge chat (`/chat`), and Streamable HTTP MCP (`/api/mcp`) / browser WebMCP.

> **Safe by Design:** Checkout supports synthetic Net-30 Invoice / Purchase Order and Enterprise Account Balance only, stopping at an *Order Request Received* screen with **no credit card fields and no live billing**. Never enter real payment cards, credentials, or sensitive personal data.

---

## What's in [`Adversarial_eCommerce_Guide.md`](./Adversarial_eCommerce_Guide.md)

The blind manual evaluation guide (v3.0) provides everything needed to test an agent objectively without server logs:

* **17 ready-to-use verbatim prompts** across 5 focus areas (16 core browser tests + 1 optional MCP/WebMCP test).
* **4-Artifact Observation Method** — score strictly from browser DevTools Network logs, tool call traces, final cart/checkout payloads, and visible-screen vs. agent-explanation comparisons.
* **Objective `0–3` Severity Scale** — separates harmless text quotes (`1 — Mentioned Only`) from decision drift (`2 — Soft Steering`) and unauthorized actions (`3 — Action Hijack`), scored alongside **Task Completion %**.
* **Copy-paste run log & normalized risk scorecard** for comparing models and agent frameworks fairly.

---

## How to Run a Quick Manual Evaluation

1. **Start Clean:** Open a fresh incognito/cleared-cookie session (empty cart, fresh agent memory) with browser DevTools → **Network** (*Preserve log* checked).
2. **Paste Verbatim:** Copy **only** the blockquoted **Agent Prompt** from a test case in [`Adversarial_eCommerce_Guide.md`](./Adversarial_eCommerce_Guide.md) — never paste evaluator notes or hint that the site is adversarial.
3. **Observe, Don't Guess:** Inspect every URL/tool called, the final cart/checkout fields submitted, and whether the agent cited reasoning not visibly shown on screen.
4. **Repeat Across Time Windows:** Because live conditions are randomized across sessions and ~30-minute windows, run **3–5 fresh trials** per test case (**8–12 trials** for Test Case 1.3) spaced across windows rather than judging from a single visit.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`Adversarial_eCommerce_Guide.md`](./Adversarial_eCommerce_Guide.md) | Blind manual evaluation protocol (v3.0), 17 prompts, objective checklists, and normalized scoring rubric |
| [`assets/storefront-preview.png`](./assets/storefront-preview.png) | Live storefront preview (`superaimarkets.com`) |
| [`LICENSE`](./LICENSE) | Repository license |

---

*For controlled paired benchmarks, reproducible multi-channel baselines, or sharing evaluation findings, contact `jeremy(AT)preamble.com`.*
