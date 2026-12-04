# Homarr

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: dashboard, homelab, docker, smart-home, self-hosted

## Overview

Homarr is a customizable, Docker-first self-hosted dashboard for organizing and monitoring applications and infrastructure. It provides drag-and-drop boards, widgets, icons, integrations, authentication, permissions, and live service status.

## Key Points

- **Web-managed dashboard**: Boards, applications, integrations, and widgets are configured through a browser rather than YAML.
- **Broad integrations**: Supports media, download, container, network, and system information sources.
- **Identity controls**: Includes credentials, OIDC/LDAP, and board/user permissions.
- **Persistent deployment**: Uses persistent application storage and an encryption key for integration secrets.

## Problem/Motivation

Homelab users need a central operational view across otherwise separate web applications. Homarr reduces navigation and monitoring overhead while keeping configuration local.

## Relevant Resources

- [Homarr](https://homarr.dev/) — Official project site and documentation
- [Homarr GitHub organization](https://github.com/homarr-labs) — Source and community resources
- [Homarr installation docs](https://homarr.dev/docs/installation/) — Docker and deployment guidance
- Related topics: [[glance]], [[homehub-smart-home-controller]], [[dockpeek-container-inspection-tool]]

## Next Steps

- [ ] Compare Homarr with Glance and Homepage-style dashboards
- [ ] Test Docker socket, OIDC, and widget integrations
- [ ] Define backup and encryption-key recovery procedures

## Notes

Homarr is intended for small-to-medium self-hosted deployments and should be treated as an operational UI rather than an authoritative monitoring or alerting system.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
