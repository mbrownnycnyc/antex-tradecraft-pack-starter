# Contributing and governance

## Draft-until-reviewed

Every pack here is `Status: draft`. Writing a pack does not deploy it. Deception reaches a client
only after a human reviews the pack and promotes it into the product, and only once a signed policy
raises the deception mode for `suspect`/`confirmed` clients. This repo never raises a mode.

## Binding rules (ANTEX Rules of Engagement)

- **Poison, not venom.** Every technique is something the attacker *interacts with*, never something
  ANTEX injects into the attacker's host. No hack-back. Cost-raising containment is GTFO's, out of
  band - a pack may *signal* a verdict, never execute an attack.
- **Allowlisted clients are never deceived.** Normal users, search engines, uptime monitors and
  named testers always get the real application. A lure that could fire on a legitimate scanner or
  health check is a defect.
- **Defender-owned surfaces only.** Decoys, honey DNS and shadows live on names and ranges the owner
  owns or is contracted to defend.
- **Stateful lures only.** A lure must match the agent's current hypothesis and stay consistent on
  re-check. Design for cost asymmetry; cap any LLM-backed responder.
- **No real values in the repository.** Owner upstreams, hosts and tokens live only in gitignored
  `config/*.private.yaml`. Everything committed is generic (`example.lan`, `192.0.2.0/24`, personas
  `dana`/`lee`). Public bulletin IOCs may be cited as source reference; committed decoy artifacts use
  generic placeholders.
- **ASCII only** in every file and log.

## Review checklist before promotion

1. Re-read the pack's edge cases - confirm no lure fires on an allowlisted scanner/monitor/tester and
   none acts against the caller's host.
2. Confirm every technique is stateful and consistent on re-check, and that any responder is cost-
   capped.
3. Confirm the Engage ids exist in `antex/docs/engage-coverage.json` (or were verified against
   engage.mitre.org) and the coverage words are honest.
4. Confirm decoy values are generic - no real upstream, host, token or secret.
5. Copy `<id>.md` + `<id>.coverage.json` into `antex/docs/tradecraft/`; add the index row.
