# Home Assistant Connect AUX-2

**Category**: Hardware  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: home-assistant, climate, aux, connectivity, smart-home

## Overview

Home Assistant Connect AUX-2 is an official-category device or integration entry for controlling compatible AUX HVAC equipment through Home Assistant. The exact support surface depends on the AUX unit and the integration/local network features it exposes.

## Key Points

- **Smart-climate control**: Intended to expose compatible AUX air-conditioning or heat-pump operations.
- **Home Assistant integration**: Uses Home Assistant entity, dashboard, automation, and service patterns.
- **Local-device discovery**: Device compatibility and setup should be confirmed against the official AUX-2 page and supported models.
- **Automation potential**: Enables schedules, scenes, occupancy behavior, and cross-device climate actions.

## Problem/Motivation

Climate control should participate in the same local automation and state model as lighting, presence, and energy systems. The AUX-2 integration is relevant where a compatible AUX system lacks reliable native local control.

## Relevant Resources

- [Home Assistant Connect AUX-2](https://www.home-assistant.io/connect/aux-2) — Official device/integration information
- [Home Assistant](https://www.home-assistant.io/) — Core platform documentation
- Related topics: [[homarr-self-hosted-dashboard]], [[solaredge-monitoring-system]]

## Next Steps

- [ ] Verify compatible AUX models and required hardware/network features
- [ ] Test climate entities, availability, and reconnect behavior
- [ ] Define automations with temperature and occupancy safeguards

## Notes

Do not assume every AUX-branded controller is supported. Confirm model, firmware, network protocol, cloud dependency, and regional availability from the official Home Assistant page before purchase.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
