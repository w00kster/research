# Silo Media Server

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: media-server, self-hosted, go, react, docker

## Overview

Silo is a pre-release self-hosted media server for films, series, audiobooks, ebooks, podcasts, and manga. It combines catalog management, direct/remux/transcode playback, household profiles, and Jellyfin-compatible client APIs.

## Key Points

- **Unified library**: Organizes multiple media types and metadata providers in one catalog.
- **Playback flexibility**: Supports direct play, remux, and transcoding with VA-API, Quick Sync, or NVENC.
- **Distributed scaling**: Supports integrated omnibus deployment, transcode nodes, and proxy-node layouts.
- **Client compatibility**: Includes Jellyfin/Emby-compatible APIs alongside its native web app.

## Problem/Motivation

Many media deployments require separate systems for library indexing, playback, household access, and transcoding. Silo seeks to consolidate these concerns into one admin-managed server.

## Relevant Resources

- [Silo repository](https://github.com/Silo-Server/silo-server) — Source, Compose deployments, API contracts, and development docs
- [Silo documentation](https://siloserver.org/docs) — Installation and configuration manual
- Related topics: [[tdarr-distributed-transcoding]], [[arr-stack-media-automation]], [[clonarr-media-profile-sync]]

## Next Steps

- [ ] Test omnibus Docker deployment and backup procedures
- [ ] Evaluate 1.0 scope and current pre-release migration risk
- [ ] Compare native APIs and Jellyfin compatibility with existing client devices

## Notes

Silo is currently pre-release and cautions that APIs, configuration, and database migrations may change. It is licensed AGPL-3.0-or-later with additional platform/trademark terms.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
