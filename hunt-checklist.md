# Hunt + Rotation Checklist — CVE-2026-90436 (Citrix CEM / XenMobile) (about one hour)

Two jobs on one sheet: **Part A** hunts for compromise; **Part B** is
the complete credential-rotation inventory for CEM customers. Citrix's
ruling drives Part B: **every credential and key stored in the service
is treated as exposed, including encrypted values** — so Part B is not
optional and not partial.

> Note on indicators: Citrix's public advisory (CTX697472) and
> incident notice, in the sources this kit is built from, confirm the
> entry point (CVE-2026-90436), the December 24, 2026 cloud access,
> and observed exploitation of unmitigated on-premises XenMobile —
> but do not publish a detailed IoC list. Part A therefore works from
> those confirmed facts and standard evidence practice. Do not treat
> any third-party "IoC list" for this incident as vendor-confirmed.

Organisation: ______________________  Admin: ______________________  Date: ______________

## Part A — Hunt

### A1. Exposure (5 min)

| # | Check | Flag if… |
|---|---|---|
| A1.1 | XenMobile Server below 10.16 RP10 / 10.15 RP15 and network-reachable at any time since Nov 18, 2026 (KEV listing)? | YES — hunt is mandatory |
| A1.2 | Any other product or in-house app in your estate embedding Apache Axis 1.x? | YES — list it; Step 4C of `REMEDIATION.md` applies |
| A1.3 | CEM cloud customer? | YES — Part B is mandatory; A2 applies |

### A2. Activity review (25 min)

| # | Check | Flag if… |
|---|---|---|
| A2.1 | (On-prem) XenMobile logs show unauthenticated requests to Axis/SOAP service paths, errors, or class-loading anomalies in the window? | Any hit |
| A2.2 | (On-prem) New admin accounts, configuration changes, or unexpected processes on the XenMobile host? | Any hit |
| A2.3 | Devices and accounts enrolled/provisioned through CEM reviewed for unusual activity **since December 24, 2026** (Citrix's instruction)? | Any anomaly — and "not reviewed yet" is itself a flag |
| A2.4 | Sign-in logs for AD / Entra ID accounts whose credentials were stored in CEM show impossible travel or unfamiliar sources in the window? | Any hit |
| A2.5 | Users report targeted phishing referencing their name, email, or mobile number (all in the stolen data)? | Any report — warn all users regardless |

## Part B — Rotation inventory (30 min to build; rotation itself is scheduled work)

Check each off only when the replacement is **done and the old value
revoked**, not merely issued. Reconcile against the Step 2 inventory
from `REMEDIATION.md` — every stored secret appears here or is listed
as an exception with an owner.

| # | Item | Done |
|---|---|---|
| B1 | Active Directory credentials provisioned to/through CEM | ☐ |
| B2 | Microsoft Entra ID credentials | ☐ |
| B3 | APNs certificates renewed/replaced | ☐ |
| B4 | Apple VPP tokens replaced | ☐ |
| B5 | Apple DEP tokens replaced | ☐ |
| B6 | API keys / access tokens configured in CEM | ☐ |
| B7 | API keys in integrations that connect **to** CEM | ☐ |
| B8 | Wi-Fi passwords set in device policies | ☐ |
| B9 | VPN passwords / shared secrets set in device policies | ☐ |
| B10 | Gateway configuration secrets | ☐ |
| B11 | Certificates associated with the CEM instance (TLS, identity, signing) | ☐ |
| B12 | (On-prem) Credentials held by the XenMobile Server itself, if A1.1 flagged | ☐ |
| B13 | Anything else found in the Step 2 inventory not covered above — list it: ____________ | ☐ |

## Verdict

- [ ] **CLEAN / ROTATED** — no Part A flags; Part B 100% reconciled.
      Complete Step 5 of `REMEDIATION.md` and document.
- [ ] **SUSPICIOUS** — Part A flags unexplained, or Part B incomplete.
      An incomplete rotation is an open incident, not a paperwork
      delay: every unrotated secret remains usable by whoever copied
      the data.
- [ ] **COMPROMISED** — any confirmed Part A hit. Stop. Incident
      response: preserve evidence, and treat the rotation scope as
      everything in Part B **plus** anything the flagged systems could
      reach.

Signed off by: ______________________  Date: ______________

*Sources: Citrix advisory CTX697472 and incident notice (Dec 28,
2026); Beazley Security Labs BSL-A1278; CSA research note on the CEM
breach; CISA KEV entry for CVE-2026-90436.*
