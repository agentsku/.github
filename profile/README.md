# AgentSKU

**Modular, extensible infrastructure for agentic commerce.**

AgentSKU builds Python 3.15+ protocol libraries and Preact 11 Trusted Surface components for the **Universal Commerce Protocol (`UCP 2026-08-25`)** and **Agent Payments Protocol (`AP2 v0.2`)** — giving AI shopping agents SSRF-safe store discovery, cryptographic payment mandates, multi-mode checkout orchestration, and native **Flitt** payment rails.

---

## 📦 Modular Packages

| Package | Registry | Description |
|---|---|---|
| **`agentsku-ucp`** (`import ucp`) | PyPI | Pure Python 3.15+ client for `UCP 2026-08-25`: SSRF-safe `/.well-known/ucp` discovery, capability negotiation, typed `UCPClient` over REST and stateless MCP, circuit-broken transport, and `StubStore` test double. |
| **`agentsku-ap2`** (`import ap2`) | PyPI | Provider-agnostic `AP2 v0.2` engine: ECDSA P-256 SD-JWT open & closed Checkout/Payment Mandates, deterministic `PaymentPolicy` routing, checkpointed 1-stage & 2-stage `AP2Bridge`, signed receipts, and optional `ap2.ucp` integration. |
| **`agentsku-flitt`** (`import flitt_adapter`) | PyPI | Native Flitt payment & identity adapter for `agentsku-ap2`: **Pay by Link**, **Saved Card Option A & B** (`rectoken`), **Bank App Deeplinks** (`opb` & `installments` for TBC, BOG, Credo, Liberty), v2 split settlements, and **Flitt ID**. |
| **`@agentsku/trusted-ui`** | npm | Lightweight **Preact 11** AP2 Trusted Surface: browser WebCrypto P-256 mandate signing, 1-tap embedded card/wallet checkout, direct mobile bank deeplinks, and desktop SVG QR codes. |

> Private services (`assistant` conversational runtime & Shadow DOM widget, and standalone `researcher`) compose these modular packages internally.

---

## 🏗️ Architecture & Dependency Flow

```mermaid
flowchart LR
    UI["@agentsku/trusted-ui<br/>(Preact 11 · WebCrypto P-256)"] -->|"Signed SD-JWT Mandates"| AP2["agentsku-ap2<br/>(Policy · AP2Bridge · Mandates)"]
    AP2 -->|"Segregated Gateway Ports"| Flitt["agentsku-flitt<br/>(Pay by Link · Cards A/B · Bank Deeplinks · Flitt ID)"]
    Agent["Shopping Agent<br/>(agentsku-ucp Client)"] <-->|"UCP 2026-08-25 (REST / MCP)"| Store["UCP Merchant Storefront<br/>(/.well-known/ucp)"]
    AP2 -. "optional ap2.ucp" .-> Agent
```

- **`agentsku-ucp`** is a pure, server-free UCP client with zero dependency on `ap2` or any payment gateway.
- **`agentsku-ap2`** runs independently of `ucp` (only `ap2.ucp` optionally bridges them) and defines segregated, provider-agnostic gateway ports.
- **`agentsku-flitt`** depends only on `agentsku-ap2` and implements all four Flitt checkout modes plus webhook verification and Flitt ID.
- **`@agentsku/trusted-ui`** keeps human approval strictly on a deterministic Preact 11 surface — never inside raw LLM text.

---

## 🛠️ Standards & Stack

- **Protocols:** [UCP 2026-08-25](https://github.com/Universal-Commerce-Protocol/ucp) · [AP2 v0.2](https://github.com/google-agentic-commerce/AP2) · MCP · REST · SD-JWT · WebCrypto ECDSA P-256
- **Backend:** Python 3.15+ · Pydantic v2 · `httpx2` · `uv` · `ruff` · `ty` · `deptry`
- **Frontend:** Preact 11 · Vite 8 · Tailwind CSS 4 · Biome 2 · `pnpm`
- **License:** MIT
