# AhaFrog

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: education, ai, python, learning-games

## Overview

AhaFrog converts PDFs, text, Markdown, and lecture notes into playable browser-based mini-games. It is designed as a self-hosted, bring-your-own-model learning system with checkpointed generation and optional Node.js sandbox repair.

## Key Points

- **Local parsing**: Text, Markdown, and PDF material is parsed locally before model generation.
- **Playable lesson output**: Each selected lesson becomes a browser mini-game stored in `courses/`.
- **Flexible providers**: Supports OpenAI-compatible providers such as OpenRouter and allows generation with an API key.
- **Resume support**: Finished lessons are checkpointed so interrupted runs can resume without paying to regenerate completed work.

## Problem/Motivation

Converting passive study material into interactive practice is time-consuming and often requires manual design. AhaFrog automates the transformation while keeping parsing local and allowing users to choose or self-host compatible model providers.

## Relevant Resources

- [AhaFrog repository](https://github.com/yh2072/ahafrog) — Source, README, pipeline documentation, and AGPL-3.0 license
- [AhaFrog documentation](https://github.com/yh2072/ahafrog/blob/main/docs/README-full.md) — Full setup, deployment, and use guidance
- Related topics: [[kid-games]], [[eduactiv8-educational-activities]]

## Next Steps

- [ ] Evaluate AhaFrog for privacy-preserving lesson generation
- [ ] Compare generated games with eduActiv8 and kid-games
- [ ] Test commercial/API-cost and checkpoint behavior

## Notes

AhaFrog requires Python 3.10+ and an OpenAI-compatible API key. Node.js 18+ enables sandbox execution and repair of generated game code; without it, generation relies on weaker syntax checks.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
