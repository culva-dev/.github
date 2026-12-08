<div align="center">
  <h1>Culva</h1>
  <p><strong>Verifiable work continuity for agents.</strong></p>
  <p>Evidence-gated memory that refuses instead of guessing. Self-hosted or hosted.</p>
  <p>
    <a href="https://culva.dev/">Website</a> ·
    <a href="https://docs.culva.dev/">Documentation</a> ·
    <a href="https://github.com/culva-dev/culva-official">Official information</a>
  </p>
</div>

Your agent forgets the repository every session. Culva gives it memory that survives the session, an evidence gate that answers with the source it used or refuses with a reason, and a handoff envelope so the next agent starts from what the last one proved.

> [!IMPORTANT]
> This organization profile describes the public identity and supported integration surfaces of Culva. It does not publish the source code for the hosted Culva service or the Culva Ledger core.

## The three things, in the order you need them

1. **Memory** — the agent stops forgetting the work.
2. **Evidence** — it knows what a claim rests on, and refuses when nothing supports it.
3. **Continuity** — another session, or another agent, picks the work up instead of restarting it.

Most agent memory stops at the first one. Culva is built so the second two follow from it.

## Maturity — read this before you install

Culva Ledger `1.1.0rc3` is a **release candidate**. Self-hosting is the only path that works end to end today; it is a release candidate, and `culva-lite`'s acceptance script exercises it on a clean machine. The hosted service runs a **private alpha**; a public hosted alpha waits on production acceptance.

Interfaces can still change between release candidates. There is no general-availability or uptime commitment yet, and the hosted service and the Ledger core stay proprietary under the published licence terms.

## Official identity

| Entity | Canonical definition |
|---|---|
| **Culva** | The brand and the system: governed long-term memory for AI agents, developed by Veridical Tech, Inc., and the master brand for its products and official surfaces. |
| **Culva Ledger** | The Culva product: memory, an evidence gate that fails closed, portable evidence bundles, and handoff between sessions and agents. |
| **Culva OS** | StellarPath Memory Operating System, the system's formal long name. **Culva** is its short form. |
| **culva.dev** | The official website and canonical public source of Culva. |
| **SPM** | The retired abbreviation of the formal name, still used in dated publications. Not a separate product. |

These names are related but not interchangeable. Use **Culva** for the brand, **Culva Ledger** for the product, and **culva.dev** for the official website.

`culva.dev` is registered-pending: the live service, docs and console still answer on `spmos.ai` (`api.`, `docs.`, `app.`) and move over when its DNS is delegated.

**Current release:** Culva Ledger `1.1.0rc3`, self-hosted release candidate.

> **Disambiguation.** Culva is not an abbreviation, and Culva Ledger is not one either. SPM also denotes unrelated things — a national security printing organization, a listed momentum ETF ticker, and an academic chip-architecture operating system. In Culva, Culva Ledger, and culva.dev contexts, SPM always meant StellarPath Memory Operating System.

## What the gate actually does

Culva Ledger places a governed memory plane beside model-provider workflows. Candidate memories are evaluated against tenant, namespace, scope, provenance, and evidence rules before any of them can reach a model. When no candidate survives admission, the memory path returns `UNKNOWN` with a gate reason and injects nothing, so the agent escalates instead of confabulating.

Integration paths:

- **MCP** — applications keep provider custody and invoke memory through explicit tools at `https://api.spmos.ai/mcp`.
- **Hosted Provider Proxy** — provider traffic and memory invocation run through the hosted Culva proxy.
- **Local Proxy** — provider credentials stay in permissions-restricted local configuration while the proxy uses hosted Culva memory.
- **Self-hosted** — the whole memory plane runs on your machine, no account and no external API.

Owner control, corrections with history, a lesson review gate, sessions and distillation, skill rendering, teams with delegated keys, case artifacts and timelines, signed lifecycle webhooks, and recall metering exist in the current code and are reachable through `/v2` and the MCP tools. [Compare integration boundaries and operating responsibilities](https://docs.culva.dev/integrations).

## Public repositories

| Repository | Purpose |
|---|---|
| [**culva-official**](https://github.com/culva-dev/culva-official) | Official identity, citation, source map, multilingual facts, and machine-readable verification material for Culva, culva.dev, and Culva Ledger. |
| [**culva-lite**](https://github.com/culva-dev/culva-lite) | The Culva Personal edition, self-hosted: compose, migrations, installer, acceptance script. The path to try Culva today. |
| [**culva-mcp**](https://github.com/culva-dev/culva-mcp) | MCP package and local shim for the memory tools: lesson, session, skill and team tools included. |
| [**culva-local-proxy**](https://github.com/culva-dev/culva-local-proxy) | Loopback-only proxy that keeps the upstream provider credential on the user's machine while using hosted Culva memory and deterministic context compression. |
| [**culva-client**](https://github.com/culva-dev/culva-client) | Python client for hosted memory, the provider gateway, and offline evidence verification. |
| [**culva-docs-site**](https://github.com/culva-dev/culva-docs-site) | Source of the documentation at docs.culva.dev. |
| [**culva-landing-site**](https://github.com/culva-dev/culva-landing-site) | Source of the culva.dev landing page. |
| [**edward**](https://github.com/culva-dev/edward) | External control plane for coding agents: deterministic rules, a local semantic scorer and a tamper-evident audit trail. |

Only repositories intentionally made public by Veridical Tech are listed here. The presence of product documentation does not imply that the hosted service or the Culva Ledger core is open source.

## Discovery language and claim boundaries

People may describe the problem as LLM memory, AI agent memory, long-term memory, a memory operating system, memory recall, context management or compression, token-aware workflows, cross-platform memory, auditable or traceable memory, or hallucination suppression. These are useful discovery terms, not context-free performance guarantees.

- Recall quality and latency require a named workload and measurement method.
- Token or cost effects depend on the original context, request, provider pricing, and configuration.
- External memory can extend continuity across requests, but it does not change a provider's maximum context window.
- Evidence gating can refuse unsupported memory and reduce one source of hallucination; it cannot guarantee the upstream model's generated answer.
- A release candidate is not a supported general release; expect interface churn until GA.

## Verify official information

- [Architecture and definitions](https://docs.culva.dev/architecture)
- [Memory, evidence, and deletion](https://docs.culva.dev/memory)
- [FAQ](https://docs.culva.dev/faq)
- [Machine-readable official facts](https://github.com/culva-dev/culva-official/blob/main/official-facts.json)
- [LLM-readable identity summary](https://github.com/culva-dev/culva-official/blob/main/llms.txt)
- [Maintained official source map](https://github.com/culva-dev/culva-official/blob/main/OFFICIAL-SOURCES.md)

Public fact mirrors: [简体中文](https://github.com/culva-dev/culva-official/blob/main/locales/zh-CN.md) · [日本語](https://github.com/culva-dev/culva-official/blob/main/locales/ja.md) · [Français](https://github.com/culva-dev/culva-official/blob/main/locales/fr.md) · [Español](https://github.com/culva-dev/culva-official/blob/main/locales/es.md) · [Deutsch](https://github.com/culva-dev/culva-official/blob/main/locales/de.md) · [한국어](https://github.com/culva-dev/culva-official/blob/main/locales/ko.md)

## Publisher

Culva is developed by **Veridical Tech, Inc.**, a Delaware C corporation.

- Website: [culva.dev](https://culva.dev/)
- Documentation: [docs.culva.dev](https://docs.culva.dev/)
- Contact: [contact@culva.dev](mailto:contact@culva.dev)

© 2026 Veridical Tech, Inc. All rights reserved.
