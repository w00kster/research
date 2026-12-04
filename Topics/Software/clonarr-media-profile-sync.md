# Clonarr

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: media, radarr, sonarr, trash-guides, golang

## Overview

Clonarr is a self-hosted visual synchronization tool for Radarr and Sonarr quality profiles and custom formats sourced from TRaSH Guides. It provides comparison, dry-run preview, rollback, notifications, and auto-sync in a browser UI.

## Key Points

- **Visual profile management**: Browse and customize custom formats, quality profiles, scores, quality sizes, and naming schemes.
- **Safe synchronization**: Dry-run plans show changes before applying them, with history and rollback support.
- **Auto-sync**: Detects guide or ARR changes and can apply, notify, or pause based on user settings.
- **Docker-first operation**: Runs behind a local or reverse-proxy web interface with persistent configuration.

## Problem/Motivation

Radarr/Sonarr configuration is difficult to maintain consistently by hand, particularly across multiple instances and changing TRaSH Guides. Clonarr makes the desired-state model visible and reversible.

## Relevant Resources

- [Clonarr repository](https://github.com/ProphetSe7en/clonarr) — Source, Docker setup, security notes, and docs
- [TRaSH Guides](https://trash-guides.info/) — Upstream profile and custom-format data
- Related topics: [[tdarr-distributed-transcoding]], [[arr-stack-media-automation]]

## Next Steps

- [ ] Test dry-run and rollback against disposable ARR instances
- [ ] Evaluate trusted-network and reverse-proxy authentication boundaries
- [ ] Compare profile synchronization with Recyclarr workflows

## Notes

Clonarr stores ARR API keys and configuration in `/config`; the README explicitly warns that secrets are plaintext and must be protected through host-level storage and backup controls.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
