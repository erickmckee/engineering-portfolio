# Erick McKee | AI Systems & Engineering Portfolio

**AI architecture · Applied AI engineering · Agentic systems · Engineering automation**

I design AI-enabled systems around business outcomes, operational reliability, cost control and evidence-based execution. My work spans application architecture, distributed automation, agent orchestration, machine-to-machine services and multimedia production.

[Professional website](https://klearflowai.com) · [Architecture diagrams](docs/architecture.md) · [Evidence and claims policy](docs/evidence-policy.md)

## Selected engineering work

| Project | Engineering focus | Evidence status |
| --- | --- | --- |
| KlearForge | Local-first application engineering and verification | Implemented capabilities documented in the private project; automated test suite |
| Distributed agent execution | Controlled remote work and durable execution | Integrated release merged December 2026; restart, no-replay and rollback exercised on a native Windows worker |
| KlearFlow Relay | Machine-to-machine commercial intelligence | Live service; testnet payment proofs plus one independent external mainnet micro-payment |
| Studio Vocal Forge | Consent-based AI voice and narration production | Application design and production workflow |
| Autonomous Asset Factory | Evidence-led automation and decision support | Execution kernel and deployment-readiness capabilities documented |

## 1. KlearForge — controlled AI application engineering

**Problem:** AI-generated changes must be reliable, traceable and reversible rather than merely plausible.

**Approach:** A local-first application engineering environment that combines AI-assisted planning and implementation with deterministic verification, guarded writes, backups, repair attempts, browser-based checks and rollback. Planner, builder and repair roles are bounded: the planner cannot write files, the builder emits typed file operations, and repository content is treated as untrusted input.

```mermaid
flowchart LR
    A[Requirements] --> B[Plan and implement]
    B --> C[Verify changes]
    C --> D{Checks pass?}
    D -->|Yes| E[Review and release]
    D -->|No| F[Repair or revert]
    F --> C
```

**Engineering highlights:** Python, TypeScript, React, Vite, Git, Playwright, local and hosted model integrations.

- Backup of every touched file before a change; deterministic rollback by backup ID.
- Guarded writes that block path traversal, secrets and dependency or build directories.
- Bounded multi-step repair loop, each attempt re-verified before the next.
- Snapshots taken only after verification passes; ship readiness bound to the exact source that was verified.
- Browser verification computed from a real headless browser (console errors, failed requests, desktop and mobile viewports), never narrated by a model.
- Durable resumable run graphs with side-effect replay protection, a provider routing policy, and a cost ledger that keeps actual, estimated and unknown cost distinct.
- Credentials held in an OS-backed store with redacted audit events and no plaintext fallback.

## 2. Distributed agent execution — controlled remote work

**Problem:** Coordinate workloads across machines without losing accountability, duplicating side effects or depending on a single workstation.

**Approach:** Separate orchestration, execution and evidence collection. Work is routed through controlled interfaces and reconciled against recorded outcomes. Recovery is treated as part of the execution lifecycle rather than as an afterthought. Each authorized dispatch is claimed once, so a repeated request is refused rather than replayed.

```mermaid
flowchart LR
    A[Authorized request] --> B[Work coordinator]
    B --> C[Execution worker]
    C --> D[Verification and receipts]
    D --> E[Outcome or recovery]
```

**Engineering highlights:** Python, Windows and Linux environments, GitHub Actions, local model inference, durable execution state.

**Evidence:**
- An integrated worker-execution release was merged in December 2026. The release review distinguished environmental test failures from regressions and documented a passing focused test suite.
- On a native Windows worker, a controlled exercise covered graceful restart, duplicate-dispatch refusal, rollback to a prior release and restoration, with preserved state verified before and after each phase.

**Limits:** Regression-suite and production-cutover acceptance are not claimed. This is evidence of integration, recovery behavior and testing, not of unlimited autonomous execution or production uptime.

## 3. KlearFlow Relay — agent-accessible revenue intelligence

**Problem:** Software agents need machine-readable services that can be discovered and invoked without traditional account-centric workflows.

**Approach:** A service interface for revenue opportunity assessment and recovery decisions, incorporating structured inputs, capability discovery and machine-to-machine payment protocols. Discovery is free; unpaid requests receive a payment quote, and malformed paid requests are rejected before settlement so they are not charged.

**Engineering highlights:** HTTP APIs, Model Context Protocol (MCP), OpenAPI, x402, input validation, transaction settlement integration.

**Evidence:** Project documentation records testnet settlement proofs for both paid capabilities and one independent external mainnet micro-payment for one of them. No revenue scale or customer adoption claim is made here.

## 4. Studio Vocal Forge — AI narration and multimedia production

**Problem:** Producing consistent narration for presentations and other long-form content requires more than a single text-to-speech request.

**Approach:** A consent-based voice production workflow encompassing voice profiles, script preparation, chunked synthesis for long scripts, review and final media assembly. Voice creation is gated on explicit consent certification, per-user data isolation is specified, and provider integrations are kept behind an adapter separate from the user-facing workflow.

**Engineering focus:** React, TypeScript, audio processing, text-to-speech, provider abstraction, consent and privacy. These are project design and workflow capabilities; the portfolio does not claim that every voice provider or production feature has been commissioned.

No private voice recordings, cloned voice samples or third-party presentation materials are included.

## 5. Autonomous Asset Factory — evidence-led decision automation

**Problem:** Automation can mistake generated output for real-world results and scale unproven ideas.

**Approach:** Separate opportunity discovery, evidence assessment, decisions, execution and outcome verification. Restrict consequential actions when required evidence or integrations are unavailable.

**Engineering highlights:** Node.js, structured state transitions, job orchestration, health checks, deployment readiness, external evidence and execution receipts. The documented execution kernel distinguishes failed attempts and local artifacts from live outcomes.

## Engineering principles

- Start with the outcome and evaluate whether automation is warranted.
- Reuse existing capabilities before introducing new infrastructure.
- Separate planning, execution, verification and release authority.
- Prefer deterministic tests and observed results to model-generated assurances.
- Design for bounded permissions, cost awareness, recovery and traceability.
- Distinguish proposed capabilities, implemented features, verified tests and real-world outcomes.

## Technology overview

| Area | Technologies and approaches |
| --- | --- |
| Application engineering | Python, JavaScript/TypeScript, React, Vite, Node.js |
| AI systems | LLM integrations, local inference, tool calling, MCP |
| Interfaces | HTTP APIs, OpenAPI, structured contracts, x402 |
| Engineering operations | Git, GitHub Actions, Playwright, automated verification |
| Infrastructure | Windows/Linux workers, cloud deployment, local-first execution |
| Media | Text-to-speech, audio processing, multimedia workflows |

## About this repository

This is a curated engineering portfolio, not an open-source distribution of the underlying projects. All rights reserved. Diagrams illustrate concepts rather than production topology. No screenshots are included; none have been approved for publication. Proprietary code, infrastructure details, credentials, customer data and private source history are intentionally excluded. Project evidence and approved demonstrations can be discussed during a technical interview or engagement.
