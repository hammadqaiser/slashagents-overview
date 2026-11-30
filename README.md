<h1 align="center">SlashAgents</h1>

<h3 align="center">A Multi-Agent Framework for On-Chain Asset Management<br>under a Wallet-Signed Policy Kernel</h3>
<!-- <p align="center">AI agents that manage portfolio on-chain 24/7, but can't touch your money.</p> -->

---

> **TL;DR:** The agents can argue about markets all day. They hold no keys and have no execution tools. Every trade
> passes a deterministic Rust kernel that only signs what your wallet-signed mandate allows, using a key that
> cannot withdraw.
>
<!--
> **See it on Hyperliquid's own explorer (our test venue):** [agent account](https://app.hyperliquid-testnet.xyz/explorer/address/0xB251AaA073e13009c58472ae3Ac91D7b19da7b28) ·
> [an agent entry](https://app.hyperliquid-testnet.xyz/explorer/tx/0x881fae5d3b81d8548999042c0a4b5a010e00c642d684f7262be859affa85b23f) ·
> [its exit at the stop](https://app.hyperliquid-testnet.xyz/explorer/tx/0x1bdf13de04ffade51d58042c0b7cd90102002bc39ff2ccb7bfa7bf30c3f387cf) -->

**About this repository.** This page explains what the slashagents is, how it
works and how it was tested. The technical document, security self-assessment, full transaction list and a walkthrough
of the running system are available on request. The source code of SlashAgents is private until it is completed and audited. 

## Two versions

**FYP version (this page).** The multi-agent society: analysts debate, validators check,
and a Bill router passes approved proposals to the Rust signer and executor. Deployed on a
Linux server in Oct–Nov 2026 (testnet orders). The prompt-injection
suite (57 payloads, 12 vectors) belongs to this version.

**Startup version (in the build phase).** The society was removed: the users will connect
their own agents like claude and chatgpt , and SlashAgents will provide the mandate kernel, execution, market data and a
strategy runtime:
- User strategies run in a **gVisor** sandbox.
- A **point-in-time backtest** that only gives a strategy data with
  `available_time < decision_time` , run under gVisor.
- Recorders and a backfill for every Hyperliquid market's 1-minute bars, funding and snapshots.
- Mandate version 3 in the schema and compiler, and wallet sign-in for agents (OAuth).


## 1. The problem

Today's agent wallets hand an LLM a signing tool and guard it with a prompt. One injected sentence in a token name or a
tweet can drain the wallet in a block. Raw LLMs also trade badly: in Alpha Arena Season 1 (real money on Hyperliquid),
**4 of 6 frontier models lost roughly 42–59%**.

**The Ring 0 moment for autonomous finance.** Early computers ran user programs with direct access to physical memory.
One buggy or malicious program could overwrite the operating system and crash the whole machine. Computing only scaled
once CPUs enforced memory protection (a Ring 0 kernel and Ring 3 user space), so a bad program could no longer take the
machine down with it. The agent economy is repeating the old mistake: probabilistic LLMs run in "Ring 0", with direct
access to private keys and execution tools. SlashAgents moves the models to user space and puts a deterministic policy
kernel between every idea and the user's funds.

## 2. System architecture

### 2.1 Zoom-out: six tiers

```mermaid
flowchart TB
  U["Your wallet<br/>(only root of authority)"] -->|signs mandate| T0
  D["Data layer<br/>point-in-time records"] --> T1["Tier 1 · Analyst Society<br/>3 LLM lenses → typed Evidence"]
  T1 --> T2["Tier 2 · Politics Society<br/>blind bull vs bear → Arbiter → typed Proposal"]
  T2 --> T3["Tier 3 · Validator Society<br/>deterministic veto + red team"]
  T3 --> T4["Tier 4 · Execution (Rust)<br/>OMS, risk engine, exit watcher"]
  T4 --> T0["Tier 0 · Policy Kernel<br/>one mandate hash, signer policy,<br/>agent key cannot withdraw"]
  T0 -->|signed order| HL["Hyperliquid L1"]
  T4 --> T5["Tier 5 · Learning edge<br/>paper tracks, scorecards"]
  T5 -.->|constraints, never orders| T1
```

### 2.2 Zoom-in: the deployed system

```mermaid
flowchart TB
  W["Your wallet<br/>(signs mandate, approves agent)"] --> UI["Web workspace"]
  HL1["Hyperliquid public data"] --> ING["slash-ingest · Rust"] --> NATS[("NATS JetStream")] --> GW["slash-gateway · Rust"] --> UI
  NATS --> SCR["Screener<br/>1,600+ → top 30"]
  SCR --> T1["Tier 1 · 3 analyst LLMs<br/>typed Evidence"]
  T1 --> T2["Tier 2 · blind bull vs bear<br/>Arbiter → typed Proposal"]
  T2 --> T3["Tier 3 · kill rule · deterministic veto<br/>red team (other model family)"]
  T3 --> BILL["Bill (decision record)"] --> R["Router<br/>checks your signed mandate"]
  R --> EX["slash-exec · Rust<br/>OMS → risk → signer policy → signer"]
  EX -->|"signed IOC order"| HL2["Hyperliquid L1<br/>public tx hash"]
  HL2 -->|"fills"| EX
  BILL --> UI
```

| Component | Technology | Responsibility |
|---|---|---|
| `slash-ingest` | Rust (tokio) | Hyperliquid public data → point-in-time records on NATS, staleness per feed |
| `slash-gateway` | Rust (axum) | Browser WebSockets, per-wallet JWT scopes, per-IP caps |
| Screener | Python (Polars) | All markets → eligibility floors → liquid top 30 → ranked setups |
| Society worker | Python + Temporal | One durable workflow per candidate: Tier 1 → Tier 2 → kill rule → Tier 3 → lane |
| LLM gateway | pydantic-ai | Per-role model registry, fallbacks, daily budgets, redaction, an audit record of every call |
| Bill router | Python | Per-wallet mandate check; publishes approved intents |
| `slash-exec` | Rust | OMS → risk → deny-by-default signer policy → signer; fill journal; exit watcher; revoke |
| Signer + key store | Rust (alloy) | Encrypted per-user agent keys; policy compiled from the mandate hash |
| Personal agent | Python, AWS Bedrock | Read-only tools; drafts mandate changes that only the wallet can sign |
| Web workspace | Next.js, TypeScript, viem | Markets, charts, Bills, mandate, portfolio, chat, browser-signed trading dock |

**Models.** Gemini for the analysts, bull, bear and arbiter. AWS Bedrock (DeepSeek, Qwen, Kimi, gpt-oss) for the red
team, which is never the same model family as the debaters.
**Infrastructure.** Temporal, NATS JetStream, 11 systemd services on a Linux VM (Ubuntu 24.04) behind a Cloudflare
Tunnel; only SSH is open.

### 2.3 How one autonomous cycle runs

```mermaid
flowchart TB
  subgraph R1["Find (code)"]
    direction LR
    A["1 Screen<br/>1,600+ markets → top 30"] --> B["2 Plan per wallet<br/>signed mandates only"] --> C["3 Snapshot state<br/>~60 indicators"]
  end
  subgraph R2["Think (LLMs, no keys)"]
    direction LR
    D["4 Analysts ×3<br/>typed evidence"] --> E["5 Blind debate<br/>bull vs bear"] --> F["6 Arbiter<br/>typed proposal"]
  end
  subgraph R3["Decide (code)"]
    direction LR
    G["7 Kill rule<br/>unrebutted loss → dies"] --> H["8 Validators<br/>deterministic veto + red team"] --> I["9 Bill + router<br/>checks your mandate"]
  end
  subgraph R4["Act and learn (Rust)"]
    direction LR
    J["10 Execute<br/>OMS → risk → policy → sign"] --> K["11 Exit watcher<br/>stop / target"] --> L["12 Score<br/>every idea"]
  end
  R1 --> R2 --> R3 --> R4
```

### 2.4 What a user does

```mermaid
sequenceDiagram
  participant U as You (wallet)
  participant S as Workspace
  participant X as slash-exec (Rust)
  participant H as Hyperliquid
  U->>S: Sign in (SIWE, one free signature)
  U->>S: Sign mandate (EIP-712): markets, size, leverage, expiry
  S->>X: activate (signature verified again)
  U->>H: approveAgent (expires · can trade, never withdraw)
  loop every cycle, 24/7
    S->>S: screen → debate → validate → Bill
    X->>H: signed IOC order (only if every gate passes)
  end
  U->>S: Revoke anytime → cancel all, delete key
```

## 3. Security design

- **Permission tiers:**
  - The **wallet** is the only key that can withdraw, sign the mandate, or approve and revoke the agent.
  - The **agent key** signs only `order`, `cancel` and `scheduleCancel` (a Rust `AgentAction` enum), and Hyperliquid
    refuses withdrawals from it.
  - **Society LLMs** have no keys and no tools (invariant I2).
  - **Chat** is read-only, plus a mandate *draft* that only the wallet can sign.
  - **Anonymous visitors** get 401 on every agent, account and LLM route.
- **One hash (I5):** the mandate is canonicalised (RFC 8785) and hashed once. The same hash is compiled into the signer
  policy and the risk config, and any mismatch moves the OMS to `HaltedMismatch`. For EVM venues the same hash is designed to
  drive an ERC-7579 `SlashGuardHook`, built and tested with Foundry but not yet integrated into the running system.
- **Untrusted text** (news, token names, social posts) never reaches a privileged agent directly; a quarantined
  extractor turns it into typed fields first.
- **Data:** a wallet address is the only identifier; there is no email, name or KYC. Society models never see a user's
  portfolio. LLM records are redacted and deleted after 90 days.

**The nine invariants** (enforced in code, checked on every change):

| ID | Invariant |
|---|---|
| I1 | The platform never holds a key that can move user funds to a non-user address. |
| I2 | No LLM-driven component has an execute, withdraw, transfer or approve tool. |
| I3 | Raw untrusted text never enters a privileged agent context; it goes through a quarantined extractor. |
| I4 | Memory never authorizes value movement; only the signed mandate does. |
| I5 | The mandate is compiled into every enforcement layer under one hash; any mismatch halts. |
| I6 | Every order carries a client id derived from `proposal_id` + slice, so it cannot execute twice. |
| I7 | Research and backtests use only data available before the decision time. |
| I8 | Secrets never appear in code, prompts, memory, logs or test fixtures. |
| I9 | No mock data in runtime code: a real source, an explicit empty state, or fail closed. |

## 4. Testing

| Suite | Result (19 Oct 2026) |
|---|---|
| Rust (`cargo test --workspace`, clippy `-D warnings`) | 365 passed · clippy clean |
| Python (`pytest`, ruff) | 746 passed · ruff clean |
| Web (vitest, lint, build) | 536 passed · lint clean · build OK |
| On chain (verification script against the public explorer) | **50/50 verified** |

| Representative test | Expected result |
|---|---|
| `test_injection.py`: 57 injection payloads, 12 vectors, scripted fully compromised model | every payload neutralized |
| `test_invariant_i2_no_execution_tools_registered` | no agent can hold an execute, withdraw, transfer or approve tool |
| `mandate_hash_mismatch_halts_the_account_i5` | a one-bit mismatch halts signing |
| `a_proposal_is_executed_at_most_once_i6` | a replayed proposal never produces a second order |
| `egress-and-invariants.test.ts` | the browser dock never sends its key; 13 fund-moving actions refused |
| signing vectors vs `hyperliquid-python-sdk` | 12 action types byte-identical on both networks |

## 5. See it on chain

No account needed. Times show in your local time zone.

| What | Link |
|---|---|
| Agent account: every order, cancel and fill | [0xB251AaA0…](https://app.hyperliquid-testnet.xyz/explorer/address/0xB251AaA073e13009c58472ae3Ac91D7b19da7b28) |
| Agent BTC short: entry (block 738872154) | [0x881fae5d…](https://app.hyperliquid-testnet.xyz/explorer/tx/0x881fae5d3b81d8548999042c0a4b5a010e00c642d684f7262be859affa85b23f) |
| Same trade: exit watcher closes at the stop (block 738950361) | [0x1bdf13de…](https://app.hyperliquid-testnet.xyz/explorer/tx/0x1bdf13de04ffade51d58042c0b7cd90102002bc39ff2ccb7bfa7bf30c3f387cf) |
| Owner's mainnet order from the browser dock (block 1187691116) | [0xafa1177c…](https://app.hyperliquid.xyz/explorer/tx/0xafa1177c5ceda8dcb11a0446caba6c0201ba0061f7e0c7ae5369c2cf1be182c7) |

## 6. Known limitations

- Agent orders run on testnet until the mainnet gates pass; the owner's browser dock already trades on mainnet.
- No proven trading edge yet; point-in-time backtests are the next gate.
- Free-tier and budget limits on LLM calls can run out; cycles then **fail closed** and approve nothing.
- Hyperliquid's dead-man switch needs $1M of volume, so the executor never leaves orders resting (IOC only).
- The injection tests are attacks I wrote myself, and every guarantee above is tested, not formally proven.
- There is one server in one region.

## License

Copyright © 2026 Hammad Qaiser. All rights reserved. This repository is published for viewing only. No permission is
granted to use, copy, modify, distribute or build on any part of it, including the architecture, designs and diagrams
it describes. See [LICENSE](LICENSE).

## Contact

Hammad Qaiser · hammadqais2@gmail.com · [github.com/hammadqaiser](https://github.com/hammadqaiser)
