# TASKS

Track production steps here (repo convention). One section per run.

## Bootstrap (2026-12-29)

- [x] Scaffold repo (sources, schedules, ledger, docs, samples, packs).
- [x] Seed `sources/registry.yaml` with the example sources.
- [x] Produce example packs as tests:
  - [x] `aspnet-iis-nemesiis-deception` (one-shot: Microsoft + ThreatLocker NemesIIS CVE-2026-142748)
  - [x] `okta-agent-identity-abuse` (scheduled: DOGESEC - agent Okta/identity abuse)
  - [x] `stix-feed-deception` (feed: samples/stix-bundle.example.json)
  - [x] `ncsc-cyberdefense-weekly` (scheduled: ollieatncsc) - AWAITING-SOURCE stub (listing blocked)
- [x] Record ledger entries (produced, parked, fetch-blocked).

## Review queue (human, before promotion into the ANTEX product)

- [ ] `aspnet-iis-nemesiis-deception` - confirm every lure is poison-not-venom and never fires on an
      allowlisted scanner; confirm honey web.config values are generic.
- [ ] `okta-agent-identity-abuse` - confirm honey IdP users cannot collide with real directory users.
- [ ] `stix-feed-deception` - confirm indicators become match material only, never any action on a caller.
- [ ] `ncsc-cyberdefense-weekly` - replace the stub once a harvestable post URL / RSS item is available.
