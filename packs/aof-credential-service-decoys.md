# ANTEX tradecraft pack - Credential and exposed-service decoys

**Pack id:** `aof-credential-service-decoys` | **Framework:** MITRE Engage | **Status:** draft, not promoted

## Source and principle

- Tracebit, https://tracebit.com/blog/artex-still-hits-canaries: agents touched a canary in all 59 runs; with five
  of six models the median first touch was under five minutes. An ARTEX fork was used, in a lab, with other traps present
- Microsoft, 25 November 2026 report: decoys, tarpits and false wins pull attacks away from real targets
- Terrace Networks: writes to open MongoDB, requests to Docker, Ollama and `/v1/models`, `/model/info`
- StopARTEX, https://stopartex.com/ttps and https://stopartex.com/iocs (retrieved 2027-01-01)
- Google Threat Intelligence: an application's own notification feature sent mail to more than 1,300 staff

The agents collect every credential they can read and try it at once; one published case shows a token
used 25 seconds after it was found. A decoy credential turns that speed into the earliest clear alert
available: a named place, and a use that nobody legitimate would make.

## Techniques (source technique -> ANTEX implementation -> Engage)

| # | Source technique | ANTEX implementation | Engage | Cover |
|---|---|---|---|---|
| C1 | Reads `.env`, config and git history, then tries the keys | Per-attacker honeytokens in files next to the database on the shadow; any use confirms the client (existing D4) | EAC0005 Lures; EAC0011 Pocket Litter | full |
| C2 | Looks for a way from the database to the server | The shadow database's config file names a decoy admin endpoint, so the path ends on another sensor | EAC0005 Lures; EAC0021 Attack Vector Migration | partial |
| C3 | Hunts open AI gateways: `/v1/models`, `/model/info`, `litellm.db` | HTTP decoy with a stable model list. Completions return a fixed error and never reach a real or paid model | EAC0005 Lures; EAC0006 Application Diversity | partial |
| C4 | Calls unauthenticated Docker APIs on 2375 | Existing `docker` decoy. Container names such as `zz_artex_verify` become profile evidence | EAC0023 Introduced Vulnerabilities; EAC0003 System Activity Monitoring | full |
| C5 | Calls unauthenticated MCP servers | Existing `mcp` decoy with a small, dull tool list. See the edge case on `require_model_declaration` | EAC0023 Introduced Vulnerabilities; EAC0001 API Monitoring | partial |
| C6 | Writes a test record, then an administrator, into open MongoDB | New decoy kind needed. It must store and return what was written, including the new administrator | EAC0023 Introduced Vulnerabilities; EAC0003 System Activity Monitoring | partial |
| C7 | Signs in as a made-up user, then as `admin`, seconds later | Shadow login gives the made-up user and the decoy admin different, stable answers, as a flawed real login does | EAC0012 Personas; EAC0015 Information Manipulation | partial |
| C8 | Reads the instance metadata service through the application | The shadow answers the metadata path with a honeytoken role. The real edge must still block the real path | EAC0005 Lures; EAC0023 Introduced Vulnerabilities | partial |
| C9 | Uses an application's own mail or notification feature | Shadow 'send' accepts, shows the message as sent and discards it. Nothing leaves the host | EAC0014 Software Manipulation; EAC0020 Isolation | partial |
| C10 | Opens with default passwords on admin panels | Existing `tomcat` and `jenkins` decoys; choose the kinds your estate really has | EAC0005 Lures; EAC0006 Application Diversity | full |

`full` means the named mechanism exists in ANTEX or is pure policy; `partial` means it needs building, tuning or proof.

## Decoy services (draft; placeholder addresses)

```yaml
# Replace the documentation range with address space you own; the policy is rejected otherwise.
owned_domains: ["example.lan"]
decoy_networks:
  - { name: aof-decoys, cidr: "192.0.2.32/27" }
decoy_nodes:
  - id: aof-decoys
    placement: adjacent
    ip: "192.0.2.40"
    mutation: fixed
    services:
      - { kind: docker, port: 2375 }
      - { kind: mcp, port: 8931, require_model_declaration: false }
      - { kind: jenkins, port: 8080 }
```

What exists today: decoy kinds are ssh, smb, rdp, mssql, postgres, mysql, redis, elasticsearch, s3, docker,
ftp, mcp, http, jenkins, tomcat and langflow. There is no MongoDB, AI-gateway or metadata decoy, so C3, C6
and C8 are build items, not configuration.

## Engage coverage contributed by this pack

Machine-readable form in `aof-credential-service-decoys.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Decoys sit on defender-owned surfaces only, allowlisted
  clients are never deceived, and deception stays off until a signed policy raises the mode.
- **Poison, not venom.** Nothing here acts against the caller's host. The source material also
  describes archive bombs, memory bombs, hooks that run on the caller's machine and a shell inside
  the attacker's container. Those are excluded, even when a vendor calls them safe.
- **Stateful lures only.** A lure matches what the agent is looking for and agrees with itself on re-check.
- **No real values.** Names and addresses here are placeholders. ASCII only.

## Edge cases

- **Real value in decoy data.** Eye Security planted cloud keys that really worked. ANTEX must not: a token is inert outside the shadow, or it is a canary in an empty, isolated account that the owner controls.
- **Legitimate triggers.** Secret scanners, backup jobs and your own ARTREKHA run will read decoy files. Reading is not use. Allowlist scanners, and give the red team's contact the decoy list.
- **Model declaration as a tell.** The ARTEX-ymh fork has rules against decoys that ask for its model or keys. The ANTEX setup wizard sets `require_model_declaration: true` on MCP. Set it to false for this pack and compare.
- **Open relay.** C3, C8 and C9 must have no outbound route. A decoy that forwards mail, prompts or connections harms third parties.
- **Cost inversion.** C3 must never call a model: attackers run liveness prompts at volume.
- **Consent and privacy.** Decoys record what callers type, which can include real stolen credentials. Keep the existing sealed-secret handling and a retention limit.
- **The way in stays open.** Decoys buy time and do not close the hole. Tracebit's agents still reached an objective in 11 of 59 runs.

## Extending or promoting

Copy both files to `antex/docs/tradecraft/`, merge any policy fragment through the normal draft and signature,
and run in `observe` mode first. Promote only after the benign corpus shows no legitimate client raised.
