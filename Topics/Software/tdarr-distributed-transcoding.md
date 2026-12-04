# Tdarr

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: media, transcoding, ffmpeg, handbrake, distributed

## Overview

Tdarr is a distributed, conditional media-transcoding and library-management system built around FFmpeg, HandBrake, GPU/CPU workers, and configurable plugin stacks.

## Key Points

- **Server/node architecture**: A central server schedules work while nodes run on local or remote machines.
- **Conditional processing**: Plugins filter files and execute remux, transcode, subtitle, metadata, and audio actions only when needed.
- **Library analysis**: Provides health checks, statistics, property search, worker history, and scheduler controls.
- **Cross-platform deployment**: Runs on Windows, macOS, Linux, containers, and ARM-based environments.

## Problem/Motivation

Large media libraries require repetitive, auditable transcoding decisions across disparate hardware. Tdarr distributes tasks while allowing plugin stacks to standardize codec, container, subtitle, and metadata outcomes.

## Relevant Resources

- [Tdarr repository](https://github.com/HaveAGitGat/Tdarr) — Source, Docker assets, and documentation
- [Tdarr website](https://tdarr.io/) — Downloads and product information
- [Tdarr documentation](https://docs.tdarr.io/) — Installation and configuration guides
- Related topics: [[clonarr-media-profile-sync]], [[arr-stack-media-automation]], [[silo-media-server]]

## Next Steps

- [ ] Map existing ARR workflow to Tdarr plugin stacks
- [ ] Evaluate GPU worker capacity and direct-play targets
- [ ] Compare with Silo’s built-in transcoding capabilities

## Notes

Tdarr is highly modular, but plugin behavior and library-path translation require careful testing before applying bulk changes to a media collection.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
