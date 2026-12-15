# IPFP — Deterministic IP Infrastructure Intelligence

[![Website](https://img.shields.io/badge/Website-ipfp.io-0f172a?style=flat-square)](https://ipfp.io)
[![Batch Audit](https://img.shields.io/badge/Batch-/24%20%26%20/48%20Audit-1d4ed8?style=flat-square)](https://ipfp.io/en/batch)
[![ASN Lookup](https://img.shields.io/badge/ASN-91%2C940%2B%20Global%20ASNs-047857?style=flat-square)](https://ipfp.io/en/asn)

**[ipfp.io](https://ipfp.io)** is an independent IP infrastructure classification and pre-purchase `/24` (IPv6 `/48`) audit platform built 100% on verifiable public Internet routing and registry evidence — **zero commercial black-box IP scoring APIs, zero opaque fraud percentages, and zero ads.**

## Why IPFP?

Traditional IP checkers assign arbitrary "risk scores" (e.g. `42% fraud`) without showing *why*. IPFP penetrates through surface BGP announcements down to RIR ownership and cross-checks multiple public data layers:

1. **BGP RIB & ASN Profiling** — Prefix origin, PeeringDB network role, and global ASN intelligence across 91,940+ ASNs.
2. **RIR Ownership Penetration (RIPE / APNIC / AFRINIC / ARIN / LACNIC)** — Distinguishes true native consumer ISPs (`L5`) and verified commercial LOA allocations (`L4`) from camouflaged third-party reseller shells (`L3Warn`) and polluted ranges (`L1`).
3. **Origin vs. Cross-Border Broadcast Detection** — Deterministic comparison of RIR registration country, ASN origin, and multi-source geolocation (`RFC 8805 Geofeed`, `MaxMind GeoLite2`, `DB-IP`, `rDNS PTR`) to surface cross-border broadcast routes (e.g. `CA → US`) and timezone conflicts.
4. **RPKI ROA & Open Blacklists** — Route origin validation (`Valid` / `Invalid` / `NotFound`) alongside open-source abuse feeds (`FireHOL`, `Spamhaus DROP`, `Tor`).

## Objective 6-Tier Infrastructure Scale

| Grade | Classification | Meaning |
| :--- | :--- | :--- |
| **L5** | Native Residential | Direct consumer ISP allocation aligned with RIR ownership |
| **L4** | Verified Commercial Residential | Validated LOA / Dual-ISP / IPXO commercial residential allocation |
| **L3** | Clean Transit / Institutional | Commercial backbone (e.g. NTT, Cogent, GTT) or enterprise/research network |
| **L3Warn** | Reseller Shell / Unverified Sub-allocation | Known camouflaged reseller shell or third-party LLC gray zone pending review |
| **L2** | Cloud / Datacenter | Public cloud CIDR or hosting / VPS provider |
| **L1** | Dirty Shell / Blacklisted / Unrouted | Hit open-source abuse lists, known polluted proxy shell, or unrouted space |

## Feedback, Misclassifications & Support

- **Report a misclassified IP / new reseller shell / API request**: open an issue in [`ipfpio/community`](https://github.com/ipfpio/community/issues)
- **Billing & direct support**: `support@ipfp.io`
- **Telegram Official Group**: https://t.me/ipfp_official
- **Telegram Bot (Instant IP Check & Support)**: https://t.me/ipfp_io_bot (@ipfp_io_bot)
- **Live platform**: [https://ipfp.io](https://ipfp.io) (available in 8 languages: EN / 中文 / 日本語 / 한국어 / ES / RU / PT / VI)

- **Chrome Web Store Extension (Zero Permissions)**: [Install on Chrome Web Store](https://chromewebstore.google.com/detail/ipfp-%E2%80%94-residential-native/leggfapolgcebfhjppdeoecclfcooeim) · Source: https://github.com/ipfpio/ipfp-browser-ext
- **Open-Source CLI Companion**: https://github.com/ipfpio/ipfp-check (zero-dependency `ipfp_check.py` & `curl https://ipfp.io`)
- **Embeddable Live ASN Badges**: [![AS7922](https://ipfp.io/badge/AS7922.svg)](https://ipfp.io/en/asn/7922)
