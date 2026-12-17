# Wix Exit Plan

## Goal
Get fully off Wix without paying the $900 Premium plan renewal.
Site content is already live on GitHub Pages — this is purely about DNS + domain registration.
**Status: core goal achieved** — Premium auto-renew is off (was actually due Aug 17, 2026, not Aug 8 as originally thought). DNS survival verified (Aug 17). Remaining work is completing the registrar transfer to Porkbun once the transfer lock lifts Oct 11, 2026.

## Key facts learned
- Domain `eranhalperingenomics.com` nameservers are currently `ns14/ns15.wixdns.net` (Wix DNS), even though the A/CNAME records in that zone already point to GitHub Pages.
- Registrar of record: Network Solutions (Wix's backend registrar partner). Registered through Wix per prior notes.
- Registry expiry: **2029-09-05** (renewed via Wix, confirmed by WHOIS 2026-10-02) — no urgency on the domain itself.
- Domain created 2017-09-05, last updated 2024-05-28 — well outside any 60-day transfer lock.
- WHOIS privacy is ON (Perfect Privacy / Domain Discreet proxy) — registrant email shown publicly is masked. Real contact email on file with Wix account needs to be confirmed as current (should be eranhalperin@gmail.com, not a stale one from 2017).
- No MX or TXT records found — no email is routed through this domain, so DNS cutover has no email-breakage risk.
- Domain status: `clientTransferProhibited` (standard lock, must be turned off in Wix before transfer).
- Current working DNS records (verified live, safe to replicate anywhere):
  - A: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - CNAME: www → eran-halperin.github.io

## Decision: why decouple + transfer in parallel (not sequential)
- Canceling Wix Premium without first moving DNS off Wix's nameservers risks taking the live site down (Wix's own cancellation warning confirms this).
- A full registrar transfer alone is too slow/risky to rely on for the Aug 8 deadline (ICANN transfer process ~5-7 days, can slip).
- Decoupling DNS is fast (hours) and fully removes the deadline risk on its own. The registrar transfer can then happen at leisure since the domain doesn't expire until Sept 2026.
- Registrar transfer target: **Porkbun** (decided 2026-10-02; account created). Considered: Namecheap, Cloudflare Registrar (at-cost, requires Cloudflare DNS), GoDaddy (reputable but pricier, upsells).

## Ordered plan
1. [x] Confirm/update domain contact email in Wix account settings — email was already correct; mailing address/phone were wrong and got corrected too
2. [x] Done 2026-12-16 — unlocked via Wix "Transfer away from Wix" (WHOIS status now `ok`)
3. [x] Done 2026-12-16 — EPP code emailed by Wix (valid 7 days); not recorded here
4. [x] N/A — no self-service nameserver control exists in Wix; fast decouple isn't possible. Relying on Premium's natural non-renewal (Aug 17) instead.
5. [x] Done 2026-08-17 — verified site still resolves after Premium plan's paid period ended
6. [x] Done 2026-07-31 — turned off Premium auto-renew (avoids the $900 charge; plan stays active until Aug 17)
7. [x] Done 2026-12-16 — transfer ordered at Porkbun ($11.81). Options: WHOIS privacy on, auto-renew on, "Move DNS to Porkbun after the transfer" (Porkbun copies records and switches nameservers when transfer completes)
8. [ ] Wait up to 5-7 days for transfer to complete (approve any Porkbun/Wix confirmation emails to speed it up)
10. [ ] After transfer: in Porkbun domain list, set nameservers to maceio/curitiba/salvador/fortaleza.ns.porkbun.com (records already pre-staged in Porkbun zone 2026-12-16 — all 5 verified). Then verify registrar = Porkbun, nameservers = Porkbun, all 4 A records + www CNAME present, site + HTTPS working
9. [x] Done — domain renewal ($93.75, 3-year cycle) went through; WHOIS shows expiry 2029-09-05, updated 2026-08-13

