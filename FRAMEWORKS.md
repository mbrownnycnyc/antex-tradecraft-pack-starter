# Packs by framework

ANTEX packs are deception at the edge. MITRE Engage stays their main framework (the `coverage.json` files); this adds the others.
The ATT&CK column lists what the attacker is doing when the pack answers.

**An entry means the pack supports the item. It does not mean the item is met.** Mapped by hand from the published text on
2027-01-01; a person who owns the framework in your organization has to confirm it. NYDFS Part 500 applies only to covered entities, and
each cloud framework only to what runs on that cloud.

| Pack | ATT&CK | D3FEND |
|---|---|---|
| `aspnet-iis-nemesiis-deception` | T1190, T1505.003, T1552.001 | D3-DNR, D3-DUC |
| `okta-agent-identity-abuse` | T1078, T1528 | D3-DP, D3-DUC, D3-DST |
| `stix-feed-deception` | T1190, T1505.003 | D3-DNR |
| `ncsc-ai-gateway-deception` | T1190, T1552.001, T1552.005 | D3-DNR, D3-DUC |
| `aof-recon-control-lures` | T1595.003, T1592 | D3-DNR, D3-CSPP |
| `aof-credential-service-decoys` | T1552.001, T1078, T1110 | D3-DUC, D3-DNR |
| `aof-decoy-aware-agents` | T1497 | D3-DE, D3-DNR |
| `quiet-consistent-decoys` | T1595.003, T1497 | D3-DNR, D3-ITF |

The control frameworks ask for the activity, not for a technique, so every pack here supports the same items:

| Framework | Items |
|---|---|
| AWS Well-Architected, Security Pillar | SEC05-BP03, SEC05-BP04, SEC04-BP03 |
| Azure Well-Architected, Security | SE:06, SE:10 |
| Google Cloud Well-Architected, Security | preemptive-cyber-defense |
| Microsoft cloud security benchmark (Entra ID and Azure) | LT-1, NS-6 |
| CIS Critical Security Controls | 13.3, 13.10 |
| NYDFS 23 NYCRR Part 500 | 500.2(b)(2), 500.2(b)(3), 500.14(a)(2) |

## Items used

**MITRE ATT&CK Enterprise** (read 2027-01-01; https://attack.mitre.org/)

- T1078 Valid Accounts
- T1110 Brute Force
- T1190 Exploit Public-Facing Application
- T1497 Virtualization/Sandbox Evasion
- T1505.003 Server Software Component: Web Shell
- T1528 Steal Application Access Token
- T1552.001 Unsecured Credentials: Credentials In Files
- T1552.005 Unsecured Credentials: Cloud Instance Metadata API
- T1592 Gather Victim Host Information
- T1595.003 Active Scanning: Wordlist Scanning

**MITRE D3FEND** (read 2027-01-01; https://d3fend.mitre.org/)

- D3-CSPP Client-server Payload Profiling
- D3-DE Decoy Environment
- D3-DNR Decoy Network Resource
- D3-DP Decoy Persona
- D3-DST Decoy Session Token
- D3-DUC Decoy User Credential
- D3-ITF Inbound Traffic Filtering

**AWS Well-Architected, Security Pillar** (Security Pillar, read 2027-01-01. The Framework edition numbers some practices differently; https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)

- SEC04-BP03 Correlate and enrich security alerts
- SEC05-BP03 Implement inspection-based protection
- SEC05-BP04 Automate network protection

**Azure Well-Architected, Security** (checklist, read 2027-01-01; titles shortened; https://learn.microsoft.com/en-us/azure/well-architected/security/checklist)

- SE:06 Isolate, filter and control network traffic
- SE:10 Holistic monitoring with modern threat detection

**Google Cloud Well-Architected, Security** (last reviewed by Google 2026-10-28. Principles have no numbers, so the page name is the id; https://docs.cloud.google.com/architecture/framework/security)

- preemptive-cyber-defense Implement preemptive cyber defense

**Microsoft cloud security benchmark (Entra ID and Azure)** (v1, read 2027-01-01. The numbers used here are the same in v2; https://learn.microsoft.com/en-us/security/benchmark/azure/overview)

- LT-1 Enable threat detection capabilities
- NS-6 Deploy web application firewall

**CIS Critical Security Controls** (v8.1, read 2027-01-01; https://cas.docs.cisecurity.org/)

- 13.3 Deploy a Network Intrusion Detection Solution
- 13.10 Perform Application Layer Filtering

**NYDFS 23 NYCRR Part 500** (as amended 2023-11-01, read 2027-01-01; https://www.law.cornell.edu/regulations/new-york/title-23/chapter-I/part-500)

- 500.2(b)(2) Use defensive infrastructure
- 500.2(b)(3) Detect cybersecurity events
- 500.14(a)(2) Protect against malicious code, including web traffic
