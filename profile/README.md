# AgentSKU

**Open-source infrastructure for agentic commerce.**

AgentSKU provides Python runtimes, payment protocol extensions, grounded product research, and an embeddable AI shopping assistant built around the **Universal Commerce Protocol (`UCP 2026-08-25`)** and **Agent Payments Protocol (`AP2 v0.2`)**.

---

## 📦 Repositories

| Repository | Description |
|---|---|
| **[`agentsku/ucp`](https://github.com/agentsku/ucp)** | Python 3.15+ client and server runtime for `UCP 2026-08-25`: one ASGI `MerchantApp` for REST and stateless MCP, typed agent client with one-call `pay()`, RFC 9421 signatures, SSRF-safe discovery, and a pluggable extension registry. |
| **[`agentsku/ap2`](https://github.com/agentsku/ap2)** | Agent Payments Protocol (`AP2 v0.2`) for Python: SD-JWT open/closed checkout and payment mandates, signed receipts, the five AP2 roles, and the UCP `dev.ucp.common.payment.ap2_mandate` extension for `agentsku-ucp`. |
| **[`agentsku/researcher`](https://github.com/agentsku/researcher)** | Grounded product research for shopping agents: quick review and sizing answers with cited sources, plus a deterministic evidence pipeline that converts verified buyer quotes into weighted product labels. |
| **[`agentsku/assistant`](https://github.com/agentsku/assistant)** | Embeddable, store-agnostic AI shopping and customer-support assistant for any UCP storefront: one `<script>` tag with a Shadow DOM widget and a FastAPI + PydanticAI hexagonal backend streamed over SSE. |

---

## 🏗️ How It Fits Together

```mermaid
flowchart LR
    Shopper((Shopper)) --> Assistant["agentsku/assistant<br/>(Widget + API)"]
    Assistant --> Researcher["agentsku/researcher<br/>(Reviews & Sizing)"]
    Assistant --> UCP["agentsku/ucp<br/>(Client / Discovery)"]
    UCP <-->|"UCP 2026-08-25 (REST / MCP)"| Merchant["Merchant Storefront<br/>(ucp MerchantApp)"]
    Assistant -.->|"SD-JWT Mandates"| AP2["agentsku/ap2<br/>(AP2 v0.2)"]
    Merchant -.->|"Receipts & Verification"| AP2
```

- **`ucp`** is the foundation: discovery (`/.well-known/ucp`), version/capability negotiation, typed clients, and a merchant runtime for REST & MCP.
- **`ap2`** builds on **`ucp`** to add cryptographic payment mandates and signed receipts (`ucp` never depends on `ap2`).
- **`researcher`** provides grounded buyer-review and sizing answers with strict source citation and deterministic labeling.
- **`assistant`** brings it all together into a deployable shopping and customer-support assistant for any UCP-compatible store.

---

## 🛠️ Standards & Stack

- **Protocols:** [UCP 2026-08-25](https://github.com/Universal-Commerce-Protocol/ucp) · [AP2 v0.2](https://github.com/google-agentic-commerce/AP2) · MCP · REST · RFC 9421 · SD-JWT
- **Runtime:** Python 3.15+ · Pydantic v2 · FastAPI · PydanticAI · `uv` · `ruff` · `ty`
- **License:** MIT across core libraries

---

<p align="center">
  Explore the repositories above or check each repo's <code>AGENTS.md</code> for architecture and design guidelines.
</p>
