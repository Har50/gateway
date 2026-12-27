# ⚡ AgentExec v2.6: Decentralized x402 & Compliance Gateway

[![Version](https://img.shields.io/badge/version-2.6-blue.svg)](https://github.com/Har50/gateway)
[![Network](https://img.shields.io/badge/network-Base_L2-blue)](https://base.org)
[![NPM Packages](https://img.shields.io/badge/npm-@ngtchain-red)](#packages)

**The infrastructure layer for autonomous AI agents to seamlessly handle paywalled APIs, gasless execution, and regulatory compliance.**

---

## 📖 Abstract

As autonomous AI agents evolve from conversational interfaces to active economic participants, they remain financially siloed by legacy banking infrastructure. Traditional payment gateways rely on human-centric identity verification (KYC), centralized clearinghouses, and cloud-dependent execution, creating latency bottlenecks and single points of failure. 

**AgentExec v2.6** solves this by establishing a decentralized, machine-native payment and compliance architecture on Base L2. By combining the HTTP 402 protocol, EIP-3009 gasless signatures, and fail-closed policy checks, AgentExec enables autonomous systems to execute compliant, peer-to-peer micro-transactions natively.

---

## 🏗️ Core Architecture: The x402 Gateway

AgentExec revives and modernizes the native internet standard for micro-payments: the **HTTP 402 Payment Required** status code. Instead of routing traffic through third-party checkout processors, the AgentExec gateway bakes payment primitives directly into the API handshake.

1. **The Challenge:** An agent requests a premium endpoint. The server intercepts the request and responds with a `402` challenge, specifying the required fee (e.g., `0.001 USDC`) and the EVM settlement network (Base).
2. **The Signature:** The agent automatically generates an EIP-712 structured data signature utilizing its local private key, entirely off-chain.
3. **The Execution:** The server validates the signature in-memory. If valid, the payment is settled on Base, and only then does the API serve the data.

---

## 🔗 Settlement Layer: Base L2 & EIP-3009

To eliminate the friction of agent wallets requiring native gas tokens (ETH), AgentExec leverages the **EIP-3009 (`transferWithAuthorization`)** standard for USDC on Base L2.

* **Zero-Gas Execution:** Agents never pay network gas fees. They solely sign cryptographic authorizations allowing the gateway to pull the exact USDC fee.
* **Batch Relaying (planned, not live):** Today each payment is settled on its own, before the data is served, as in the Quick Start below. The planned design would hold approved x402 signatures in a PostgreSQL queue (`PENDING_ANCHOR`), and a background worker would submit them in batches to a custom Base L2 smart contract.
* **On-Chain Settlement:** Payments settle on Base, a permissionless ledger, instead of through legacy clearinghouses.

---

## 🛡️ Compliance & Risk: VPCShield & VeloSwitch

In enterprise and institutional environments, executing decentralized transactions without localized compliance guardrails is a non-starter. AgentExec natively integrates a two-tier risk and compliance architecture.

### VeloSwitch: Fail-Closed Route Check
VeloSwitch is the route check at `POST https://api.agentexec.dev/v1/route/evaluate`. It returns an ALLOW or DENY receipt, and denies any request with a missing field or an unapproved counterparty. We do not publish latency, throughput, or uptime figures for it, because none have been benchmarked.

### VPCShield: Regulatory Compliance
VPCShield is designed to run inside the enterprise's own infrastructure.
* **India VDA §194S TDS Support:** Automatically calculates and verifies Tax Deducted at Source (TDS) requirements for Virtual Digital Assets prior to cryptographic execution.
* **Append-Only Audit Trails:** Authorization decisions are written to a database table whose triggers reject deletes and restrict updates.

---

## 🌊 HyperFluid DEX Integration (planned, not live)

> HyperFluid is a design. No contract is deployed and no trading is available.

The plan is to extend AgentExec's x402 primitives into decentralized trading via the **HyperFluid DEX**, an in-memory matching engine.

* **Dual-Signature Asset Swaps:** HyperFluid would use the `receiveWithAuthorization` function. The Maker and Taker would both sign gasless authorizations. When the engine matched an order off-chain, it would batch the two signatures and submit them to a `HyperFluidSettlement` smart contract.
* **Atomic Rollbacks:** If one signature in a batch of 50 failed (e.g., the Maker canceled their nonce), the contract would skip it and settle the other 49 trades instead of reverting the whole batch.
* **No Vault:** Funds would stay in the users' or agents' own wallets until the trade settled.

---

## 📦 WebMCP & Developer Tooling

AgentExec is designed for immediate developer adoption via modular, open-source `@ngtchain/*` packages. The AgentExec service itself is not open source. The system supports the Model Context Protocol (WebMCP), allowing local LLMs (such as Ollama/Qwen) and autonomous bots (like `@blocksurfer`) to ingest API logic dynamically.

### Official NPM Packages

Versions as of December 2026.

| Package | Version | Description |
| :--- | :--- | :--- |
| [`@ngtchain/mcp`](https://www.npmjs.com/package/@ngtchain/mcp) | `1.10.0` | MCP server that lets an agent pay for API calls within per-call caps and a 24-hour budget. |
| [`@ngtchain/client`](https://www.npmjs.com/package/@ngtchain/client) | `1.5.6` | Client that signs x402 payments locally. |
| [`@ngtchain/paywall`](https://www.npmjs.com/package/@ngtchain/paywall) | `0.5.0` | Express middleware, and a framework-independent check, for charging per API call. |
| [`@ngtchain/agentkit`](https://www.npmjs.com/package/@ngtchain/agentkit) | `0.1.5` | Coinbase AgentKit action provider for paying x402 USDC paywalls. |

**Registry Listing:** `io.github.Har50/gateway`

---

## 🚀 Quick Start

To charge for a route in your Express API:

```bash
npm install @ngtchain/paywall viem express
```

```typescript
import { ngtPaywall } from '@ngtchain/paywall';
import express from 'express';

const app = express();

// Charge 0.001 USDC on Base for each call
const paywall = ngtPaywall({
  payTo: process.env.PAY_TO, // wallet that receives the USDC
  accept: [{ asset: 'USDC', price: '0.001' }],
  facilitatorKey: process.env.FACILITATOR_KEY, // wallet with a little Base ETH; pays settlement gas
  rpcUrl: process.env.BASE_RPC_URL, // required; startup fails without it
});

app.post('/api/premium-data', paywall, (req, res) => {
  res.json({ data: 'Highly valuable, agent-accessible data.' });
});

app.listen(4000);
```

An unpaid call gets a `402` challenge. A paid call is settled on Base before your handler runs. Keep `FACILITATOR_KEY` in the environment, never in source. For other frameworks, use `createNgtPaywall` from the same package.

---

## Copyright and permitted use

© 2026 Plavena (proprietorship of Harsh Dhillon). All rights reserved.

**You may** read this paper, link to it, share complete and unchanged copies for free, and quote short parts with credit and a link.

**Without written permission you may not** publish changed copies, present this work as your own, sell it, or reuse its text, tables or diagrams in another product, website or white paper.

- **Not a licence to our software.** This paper explains what the product does. It gives no right to copy our private code, designs or hosted services, and no patent or trademark rights.
- **Open-source packages.** The `@ngtchain/*` npm packages are under the MIT licence, and that licence decides how you may use them.
- **Open standards.** x402, HTTP 402, EIP-3009, EIP-712 and MCP are public standards. We do not claim to own them.
- **Names.** Do not use the NGT Chain, AgentExec, VPC Shield or VeloSwitch names or logos in a way that suggests we made or approve your product.
- **Your legal rights stay.** Nothing here limits uses the law already allows.

To ask for permission: support@ngtchain.com

---
*Built for a resilient, agent-driven economy on Base.*