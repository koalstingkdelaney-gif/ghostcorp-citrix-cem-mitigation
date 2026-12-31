# GhostCorp Citrix Endpoint Management Remediation Kit — CVE-2026-90436 (Apache Axis)

A free, public remediation kit for **CVE-2026-90436** (CVSS **9.8**),
the unauthenticated remote code execution flaw in **Apache Axis 1.4**
that was used to breach the **Citrix Endpoint Management (CEM) cloud
service** — and that remains live in unpatched on-premises
**XenMobile Server** installations.

## What happened

- **November 6, 2026:** the Apache Axis project disclosed
  CVE-2026-90436 — deserialization of an inbound SOAP fault allows
  unauthenticated remote class instantiation. **Apache Axis 1.x is
  end-of-life, and Apache does not plan a fixed 1.x release. There is
  no upstream patch, and there never will be.**
- **November 18, 2026:** CISA added the CVE to the KEV catalog.
- **December 24, 2026:** an attacker exploited the flaw in one CEM
  cloud server and copied customer data from the production
  environment — service credentials, customer databases, and backup
  data.
- **December 28, 2026:** Citrix disclosed the breach, published
  advisory **CTX697472**, rebuilt the cloud service on new
  infrastructure with the vulnerable component removed, and released
  XenMobile Server updates. Citrix states it is treating **every
  credential and key stored in the service for affected customers as
  exposed — including encrypted values**.
- Citrix's bulletin confirms **exploits of CVE-2026-90436 on
  unmitigated on-premises XenMobile Server instances have been
  observed.**

Data Citrix says may be exposed for affected customers: names, email
addresses, phone numbers, device details including location history,
directory and gateway configuration data, and authentication secrets —
certificates, API keys, Active Directory and Microsoft Entra ID
credentials, and VPN and Wi-Fi passwords.

## Who must act, and how

| You are | Your job |
|---|---|
| **CEM cloud customer** | Citrix rebuilt and patched the service — you have nothing to install. **Your job is credential rotation** (Step 4B): Citrix's rotation covered only Citrix-managed secrets. Every credential, key, certificate, and token *you* configured in the service must be replaced by you, whether or not Citrix contacted you directly. |
| **Self-hosted XenMobile Server** | **Patch now** under CTX697472 (below), and hunt: Citrix confirms on-premises exploitation. |
| **Anyone running any product that embeds Apache Axis 1.x** | There is no patch coming for the component. Inventory it, remove or replace it, and restrict anything you cannot yet remove. This flaw was also chained against other vendors' products in November 2026 — Citrix is the biggest confirmed victim, not the only possible one. |

## Fixed versions (XenMobile Server, per CTX697472)

| Version | Fixed in |
|---|---|
| XenMobile Server 10.16 | **10.16 Rolling Patch 10** |
| XenMobile Server 10.15 | **10.15 Rolling Patch 15** |

## Why this kit exists

1. **For the component, there is no vendor fix.** Citrix fixed *its*
   product; Apache will never fix Axis 1.x. Every other product and
   in-house application still embedding Axis 1.x needs an
   inventory-and-removal answer, which no patch provides.
2. **The breach's real remediation is rotation, and it's the
   customer's job.** Citrix rotated the secrets it manages. The
   secrets customers configured — directory credentials, Entra ID,
   Wi-Fi/VPN passwords, APNs certificates, VPP/DEP tokens, API keys —
   stay exposed until each customer replaces them, in dependency
   order, completely. A checklist beats memory here.
3. **Patching doesn't answer "were we hit?"** for on-premises
   XenMobile — Citrix confirms exploitation of unmitigated instances,
   so the hunt matters as much as the update.

This kit orders the work: **close the exposure, preserve evidence,
hunt, patch (on-prem) / rotate (cloud), then verify.**

## Contents

- **`REMEDIATION.md`** — the full runbook with two tracks: on-premises
  XenMobile, and CEM cloud customer rotation.
- **`hunt-checklist.md`** — a standalone checklist covering the
  XenMobile hunt and the complete credential-rotation inventory.

## Scope and honesty notes

- This kit is **defensive only**. No exploit material.
- Citrix has not published detailed IoCs for the cloud incident in the
  sources this kit is built from; the hunt section therefore works
  from Citrix's confirmed facts (entry point, December 24 date,
  observed on-prem exploitation) and standard evidence practice, and
  says so where it matters.
- Sources: Citrix advisory CTX697472 and Citrix's incident notice
  (December 28, 2026, support.citrix.com); Beazley Security Labs
  advisory BSL-A1278 (December 2026); Cloud Security Alliance research
  note on the CEM breach (December 2026); CISA KEV entry for
  CVE-2026-90436 (added November 18, 2026).

Built and published by **GhostCorp** (ghostcorpnet.com) as a public
service.
