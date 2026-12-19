# AgentSKU

**Open protocol runtimes for agentic commerce.**

AgentSKU builds Python 3.15+ libraries for the **Universal Commerce Protocol (`UCP 2026-08-25`)** and **Agent Payments Protocol (`AP2 v0.2`)** — giving merchants and AI shopping agents typed discovery, REST/MCP runtimes, cryptographic mandates, and verifiable receipts.

---

## 📦 Open-Source Repositories

| Repository | Description |
|---|---|
| **[`agentsku/ucp`](https://github.com/agentsku/ucp)** | Python 3.15+ client and server runtime for `UCP 2026-08-25`: one ASGI `MerchantApp` for REST and stateless MCP, typed agent client with one-call `pay()`, RFC 9421 signatures, SSRF-safe discovery, and a pluggable extension registry. |
| **[`agentsku/ap2`](https://github.com/agentsku/ap2)** | Agent Payments Protocol (`AP2 v0.2`) for Python: SD-JWT open/closed checkout and payment mandates, signed receipts, the five AP2 roles, and the UCP `dev.ucp.common.payment.ap2_mandate` extension for `agentsku-ucp`. |

> Private services (`researcher`, `assistant`) are distributed internally via private GHCR images and build on top of `ucp` and `ap2`.

---

## 🏗️ How It Fits Together

```mermaid
flowchart LR
    Agent["Shopping Agent<br/>(ucp client)"] <-->|"UCP 2026-08-25 (REST / MCP)"| Merchant["Merchant Storefront<br/>(ucp MerchantApp)"]
    Agent -.->|"SD-JWT Mandates"| AP2["agentsku/ap2<br/>(AP2 v0.2)"]
    Merchant -.->|"Receipts & Verification"| AP2
```

- **`ucp`** is the foundation: discovery (`/.well-known/ucp`), version/capability negotiation, typed clients, and a merchant runtime for REST & MCP.
- **`ap2`** builds on **`ucp`** to add cryptographic payment mandates and signed receipts (`ucp` never depends on `ap2`).

---

## 🛠️ Standards & Stack

- **Protocols:** [UCP 2026-08-25](https://github.com/Universal-Commerce-Protocol/ucp) · [AP2 v0.2](https://github.com/google-agentic-commerce/AP2) · MCP · REST · RFC 9421 · SD-JWT
- **Runtime:** Python 3.15+ · Pydantic v2 · `uv` · `ruff` · `ty`
- **License:** MIT

---

<p align="center">
  Explore the repositories above or check each repo's <code>AGENTS.md</code> for architecture and design guidelines.
</p>
