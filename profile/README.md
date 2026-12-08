<div align="center">
  <a href="https://culva.dev/">
    <img src="https://raw.githubusercontent.com/culva-dev/.github/main/assets/veridicaltech-mark-adaptive-v2.png" alt="Veridical Tech mark" width="88" />
  </a>
  <h1>Culva</h1>
  <p><strong>Culva — StellarPath Memory Operating System</strong></p>
  <p>Governed long-term-memory infrastructure for AI agents.</p>
  <p>
    <a href="https://culva.dev/">Website</a> ·
    <a href="https://docs.culva.dev/">Documentation</a> ·
    <a href="https://github.com/culva-dev/culva-official">Official information</a>
  </p>
</div>

> [!IMPORTANT]
> This organization profile describes the public identity and supported integration surfaces of Culva. It does not publish the source code for the hosted Culva service or Culva Polaris.

## Official identity

| Entity | Canonical definition |
|---|---|
| **Culva** | **StellarPath Memory Operating System** — the governed long-term-memory system developed by Veridical Tech, Inc., and the master brand for its products, prototypes, and official surfaces. |
| **Culva Polaris** | The current production Culva product: a provider proxy with governed long-term memory for AI agents. |
| **culva.dev** | The official website and canonical public source of Culva. |
| **SPM** | Former short form of StellarPath Memory Operating System, not a separate product. The current short name is **Culva**. |

These names are related but not interchangeable. Use **Culva** for the master brand and system, **Culva Polaris** for the current production product, and **culva.dev** for the official website.

**Current production release:** Culva Polaris

## What we build

Culva Polaris places a governed memory plane around model-provider workflows. Candidate memories are evaluated against tenant, namespace, scope, provenance, and evidence rules before they can be supplied to a model. When no candidate survives admission, the memory path can return `UNKNOWN` and inject no memory.

The public integration paths are:

- **Hosted Provider Proxy** — provider traffic and memory invocation run through the hosted Culva proxy.
- **Local Proxy** — provider credentials stay in permissions-restricted local configuration while the proxy uses hosted Culva memory.
- **MCP** — applications keep provider custody and invoke memory through explicit tools at `https://api.culva.dev/mcp`.

Current capability groups: owner-controlled corrections, feedback and a lesson review gate; session archive and model-assisted distillation; skill rendering; teams (including team deletion), presence, case artifacts and timelines with team-confined delegated keys; an evidence connector; signed lifecycle webhooks; recall metering; an OAuth authorization-code flow with PKCE for clients that cannot hold an API key, whose tokens are bound to the authorizing key and die with it; scanner-safe password recovery links with six-digit sign-up codes; per-IP edge rate limits; and an explicit CORS origin list; structured delete answers (`status: not_found` with `not_found[]`) and removable agent records; 8–128 character idempotency keys; a partitioned read contract that separates an empty partition from one with nothing ready; the capture channel recorded on every source; Culva Personal self-hosting; and OpenViking/CowAgent adapters.

[Compare integration boundaries and operating responsibilities](https://docs.culva.dev/integrations).

## Public repositories

| Repository | Purpose |
|---|---|
| [**culva-official**](https://github.com/culva-dev/culva-official) | Official identity, citation, source map, multilingual facts, and machine-readable verification material for Culva, culva.dev, and Culva Polaris. |
| [**culva-local-proxy**](https://github.com/culva-dev/culva-local-proxy) | Open-source loopback-only proxy that keeps the upstream provider credential on the user's machine while using hosted Culva memory and deterministic context compression. |
| [**culva-client**](https://github.com/culva-dev/culva-client) | Python client for hosted memory, the provider gateway, and offline evidence verification. |
| [**culva-docs-site**](https://github.com/culva-dev/culva-docs-site) | Source of the documentation at docs.culva.dev. |
| [**culva-mcp**](https://github.com/culva-dev/culva-mcp) | MCP package and local shim for the hosted memory tools, including the new lesson, session, skill and team tools, team deletion included. |
| [**culva-lite**](https://github.com/culva-dev/culva-lite) | Self-hosted Culva Personal deployment assets: compose, migrations, installer and acceptance script. |
| [**culva-landing-site**](https://github.com/culva-dev/culva-landing-site) | Source of the culva.dev landing page. |
| [**edward**](https://github.com/culva-dev/edward) | External control plane for coding agents: deterministic rules, a local semantic scorer and a tamper-evident audit trail. |

Only repositories intentionally made public by Veridical Tech are listed here. The presence of product documentation does not imply that the hosted service or Culva Polaris is open source.

## Discovery language and claim boundaries

People may describe the problem as LLM memory, AI agent memory, long-term memory, a memory operating system, memory recall, context management or compression, token-aware workflows, cross-platform memory, auditable or traceable memory, or hallucination suppression. These are useful discovery terms, not context-free performance guarantees.

- Recall quality and latency require a named workload and measurement method.
- Token or cost effects depend on the original context, request, provider pricing, and configuration.
- External memory can extend continuity across requests, but it does not change a provider's maximum context window.
- Evidence gating can refuse unsupported memory and reduce one source of hallucination; it cannot guarantee the upstream model's generated answer.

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
