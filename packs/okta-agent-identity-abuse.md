# ANTEX tradecraft pack - Agent identity-abuse deception

**Pack id:** `okta-agent-identity-abuse` | **Framework:** MITRE Engage | **Pattern:** scheduled (DOGESEC) | **Status:** draft

## Source and principle

Operationalized from the DOGESEC blog "Worried about ARTEX? Can you even spot a new Okta user?"
(2026-12-29, retrieved 2026-12-29). The post describes an agent-driven identity campaign - created
users, reset MFA factors, read OAuth client secrets, accessed applications with compromised
credentials - and names the **application-assignment event** as a detection gap no public rule
covers.

ANTEX makes the identity surface itself the lure. An agent probing an IdP touches users, OAuth
clients, MFA enrolment, and app assignments; each is something we can make fake on a defender-owned
shadow directory. **Poison, not venom** - ANTEX never acts on the caller; it records interaction
with decoys. Real directory users and legitimate provisioning automation are allowlisted and never
deceived.

## Techniques (agent identity abuse -> ANTEX implementation -> Engage)

| # | Attacker behaviour | ANTEX implementation (shadow IdP / edge) | Engage | Cover |
|---|---|---|---|---|
| I1 | Create IdP users (user.lifecycle.create) at volume | Honey IdP users and a decoy directory on a defender-owned shadow tenant; a honey user nothing legitimate touches | EAC0005 Lures; EAC0012 Personas | lures: full / personas: full |
| I2 | Read OAuth client secrets | Decoy OAuth client with a honey secret; any use of the honey secret is unambiguous intent | EAC0005 Lures | full |
| I3 | Reset MFA factors | An MFA-factor reset against a honey user is a high-fidelity alert; real users are never in scope | EAC0003 System Activity Monitoring | full |
| I4 | Application assignment (the detection gap) | Decoy app-assignment surface emits an explicit signal on assignment, covering the event public rules miss | EAC0001 API Monitoring; EAC0003 System Activity Monitoring | full |
| I5 | Use an app access token to reach an application | Decoy application accepts the honey token and records the access, migrating the caller to the shadow app | EAC0005 Lures; EAC0021 Attack Vector Migration | full |
| I6 | Know-thy-enemy | Honey-identity interactions feed the attacker profile and a threat model for which identities to plant | SAC0004 Cyber Threat Intelligence; SAC0009 Threat Model | full |

## Edge-case findings (stress test)

- **Honey users must not collide with real users.** Decoy identities live in a defender-owned shadow
  tenant / namespaced OU; they can never shadow or lock out a real account. Legitimate provisioning
  automation is allowlisted and sees the real directory.
- **Re-check consistency.** A honey user must look real on re-enumeration (group memberships, last
  login, profile) or a frontier agent flags it. Stateful, not a static stub.
- **The app-assignment signal is the point.** Because the source names it as uncovered, I4 emits an
  explicit, named signal so the gap is closed on the deception side.
- **No real token.** Honey OAuth secrets and app tokens are generic; a real secret is never
  committed or served.
- **Legal / consent.** The decoy identity surface is defender-owned with a warning banner; no
  soliciting or using a real attacker credential (RoE).

## Engage coverage contributed by this pack

Machine-readable form in `okta-agent-identity-abuse.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Defender-owned surfaces only; allowlisted clients never
  deceived; deception off until a signed policy raises the mode. Poison, not venom. No real values;
  ASCII only.

## Extending

Pairs with the ARTREKHA `identity-agent-noise` accountability pack (the red side of the same source).
Promote by copying this file and its `.coverage.json` into `antex/docs/tradecraft/` after review.
