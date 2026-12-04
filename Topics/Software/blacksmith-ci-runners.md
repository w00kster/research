# Blacksmith

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: ci, runners, github-actions, infrastructure, developers

## Overview

Blacksmith provides high-performance hosted GitHub Actions runners and CI infrastructure designed to reduce build, test, and deployment durations while retaining GitHub Actions workflows.

## Key Points

- **Runner acceleration**: Offers faster machines and caching designed for CI workloads.
- **GitHub Actions compatibility**: Intended to replace standard runner labels with minimal workflow changes.
- **Build caching**: Focuses on dependency and artifact caching to reduce repeated setup work.
- **Usage metrics**: Provides visibility into job duration, runner usage, and optimization opportunities.

## Problem/Motivation

CI queues and repeated dependency/setup work waste developer time and increase feedback latency. Blacksmith separates existing workflow semantics from the underlying hosted runner infrastructure.

## Relevant Resources

- [Blacksmith](https://www.blacksmith.sh/) — Official product overview and documentation
- [GitHub Actions documentation](https://docs.github.com/actions) — Workflow and runner context
- Related topics: [[warp-factories]], [[home-repo-pattern]]

## Next Steps

- [ ] Benchmark representative workflows against hosted GitHub runners
- [ ] Evaluate cache hit rates and runner performance
- [ ] Review pricing, retention, security, and compliance requirements

## Notes

Runner availability and cache behavior can vary by workload and repository setup. CI changes should be tested before making hosted runners a repository default.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