## Session log
- **2026-07-31**: Diagnosed Wix's $900 charge as a Premium plan renewal (not domain renewal). Confirmed via `dig`/`whois` that DNS still runs through Wix nameservers despite site being hosted on GitHub Pages. Ruled out email-breakage risk (no MX/TXT records) and 60-day transfer lock risk (last update 2024). Decided on decouple-now + transfer-in-parallel strategy. Registrar for transfer still undecided. Step 1 done: email on file was already correct (eranhalperin@gmail.com); mailing address/phone were wrong and got corrected. Editing contact info triggered a mandatory ICANN re-verification requirement — must click verify link sent to eranhalperin@gmail.com by **Aug 14, 2026** or domain gets suspended (separate from the Aug 8 Premium deadline, handle it regardless). Also saw a Wix prompt claiming "domain is set to point away from Wix" — this is expected/known (custom DNS already points to GitHub Pages) and should be ignored; do NOT click its "reconnect" flow, that would break the GitHub Pages setup. Email verification confirmed done. Tried "Transfer away from Wix" — blocked: editing contact info triggered a 60-day ICANN transfer lock, domain locked until **Sep 29, 2026**. Checked "Manage DNS records" — NS records explicitly not editable there, and no separate nameservers section exists; Wix does not allow self-service nameserver changes short of a full transfer. Fast DNS decouple is therefore not possible before Aug 8.

Asked Wix's AI support bot whether cancelling Premium deletes custom DNS records — it claimed records are preserved. Treated that claim with caution (contradicts the explicit in-product cancellation warning) and used a monitored approach instead of blind trust.

**Resolved the actual deadline correctly**: turned OFF auto-renew (not a hard cancel) on the Premium plan via Wix dashboard. Plan stays active until its current paid period ends **2026-08-17**, then won't renew — this avoids the $900 charge. Also discovered the real billing breakdown: Premium plan next payment was Aug 17 ($900, now off); Domain renewal is a **separate** charge, $93.75 for a 3-year cycle, next payment **2026-08-06**, status ACTIVE — this is NOT the $900 problem, it's a normal renewal we actually *want* to happen, since the domain needs to stay alive through the Sep 29 transfer-lock window. Leaving its auto-renew on.

Next milestones: (1) ~Aug 17 — re-check DNS to confirm A/CNAME records survived Premium ending (task 5); (2) ~Sep 29 — transfer lock lifts, retrieve EPP code and initiate transfer to new registrar (tasks 2, 3, 7); registrar choice still undecided.

Considered automating the Aug 17 / Sep 29 check-ins via scheduled cloud routines, but without GitHub App access the routine can't write results back into this file, so a future session wouldn't see the outcome automatically. Decided against it — user will set personal calendar reminders for Aug 17 and Sep 29 and start a session with Claude manually on those dates instead. Just open a session and reference this file to pick up where we left off.

- **2026-08-17**: Ran the Aug 17 check-in. `dig` confirms all 4 GitHub Pages A records (185.199.108/109/110/111.153) and the `www` CNAME (eran-halperin.github.io) still resolve correctly on eranhalperingenomics.com. Nameservers still `ns14/ns15.wixdns.net`, as expected pre-transfer. Premium plan's paid period ending caused no DNS breakage. Only remaining milestone: ~Sep 29, 2026 transfer-lock lift (tasks 2, 3, 7) — registrar choice still undecided.

- **2026-10-02**: WHOIS confirmed the Wix domain renewal went through (expiry now 2029-09-05). Chose Porkbun as the new registrar and created the account. Tried "Transfer away from Wix": Wix says the domain is locked until **Oct 11, 2026** (not Sep 29) — likely a new 60-day lock triggered by the Aug 13 renewal update. Do NOT edit domain contact/privacy settings in Wix before transferring, as that can restart the lock. Next: on/after Oct 11, unlock, get EPP code, start transfer at Porkbun, then check DNS (A records + www CNAME) and HTTPS.

- **2026-12-16**: ICANN annual WHOIS data reminder email arrived — routine, no action taken (did NOT edit contact info, to avoid restarting the 60-day lock). Started the transfer: in Wix (Domains → ⋯ → Transfer away from Wix → "I Still Want to Transfer") — WHOIS lock went from `clientTransferProhibited` to `ok` immediately; EPP code email arrived after a resend. Ignored Wix's "domain is set to point away from Wix / reconnect" banner (expected, don't click). Ordered transfer at Porkbun ($11.81, adds 1 year → expiry 2030-09-05) with WHOIS privacy + auto-renew on and "Move DNS to Porkbun after the transfer" selected (Wix won't allow nameserver changes on the way out). Wix auto-renew is disabled by the transfer, which is fine. Pre-staged DNS at Porkbun via "Look up my current DNS" — found exactly the 4 A records + www CNAME (matches live `dig`; no MX/TXT/CAA exist). Nameserver switch is NOT automatic in practice — must be done manually once the domain lands (pendingTransfer blocks it until then). Check-in planned ~2026-12-23 (or when Porkbun emails that the transfer completed). Next: switch nameservers, then verify (step 10).
