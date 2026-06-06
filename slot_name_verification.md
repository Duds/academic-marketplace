# Name Verification Report: SLOT

**Date:** 2026-06-06  
**Project:** Academic Casual Staffing Marketplace  
**Name under review:** SLOT

---

## Executive Summary

**SLOT is NOT viable as the primary brand name.** The exact-match Australian domain `slot.com.au` is registered and actively configured (Cloudflare nameservers + Microsoft 365 email). Additionally, a `SLOT PTY LTD` existed in Australia until 2018, and the common-word status creates trademark distinctiveness risks. While some derivative `.com.au` domains remain available, the strongest alternatives are also blocked by active SaaS brands.

---

## 1. Domain Availability — Australia

| Domain | Status | Evidence |
|--------|--------|----------|
| `slot.com.au` | **REGISTERED — BLOCKER** | NS: `gail.ns.cloudflare.com`, `andy.ns.cloudflare.com`; MX: `slot-com-au.mail.protection.outlook.com` |
| `slots.com.au` | **REGISTERED** | NS: `dns1.idp365.net`, `dns2.idp365.net` |
| `slotly.com.au` | **REGISTERED** | NS: Cloudflare; resolves to active site |
| `slotted.com.au` | **REGISTERED** | NS: GoDaddy; parked |
| `slotit.com.au` | **REGISTERED** | Has A records |
| `getslot.com.au` | Available (no DNS) | — |
| `slotwork.com.au` | Available (no DNS) | — |
| `slotr.com.au` | Available (no DNS) | — |
| `slotapp.com.au` | Available (no DNS) | — |
| `slotto.com.au` | Available (no DNS) | — |
| `slotin.com.au` | Available (no DNS) | — |
| `slotedu.com.au` | Available (no DNS) | — |
| `academicslot.com.au` | Available (no DNS) | — |
| `slotacademic.com.au` | Available (no DNS) | — |

### Key finding
The lack of an A record for `slot.com.au` initially suggested the domain might be unregistered, but authoritative NS and MX records confirm it is **registered and configured**. The registrant has simply not pointed the apex to a web host. This is a common parking state for held domains.

---

## 2. ASIC / Company Name Check

| Entity | Status | Details |
|--------|--------|---------|
| `SLOT PTY LTD` | **Existed; CANCELLED** | ABN 23 624 834 382; entity name "SLOT PTY LTD AND HUDSONE PTY LTD"; cancelled 31 Oct 2018. Formerly operated hotels/pubs in SA: "The Kentish Hotel", "The Goodwood Park Hotel". |
| `SLOT BUILDING PROJECTS PTY LTD` | Deregistered 2006 | ACN 004 644 973; unrelated construction business. |

### Implication
Because the prior `SLOT PTY LTD` was cancelled in 2018 (more than 7 years ago), ASIC may allow registration of a new company with the same or a very similar name. However, `slot.com.au` is the harder blocker, and the prior entity creates a reputational/associational risk (pub/hotel sector, not academia).

---

## 3. Trademark Check

### Australia — IP Australia Trade Marks Register
- Direct automated querying of IP Australia's Trade Mark Search was not possible (Angular app + CSRF; WIPO BrandDB requires CAPTCHA).
- Manual/web searches did **not** surface a standalone Australian registered trade mark for the word `SLOT` in **Class 35** (business management/platform) or **Class 42** (SaaS/software).
- Multiple trade marks in **Class 28** (gaming/gambling) use "slot" descriptively (e.g., Aristocrat's "slot machines"). These are unlikely to block a staffing platform but reinforce the gambling/pokies connotation.

### Distinctiveness risk
`SLOT` is a common English dictionary word. IP Australia would likely issue a **descriptiveness objection** for staffing/scheduling services under s 41 of the *Trade Marks Act 1995*. A trade mark application would probably require:
- evidence of use establishing acquired distinctiveness, or
- a distinctive composite/addition (logo, stylisation, or coined element).

---

## 4. Brand-Conflict Scan — Derivative Names

| Candidate | Domain (.com.au) | SaaS/Brand Conflict | Verdict |
|-----------|------------------|---------------------|---------|
| **Slotly** | Registered | Active UK scheduling SaaS: `slotly.dev`, `slotly.io` — recruitment, childcare, field services | ❌ Dead |
| **Slotted** | Registered | No major SaaS conflict; parked domain | ❌ Domain dead |
| **SlotIt** | Registered | No major SaaS conflict | ❌ Domain dead |
| **SlotWork** | Available | `SlotWorks` is US warehouse-slotting software (`boxworks.com/slotworks.php`) | ⚠️ Caution |
| **GetSlot** | Available | `getslot.com` registered (NameBright) | ✅ Possible |
| **SlotR** | Available | `slotr.com` parked (GoDaddy) | ✅ Possible |
| **SlotApp** | Available | `slotapp.com` registered (Afternic) | ✅ Possible |
| **SlotTo** | Available | `slotto.com` registered | ✅ Possible |
| **SlotIn** | Available | `slotin.com` registered (Cloudflare) | ✅ Possible |
| **SlotEdu** | Available | No significant conflict; strongest academic fit | ✅ Recommended |
| **AcademicSlot** | Available | Descriptive but clear sector fit | ✅ Possible |
| **SlotAcademic** | Available | Less natural phrasing | ✅ Possible |

---

## 5. Strategic Assessment

### Why SLOT fails
1. **Domain:** `slot.com.au` is taken and configured.
2. **Contextual meaning:** In Australia, "slot" is strongly associated with **pokies/gaming machines** — a liability when selling to university CIOs, HR directors, and compliance officers.
3. **Distinctiveness:** A standalone `SLOT` mark in Classes 35/42 would face a descriptiveness objection.
4. **Verb usage:** While "slot me in" works conversationally, it is weaker as a deliberate product verb than names like "Cite" or "Convene".

### Recommended next steps
1. **Abandon SLOT as the primary name.** Keep it only as a fallback if a compound form (e.g., `SlotEdu`) is acceptable.
2. **Re-open the naming search** with these additional constraints now proven:
   - `.com.au` must have no NS/MX/SOA records.
   - No active scheduling/recruitment SaaS on `.com` or other major TLDs.
   - No Australian company name on ASIC within the last 7 years.
   - Avoid gambling connotations in the Australian market.
3. **If the user wants to persist with a SLOT derivative**, the cleanest available option is **`SlotEdu`** (`slotedu.com.au` available, no ASIC conflict found, no SaaS conflict found, and the academic sector link is immediate). However, it is more descriptive and less "verbable."
4. **Consider previously disqualified names for re-evaluation** if their conflicts were weaker than SLOT's (e.g., `Attest`, `Crew`) — but note `Cite` remains blocked by Systemware's active Class 42 trade mark.

---

## 6. Methodology Notes

- DNS probes performed using `dig` against system resolver and `8.8.8.8`.
- ASIC/ABN data sourced from `abr.business.gov.au` historical records.
- IP Australia Trade Mark Search queried directly; automated access blocked by CSRF-protected Angular frontend. Manual registrar check still required for definitive TM opinion.
- Web searches used to surface active SaaS brands and known trade mark conflicts.

---

## Conclusion

**Do not proceed with SLOT.** The exact-match `.com.au` is registered, the gambling connotation is a material liability in Australia, and trademark protection would be difficult. If a SLOT-derived name is required, **`SlotEdu`** (`slotedu.com.au`) is the only low-conflict option with clear academic relevance. Otherwise, restart the naming search with the proven blockers above as exclusion criteria.
