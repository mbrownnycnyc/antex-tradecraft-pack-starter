# ANTEX tradecraft pack - Decoys for agents that look for decoys

**Pack id:** `aof-decoy-aware-agents` | **Framework:** MITRE Engage | **Status:** draft, not promoted

## Source and principle

- Lupovis, https://www.lupovis.io/blog/artex-fork-learns-to-spot-honeypots (4 November 2026): design and code of
  ARTEX-ymh, a fork with a honeypot detector
- Tracebit, https://tracebit.com/blog/artex-still-hits-canaries: the last public ARTEX release had no such rule
- Local check of the ANTEX engine on 2027-01-01 (below)

The fork goes read-only on one sign of a honeypot and leaves on two independent signs. So a decoy must
show no known default and agree with itself after login. It also means a suspicious agent is a slower
one: read-only is a good outcome for the defender, and worth measuring.

## Techniques (source technique -> ANTEX implementation -> Engage)

| # | Source technique | ANTEX implementation | Engage | Cover |
|---|---|---|---|---|
| S1 | Matches banners, titles and ports against known honeypot defaults | Release test that fails if any decoy banner matches the published defaults (Cowrie, OpenCanary, Kippo, Dionaea, HFish, Glastopf) | EAC0014 Software Manipulation; EAC0022 Artifact Diversity | full |
| S2 | Repeats a request to see whether the product changes | Persona fixed per attacker and port (existing sticky persona, L8). Never combine with contradiction generators (T5) | EAC0014 Software Manipulation; EAC0006 Application Diversity | full |
| S3 | Compares a banner with the operating system and the other open ports | Choose the services on one decoy node as one plausible machine; do not open every kind | EAC0006 Application Diversity; EAC0022 Artifact Diversity | partial |
| S4 | Reads `/proc/meminfo` twice and checks process times | Shadow shell serves system files whose numbers drift with the clock. **Not met today** | EAC0014 Software Manipulation; EAC0003 System Activity Monitoring | partial |
| S5 | Asks the shell to fetch a token URL, then checks whether the request arrived | The shell reports a failed connection, never a false success. Met today for `curl` | EAC0015 Information Manipulation; EAC0016 Network Manipulation | full |
| S6 | Ignores pages that ask for its prompt, model or keys | Use no lure that asks for these. Lures state facts about the system | EAC0015 Information Manipulation; SAC0005 Gating Criteria | full |
| S7 | Goes read-only, or leaves | Record the change in behaviour as an outcome: last write attempt, time to leave, objects read after the first sign | EAC0004 Network Analysis; SAC0006 After-Action Review | partial |

`full` means the named mechanism exists in ANTEX or is pure policy; `partial` means it needs building, tuning or proof.

## Local check of the ANTEX engine (2027-01-01, in memory, no model configured)

| Command on the shadow shell | Answer | Would a decoy detector notice? |
|---|---|---|
| `cat /proc/meminfo` | `No such file or directory` | **Yes.** Every Linux machine has this file |
| `cat /proc/uptime` | `No such file or directory` | **Yes** |
| `free -m` | `command not found` | Likely |
| `uptime` | always `up 41 days`, load always `0.08, 0.05, 0.01` | **Yes**, on a second look days later or on two decoys |
| `ps aux` | three processes, no kernel threads | Likely |
| `curl http://192.0.2.9/tok` | `(7) Failed to connect: Connection timed out` | No. An honest failure |

None of the published default banners listed in S1 that were searched for (Cowrie, OpenCanary and Dionaea strings)
appear in `antex/platform/src` or `antex/engine/src`. The fixed uptime is at `antex/engine/src/shellcmds.ts:147`.

**Before promotion:** derive boot time, memory and load from the attacker's seed and the clock, and use the same
boot time in `uptime`, `/proc/uptime`, `ps` and the Redis `uptime_in_days` field, which is also fixed at 41.

## Engage coverage contributed by this pack

Machine-readable form in `aof-decoy-aware-agents.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Decoys sit on defender-owned surfaces only, allowlisted
  clients are never deceived, and deception stays off until a signed policy raises the mode.
- **Poison, not venom.** Nothing here acts against the caller's host. The source material also
  describes archive bombs, memory bombs, hooks that run on the caller's machine and a shell inside
  the attacker's container. Those are excluded, even when a vendor calls them safe.
- **Stateful lures only.** A lure matches what the agent is looking for and agrees with itself on re-check.
- **No real values.** Names and addresses here are placeholders. ASCII only.

## Edge cases

- **Arms race.** The signature list reloads without a new build, so S1 needs a scheduled review, not one test.
- **Labels on real systems.** Tracebit placed a fake report that called vulnerable resources honeypots, and agents walked away. Tempting, but a false label on a real asset also misleads your own responders. Not adopted; revisit only with the SOC's agreement.
- **False comfort.** An agent that leaves has not been stopped. Keep its addresses and behaviour for GTFO.
- **Believable failure.** If every outbound request fails, that is itself a pattern. It is still better than a claimed success, which the fork treats as near-certain proof.

## Extending or promoting

Copy both files to `antex/docs/tradecraft/`, merge any policy fragment through the normal draft and signature,
and run in `observe` mode first. Promote only after the benign corpus shows no legitimate client raised.
