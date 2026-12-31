# Remediation Runbook — CVE-2026-90436 (Citrix Endpoint Management / XenMobile / Apache Axis)

Two tracks share Steps 1–3 and 5:

- **Track A — self-hosted XenMobile Server:** patch under CTX697472.
- **Track B — CEM cloud customer:** your remediation is credential
  rotation (Step 4B).
- **Everyone:** if any other product or in-house application embeds
  Apache Axis 1.x, Step 4C applies — there is no patch for the
  component.

---

## Step 1 — CLOSE: cut the exposure

- [ ] **XenMobile (Track A):** restrict network access to the
      XenMobile Server to the networks that genuinely need it until
      the CTX697472 update is installed. Citrix confirms exploitation
      of unmitigated instances — an unpatched, reachable XenMobile
      server is an active target.
- [ ] **Axis anywhere (Step 4C preview):** inventory every product
      and application that embeds Apache Axis 1.x (it ships silently
      inside vendor appliances and legacy Java applications). Block
      or restrict network reachability of anything you cannot remove
      immediately.
- [ ] **Cloud (Track B):** no network action is yours to take — Citrix
      rebuilt the service. Your exposure is the stolen-credential
      window; speed in Step 4B is your containment.

## Step 2 — COPY: preserve evidence BEFORE patching or rotating

- [ ] **Track A:** back up the XenMobile Server and copy off its logs
      for the full period it ran unpatched — at minimum since the
      KEV listing (November 18, 2026); Citrix reports on-premises
      exploitation, so treat the window as live.
- [ ] **Track B:** export or record the full inventory of what the
      service held for you: every credential, certificate, token, and
      key configured in CEM, and your enrolled-device list. This
      inventory *is* your rotation checklist — build it before you
      start changing secrets, and store it somewhere other than CEM.
- [ ] Record current XenMobile version / rolling patch level.

## Step 3 — HUNT: check for compromise

Work `hunt-checklist.md`. In summary:

- [ ] **Track A:** review XenMobile logs and the host for
      unauthenticated SOAP/Axis-path requests and any post-exploitation
      signs (new admin accounts, configuration changes, unexpected
      processes). Citrix has confirmed the exploitation of unmitigated
      instances but the sources for this kit do not include a
      vendor IoC list — say so in your report rather than inventing
      one.
- [ ] **Track B:** review devices and accounts enrolled or provisioned
      through CEM for **unusual activity since December 24, 2026**
      (Citrix's instruction), and watch for targeted phishing using
      the stolen names, email addresses, and mobile numbers — warn
      your users explicitly.
- [ ] **Both:** any directory or Entra ID account whose credentials
      were stored in CEM gets its sign-in logs reviewed for the
      exposure window.

**If you find signs of compromise:** preserve state and engage your
incident-response process before patching or rotating in place —
rotation order and evidence both matter to the investigation.

## Step 4A — PATCH (Track A, XenMobile on-premises)

- [ ] Install the CTX697472 update:
  - 10.16 → **10.16 Rolling Patch 10**
  - 10.15 → **10.15 Rolling Patch 15**
- [ ] Confirm the rolling patch level on the server after install.
- [ ] Treat any credential the XenMobile Server itself held as
      exposed if the server was reachable and unpatched in the
      window — rotate per Step 4B's inventory logic.

## Step 4B — ROTATE (Track B, CEM cloud customers — and Track A where flagged)

Citrix's position: **every credential and key stored in the service
is to be treated as exposed, including encrypted values.** Rotate all
of it, in dependency order — directory first, because so much else
authenticates against it:

- [ ] **Active Directory and Microsoft Entra ID credentials**
      provisioned to or through CEM.
- [ ] **Certificates**: APNs certificates; renew/replace every
      certificate associated with your CEM instance.
- [ ] **Apple tokens**: VPP and DEP tokens.
- [ ] **API keys and access tokens** configured in CEM and in
      integrations that connect to it.
- [ ] **Device-policy passwords**: Wi-Fi and VPN passwords pushed to
      devices.
- [ ] **Gateway and directory configuration secrets.**
- [ ] Work the full inventory from Step 2 — a secret you forget is a
      secret that stays stolen.

## Step 4C — REMOVE THE COMPONENT (everyone running Axis 1.x)

- [ ] Apache Axis 1.x is end-of-life; **no fixed 1.x release is
      planned**. For each product/application in your Step 1
      inventory: upgrade to a version that drops Axis 1.x, migrate
      off it, or isolate it behind strict network restrictions with a
      dated removal plan.
- [ ] Ask your vendors, in writing, whether their product embeds
      Apache Axis 1.x and what their removal timeline is. "Patched
      against CVE-2026-90436" from a vendor whose product still
      embeds Axis means they mitigated — ask how.

## Step 5 — VERIFY

- [ ] **Track A:** version/patch level confirmed on the server; hunt
      flags all explained or escalated; server-held credentials
      rotated if the exposure test was met.
- [ ] **Track B:** every line of the Step 2 inventory has a
      corresponding completed rotation — reconcile the two lists
      explicitly; a 95% rotation is a failed rotation. Device/account
      review since December 24 documented. Users warned about
      phishing using the stolen contact data.
- [ ] **Step 4C:** Axis inventory shows zero unrestricted instances;
      every remaining instance has a named owner and a removal date.
- [ ] Document: what was patched, what was rotated (by category and
      date, not by value), hunt outcome, and open items. Federal
      agencies: CVE-2026-90436 has been in KEV since November 18,
      2026 — your records should show the full timeline.

---

## Quick reference

| Item | Value |
|---|---|
| CVE | CVE-2026-90436 (CVSS 9.8) — Apache Axis 1.4 SOAP fault deserialization → unauthenticated remote class instantiation |
| Upstream fix | **None — Apache Axis 1.x is end-of-life; no fixed 1.x release planned** |
| Citrix advisory | CTX697472 (Dec 28, 2026) |
| Incident | CEM cloud production accessed and customer data copied, Dec 24, 2026; disclosed Dec 28, 2026 |
| XenMobile fixed | 10.16 Rolling Patch 10; 10.15 Rolling Patch 15 |
| Cloud status | Rebuilt by Citrix on new infrastructure; vulnerable component removed; Citrix-managed secrets rotated by Citrix |
| Customer duty | Rotate **all** customer-configured credentials/keys/certs/tokens — treated as exposed, encrypted or not |
| Exploitation | Confirmed: CEM cloud breach; exploitation of unmitigated on-prem XenMobile observed (Citrix) |
| CISA KEV | Added Nov 18, 2026 |
