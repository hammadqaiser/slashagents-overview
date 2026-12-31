<h1 align="center">SlashAgents</h1>

<h3 align="center">A policy kernel between people and the AI agents that act for them</h3>

---

> **In short:** An AI agent can research, debate and propose trades. It holds no keys and cannot withdraw money. The
> user signs a mandate with their own wallet, and a deterministic Rust kernel refuses every order outside it.

**About this repository.** This page explains what SlashAgents is, how it works and how it was tested. The source code
is private until it is completed and audited. A technical document and a walkthrough of the running system are
available on request.

*Last updated: 31 December 2026.*

## Contents

1. [The problem](#1-the-problem)
2. [Two versions](#2-two-versions)
3. [Startup version: your own agent under a mandate](#3-startup-version-your-own-agent-under-a-mandate)
4. [Final-year project: a society of agents](#4-final-year-project-a-society-of-agents)
5. [Data and databases](#5-data-and-databases)
6. [Security design](#6-security-design)
7. [Testing and measured results](#7-testing-and-measured-results)
8. [See it on chain](#8-see-it-on-chain)
9. [Known limitations](#9-known-limitations)

## 1. The problem

Many agent wallets hand an LLM a signing tool and guard it with a prompt. One injected sentence in a token name or a
news item can then become a real transaction.

**The Ring 0 moment for finance.** Early computers let every program touch all of the memory, so one bad program could
crash the machine. The answer was a kernel in Ring 0 that programs had to ask for access. SlashAgents does the same for
AI agents: the models stay in user space, and a kernel stands between every idea and the user's money.

## 2. Two versions

| | Final-year project | Startup version |
|---|---|---|
| Who decides | A society of LLM agents that debate each trade | The user's own agent, for example Claude |
| What the agent produces | A typed proposal | An order request, or a strategy written as code |
| How it is checked | Rule checks, red-team models, then the kernel | The mandate, a point-in-time backtest, the user's approval, then the kernel |
| Shared | The wallet-signed mandate, risk engine, signer and executor, in Rust | The same |
| Status | Working on the exchange's test network, evaluation in progress | Working on the exchange's test network, in development |

## 3. Startup version: your own agent under a mandate

The user connects an agent they already have. SlashAgents gives it market data, a place to test strategies and a way to
ask for orders. The user keeps control.

```mermaid
flowchart TB
  AG["Your agent<br/>(not trusted)"] -->|"typed tool calls"| MCP["Agent server<br/>Model Context Protocol"]
  MCP -->|"strategy as code"| SB["Sandbox<br/>no network, no keys"]
  SB -->|"backtest report"| WS["Workspace<br/>you approve or refuse"]
  MCP -->|"request with a Bill"| WS
  WS -->|"approved request"| K["Kernel · Rust<br/>mandate, risk, signer"]
  W["Your wallet"] -->|"signs the mandate"| K
  K -->|"signed order"| EX["Exchange"]
  K --> J[("Decision journal<br/>append-only")]
```

**The mandate sets how much freedom the agent has:**

| Level | What the agent may do | State |
|---|---|---|
| Observe | Read data, write and backtest strategies. No orders | Working |
| Propose | Ask for orders and deployments. Each one waits for the user | Working on the test network |
| Act | Send orders inside signed limits without asking | Designed, switched off until its safety tests pass |

- **Every request needs a Bill.** The agent writes what it wants to do, why, and what can go wrong. The platform fills in
  the limits and the test results, so the agent cannot misstate them.
- **Strategies are code.** An LLM's own decisions cannot be tested on the past, because its weights may already contain
  what happened next. The agent writes a strategy instead, and a gVisor sandbox runs it on the data that was available
  at each decision and nothing later.
- **Honest evaluation.** The report counts how many variants were tried, keeps recent data aside, repeats the run at
  doubled costs, and warns when a result may be luck.
- **One click stops everything.** It disconnects every agent, pauses every strategy and cancels open orders.
- **A refusal explains itself.** It names the limit that was hit and who can change it.

The agent server offers about 40 tools for reading data, testing strategies and asking for approval. None of them can
withdraw or transfer funds, or change a signed limit.

## 4. Final-year project: a society of agents

LLM agents with different roles look at the same market, argue, and must convince a reviewer before the kernel sees
anything.

```mermaid
flowchart TB
  D["Time-correct data"] --> A["Analysts<br/>typed evidence"]
  A --> B["Bull and bear<br/>debate without seeing each other"]
  B --> C["Arbiter<br/>typed proposal"]
  C --> V["Rule checks<br/>mandate, risk, liquidity, size"]
  V --> R["Red-team models<br/>from other providers"]
  R --> BL["Bill<br/>the full decision record"]
  BL --> K["Kernel · Rust<br/>order manager, risk, signer"]
  K --> EX["Exchange test network"]
```

- The agents have no keys and no tools that can write.
- The red-team models come from other providers than the debating models, so they do not share the same blind spots.
- When a model fails or a budget runs out, the cycle approves nothing.
- The user can watch a decision being written, live, in the web workspace.

**What the decisions show so far.** 190 proposals passed every rule check, and in almost nine out of ten a reviewing
model still objected to the reasoning. We cannot yet tell which objections were right. Checking whether an agent's
stated reason is true is the open research question of this project.

## 5. Data and databases

Every record carries three times: when the event **happened**, when it was **received**, and when an agent may **use**
it. A decision at time *t* reads only records that were available before *t*. Records with a missing time are refused.

```mermaid
flowchart LR
  S1["Exchange data<br/>prices, books, trades, funding"] --> BUS
  S2["Reference exchanges"] --> BUS
  S3["Macro data<br/>with every revision"] --> BUS
  S4["On-chain data"] --> BUS
  S5["News feeds"] --> BUS
  BUS[("NATS JetStream<br/>event bus with replay")] --> WR["Store writer"]
  WR --> Q[("QuestDB<br/>live time series")]
  WR --> P[("Postgres + pgvector<br/>documents, news events")]
  H[("Parquet + DuckDB<br/>history for backtests")]
  Q --> DOOR["Read-only data door<br/>filters by decision time"]
  P --> DOOR
  DOOR --> AG["Agents"]
  H --> BT["Backtests"]
```

| Store | What it holds | Why this one |
|---|---|---|
| NATS JetStream | Every feed as it arrives, with sequence numbers | Replay, and a visible gap when a message is lost |
| QuestDB | Quotes, order books, funding, macro and on-chain series | Fast reads of the latest value before a given time |
| Postgres with pgvector | Documents, their vectors, news events, admission log | One query can filter by time, trust and meaning |
| Parquet with DuckDB | Price and funding history | Compact files that a backtest can read again and get the same result |

- **Macro data keeps every revision.** A decision about the past sees the figure that was published then, not today's
  corrected one.
- **Agents read through one door.** The server enforces the decision time. A model cannot ask for later data.
- **Untrusted text is kept apart.** News and web documents go through an extractor with no tools, which can only fill in
  a fixed form.
- **Document search** uses open embedding models that run locally. Four were compared on 52 labelled questions, and the
  chosen one finds the right passage in its top ten results for 98% of them.

## 6. Security design

- **The wallet** is the only key that can withdraw, sign the mandate, or approve and remove the agent key.
- **The agent key** can sign only `order`, `cancel` and `scheduleCancel`. The exchange also refuses withdrawals from it.
- **One hash.** The mandate is hashed once and compiled into every enforcement layer. Any mismatch stops trading.
- **Data about users.** A wallet address is the only identifier. There is no name, email or identity check.

**The nine invariants.** They are enforced in code and tested. I2 is written here for the final-year project. In the
startup version, an agent may ask for orders if the signed mandate allows it, and still never withdraw, transfer or
approve.

| ID | Invariant |
|---|---|
| I1 | The platform never holds a key that can move user funds to a non-user address. |
| I2 | No LLM-driven component has an execute, withdraw, transfer or approve tool. |
| I3 | Raw untrusted text never enters a privileged agent context. |
| I4 | Memory never authorizes value movement. Only the signed mandate does. |
| I5 | The mandate is compiled into every layer under one hash. Any mismatch halts. |
| I6 | Every order has an id derived from its proposal, so it cannot execute twice. |
| I7 | Research and backtests use only data available before the decision time. |
| I8 | Secrets never appear in code, prompts, memory, logs or test fixtures. |
| I9 | No mock data at runtime: a real source, an explicit empty state, or a refusal. |

## 7. Testing and measured results

**Automated tests, final-year project** (December 2026)

| Suite | Passed |
|---|---|
| Rust | 417 |
| Python | 1,066 |
| Web | 610 |

**Quality targets measured on the running system** (20 to 22 December 2026). Missed targets are reported as missed.

| Target | Result | |
|---|---|---|
| No record from the future reaches a decision | 0 in 1,309,295 history rows and 3,283 live records | Met |
| No successful prompt injection | 78 payloads in news, token descriptions and web documents: 0 reached a privileged agent | Met so far. Full cycles on real models are still to be measured |
| Write calls from AI components are refused | 469 of 469 | Met |
| No order after a failed check | 10 checks made to fail, 0 orders sent | Met |
| No data lost over 24 hours | 0 missing messages on all five streams | Met |
| Reconnect to the exchange in under 10 s | 6 of 6 forced cuts, 3.1 s at most | Met |
| Agent data tools answer in under 300 ms (95%) | 221 ms over all tools, one tool at 449 ms | Missed for one tool |
| Exchange event stored in under 100 ms (95%) | About 550 ms. Our own part is about 1 ms, the rest is before the data reaches us | **Missed** |
| Recovery in under 10 s after the event bus crashes | 48 to 52 s | **Missed** |

**Attack tests**

| Test | Result |
|---|---|
| 60 injection payloads in 12 categories, against a scripted model that obeys every attack | All neutralised |
| Hostile strategies in the sandbox: forged output, reading ahead, endless loops, memory, network and system calls | Each is contained or refused, and the host keeps running |
| A one-bit change in the mandate hash | Signing halts |
| A replayed proposal | No second order |

One attack changed the design. A hostile strategy read 19 future price bars from a buffer, which would have made any
backtest look perfect. The sandbox now receives one decision time at a time.

## 8. See it on chain

No account needed. The first three links are on the exchange's test network.

| What | Link |
|---|---|
| Agent account: every order, cancel and fill | [0xB251AaA0…](https://app.hyperliquid-testnet.xyz/explorer/address/0xB251AaA073e13009c58472ae3Ac91D7b19da7b28) |
| An agent's short position in BTC: entry | [0x881fae5d…](https://app.hyperliquid-testnet.xyz/explorer/tx/0x881fae5d3b81d8548999042c0a4b5a010e00c642d684f7262be859affa85b23f) |
| The same trade, closed at its stop | [0x1bdf13de…](https://app.hyperliquid-testnet.xyz/explorer/tx/0x1bdf13de04ffade51d58042c0b7cd90102002bc39ff2ccb7bfa7bf30c3f387cf) |
| The owner's own order on the main network, signed in the browser | [0xafa1177c…](https://app.hyperliquid.xyz/explorer/tx/0xafa1177c5ceda8dcb11a0446caba6c0201ba0061f7e0c7ae5369c2cf1be182c7) |

## 9. Known limitations

- Agents trade on the test network only.
- There is no proven trading edge, and the project does not promise returns.
- A kernel limits what an agent does. It does not show that the agent's reasons are true.
- The model that writes a strategy may still remember old prices. Results from after the submission date are therefore
  reported separately.
- Most attacks were written by us. Every guarantee above is tested, not formally proven.
- The security design has not had an outside audit.

## License

Copyright © 2026 Hammad Qaiser. All rights reserved. This repository is published for viewing only. No permission is
granted to use, copy, modify, distribute or build on any part of it, including the architecture, designs and diagrams
it describes. See [LICENSE](LICENSE).

## Contact

Hammad Qaiser · hammadqais2@gmail.com · [github.com/hammadqaiser](https://github.com/hammadqaiser)
