### Hi, I'm Oleksandr 👋

**Software Architect & Technical Lead · Applied AI & Agentic Delivery**

20 years of shipping production software as CTO, Solution Architect and Tech Lead across SaaS, marketplaces, eCommerce, logistics and IoT. These days I design and build **AI agents and the architecture around them**, and I lead the teams that ship them.

📍 Croatia · Remote (EU time zone) · B2B contractor
💼 Open to contract and full-time remote roles: Software Architect, Tech Lead, AI Engineering Lead

---

#### Formally verified rules for AI agents

I use Rattle to verify when AI agents may act, how much they can spend and how operators can stop them. All eleven projects are open source under Apache 2.0.

| Project | Proven property | GitHub Actions |
| --- | --- | --- |
| [Payment Guard](https://github.com/asdat/rattle-payment-guard) | Two reviewers must approve the same ticket. The simulator blocks repeat debits and escalates risky requests. | [AnTT](https://github.com/asdat/rattle-payment-guard/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-payment-guard/actions/workflows/check.yml) |
| [Agent Runtime & Firewall](https://github.com/asdat/rattle-agent-runtime) · [Guide](https://asdat.github.io/rattle-agent-runtime/guide.html) · [Benchmarks](https://github.com/asdat/rattle-agent-runtime/blob/main/BENCHMARKS.md) | The MCP proxy requires all twelve checks. A veto preserves balances and attempts. High-risk calls need approval for the exact ticket. | [AnTT](https://github.com/asdat/rattle-agent-runtime/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-agent-runtime/actions/workflows/check.yml) |
| [Token Meter](https://github.com/asdat/rattle-token-meter) | Cached tokens are priced once. The total equals the three line items and fits in u64. | [AnTT](https://github.com/asdat/rattle-token-meter/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-token-meter/actions/workflows/check.yml) |
| [Quota Pool](https://github.com/asdat/rattle-quota-pool) | Private funds are used first. A rejected request leaves both balances and the request ID unchanged. | [AnTT](https://github.com/asdat/rattle-quota-pool/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-quota-pool/actions/workflows/check.yml) |
| [Usage Ledger](https://github.com/asdat/rattle-usage-ledger) | Accepted deltas sum to the latest reading from a zero start. Replays and reports after finalization add nothing. | [AnTT](https://github.com/asdat/rattle-usage-ledger/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-usage-ledger/actions/workflows/check.yml) |
| [Kill Switch](https://github.com/asdat/rattle-kill-switch) | One operator can stop new work. Two distinct operators must restart the gate, and tickets from before the stop stay invalid. | [AnTT](https://github.com/asdat/rattle-kill-switch/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-kill-switch/actions/workflows/check.yml) |
| [Approval](https://github.com/asdat/rattle-approval) | Only the author can use an approval, once, after both designated reviewers vote. Either reviewer can veto before use. | [AnTT](https://github.com/asdat/rattle-approval/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-approval/actions/workflows/check.yml) |
| [Rate Limiter](https://github.com/asdat/rattle-rate-limiter) | A bucket can spend only its starting balance plus refill. A throttled request gets the earliest retry delay if no other request consumes tokens. | [AnTT](https://github.com/asdat/rattle-rate-limiter/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-rate-limiter/actions/workflows/check.yml) |
| [Permissions](https://github.com/asdat/rattle-permissions) | Each delegation preserves the resource and can only narrow rights and lifetime. Revoking a grant blocks its descendants on the next full check. | [AnTT](https://github.com/asdat/rattle-permissions/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-permissions/actions/workflows/check.yml) |
| [AI Budget](https://github.com/asdat/rattle-ai-budget) | Agents share one spending cap. Settling a reservation releases unused funds and prevents a second charge against that reservation. | [AnTT](https://github.com/asdat/rattle-ai-budget/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-ai-budget/actions/workflows/check.yml) |
| [Agent Guard](https://github.com/asdat/rattle-agent-guard) | Changing the target of an approved write invalidates the approval. A rejected request leaves every counter unchanged. | [AnTT](https://github.com/asdat/rattle-agent-guard/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-agent-guard/actions/workflows/check.yml) |

**Agent Firewall 1.0 candidate** · [Team console tour](https://asdat.github.io/rattle-agent-runtime/team-guide.html) · [Private pilot](https://github.com/asdat/rattle-agent-runtime/tree/v1.0.0-rc.1/deploy) · [Retry experiments](https://github.com/asdat/rattle-agent-runtime/blob/v1.0.0-rc.1/RETRY.md)

[Try the Agent Firewall Playground](https://asdat.github.io/rattle-agent-runtime/) · [Connect with REST, MCP, Python or TypeScript](https://github.com/asdat/rattle-agent-runtime/blob/main/INTEGRATION.md)

The proofs cover the core functions. The host authenticates grants and approvals, supplies trusted prices, readings, time and current revocations, commits updates in order and enforces provider limits.

[**Explore all nineteen Rattle projects →**](https://github.com/asdat/awesome-rattle) · [See the two-agent trace](https://github.com/asdat/rattle-ai-budget/blob/main/tests/team.expected) · [Try the playground](https://asdat.github.io/rattle-playground/)

#### 🤖 What I work on

- **AI-native delivery**: multi-agent engineering platforms (task → code → tests → review → release), agents that write and run e2e tests, AI tooling for product, HR and BD teams
- **Semantic search & LLM products**: text and image embeddings (OpenAI CLIP, BAAI/bge), vector search (Qdrant), LLM product flows
- **Architecture & modernization**: moving large legacy systems to modern stacks without stopping delivery
- **Engineering leadership**: RFCs, code review, CI/CD quality gates, observability, security standards (ISO 27001 / SOC 2 level), mentoring and hiring

#### 📈 Selected results

- A 2-person team plus AI agents delivered **2.2–3.4× more per FTE** than the team's own 5-year history
- Moved a **133k-LOC Symfony monolith** from GKE to Cloudflare Workers + D1
- Cut infrastructure cost **~73%** (≈$5.5k → $1.5k per month) with all environments kept; migrated ~40 repos from GitLab Premium to GitHub
- Query time **30 s → 1–2 s** on a 20M+ document collection
- Heavy queue processing **7 days → 4 hours**
- Map rendering **400 → 260,000+** points on a connected-cars platform

#### 🛠 Stack

**AI:** Claude Agent SDK · OpenAI API · CLIP · BAAI/bge · embeddings · Qdrant
**Formal verification** · Rattle · AnTT · Z3

**Backend:** Node.js · TypeScript · NestJS · Express · PHP · Symfony · Laravel · Python
**Frontend:** Vue 3 · React · Angular · Storybook · Playwright
**Data:** PostgreSQL · MySQL · Redis · DynamoDB · BigQuery · Elasticsearch · RabbitMQ
**Cloud:** Cloudflare Workers / D1 / R2 · AWS · GCP · Azure · Docker · Kubernetes
**Quality & security:** Pact · Jest · PHPUnit · Sentry · Grafana · Auth0 · Okta · OAuth2/OIDC

---

#### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/aleksandrdatsko) · alexandr.datsko@gmail.com
