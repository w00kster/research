# OpenAPPA

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: ai, security, agents, policy, rust

## Overview

OpenAPPA is a deterministic information-flow guardrail system for AI agents. It evaluates whether sensitive data may flow from a source to a destination before each tool call and can operate in-process or as a sidecar runtime.

## Key Points

- **Deterministic policy decisions**: Uses event-log facts and declarative TOML policy rather than probabilistic model classifiers for final authorization.
- **Tool boundary protection**: Checks prompts, tool calls, tool results, and child-agent activity.
- **Validation workflow**: Provides policy parsing checks and replay-based tests for CI integration.
- **Multiple integrations**: Includes Claude Code adapters and integrations for agent proxies and custom embedding hosts.

## Problem/Motivation

Probabilistic safety classifiers alone cannot reliably guarantee that sensitive information remains within authorized tool boundaries. OpenAPPA adds a reproducible policy engine that can block or allow each agent action before execution.

## Relevant Resources

- [OpenAPPA repository](https://github.com/archestra-ai/OpenAPPA) — Engine, adapters, benchmarks, and documentation
- [OpenAPPA website](https://openappa.com) — Concepts, policy reference, benchmarks, and paper
- [Archestra AI](https://archestra.ai) — Proxy-level integration host
- Related topics: [[warp-factories]], [[case-agentic-pr-reliability]]

## Next Steps

- [ ] Evaluate policy replay in CI
- [ ] Compare runtime and sidecar deployment models
- [ ] Review benchmark methodology and false-positive tradeoffs

## Notes

OpenAPPA is a preview/RFC project and its configuration and wire formats may change. The runtime treats silence or unavailable policy state as blocking, not as permission.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
