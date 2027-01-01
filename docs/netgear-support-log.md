# Netgear support log: what the official pages said, and when

A dated record of what Netgear publishes for this mesh, so it can be looked up without fetching it again and so changes are easy to spot. It paraphrases the sources; open the links for the full text.

**Applies to:** MR70 router, MS70 satellite, MK73S kit (1 × MR70 + 2 × MS70).

**How to use it**
- Check the "Read" date first. If it's old, re-read the page before relying on it, above all for firmware versions.
- Netgear's product pages (`netgear.com/support/product/…`) come back **empty to automated fetches**. Open them in a real browser.
- After each check, add a row to the [check history](#check-history), even if nothing changed, and update the sections below if something did.
- **How read:** *direct* = the page itself was read; *partial* = long page, part of it seen only through an automated summary; *mirror* = third-party copy of a Netgear manual.

## Current status (2027-01-01)

| Device | Latest on Netgear's site | Installed on our units | Update available? |
|---|---|---|---|
| MR70 (router) | 1.0.5.50 | Router: 1.0.5.50 | No |
| MS70 (satellite) | 1.0.5.50 | Satellite-1: 1.0.5.50 | No |
| | | Satellite-2: 1.0.5.50 | No |

The installed versions come from each unit's own `currentsetting.htm` ([playbook](troubleshooting-playbook.md), Step 0). The router's own update check also reported no new firmware for the router and Satellite-1.

## Firmware

| Version | Devices | Released | Published notes | Source | Read (UTC) | How read |
|---|---|---|---|---|---|---|
| 1.0.5.50_2.0.70 | MR70, MS70 | 2026-09-29 | Security fixes only, no CVEs listed. Nothing about mesh stability, roaming or disconnects | [KB 000070939](https://kb.netgear.com/000070939/MR70-MS70-Firmware-Version-1-0-5-50-2-0-70) | 2027-01-01 16:50 | direct |

- **Update order:** satellites first, then the router, through the router's ADVANCED → Administration → Router Update → Manual Update (same KB page).
- **Downloads:** [MR70 zip](https://www.downloads.netgear.com/files/GDC/MK73S/MR70-V1.0.5.50_2.0.70.zip) (65.5 MB) and [MS70 zip](https://www.downloads.netgear.com/files/GDC/MK73S/MS70-V1.0.5.50_2.0.70.zip) (49.1 MB). `tools/fetch-and-extract.sh` downloads and verifies them.

## Security advisories and support status

| Advisory | MR70 | MS70 | Affects 1.0.5.50? | Page last updated | Read (UTC) | How read |
|---|---|---|---|---|---|---|
| [June 2026](https://kb.netgear.com/000070811/June-2026-NETGEAR-Security-Advisory) | Fixed in 1.0.3.28 or 1.0.4.48, depending on the CVE | Same | No, fixed earlier | 2026-11-04 (from summary) | 2027-01-01 16:50 | partial |
| [July 2026](https://kb.netgear.com/000070859/July-2026-NETGEAR-Security-Advisory) | CVE-2026-62657, fixed in 1.0.4.48 | Same | No, fixed earlier | 2026-12-18 | 2027-01-01 16:50 | direct |
| [August 2026](https://kb.netgear.com/000070887/August-2026-NETGEAR-Security-Advisory) | CVE-2026-11739, fixed in 1.0.4.48; **marked EoS** | Fixed in 1.0.4.48; not marked EoS | No, fixed earlier | 2026-08-18 (from summary) | 2027-01-01 16:50 | partial |
| [October 2026](https://kb.netgear.com/000070958/October-2026-NETGEAR-Security-Advisory) | Not listed | Not listed | Not listed | 2026-11-24 | 2027-01-01 16:50 | direct |
| [November 2026](https://kb.netgear.com/000070971/November-2026-NETGEAR-Security-Advisory) | Not listed | Not listed | Not listed | 2026-12-01 | 2027-01-01 16:50 | direct |

- **End of support (EoS):** the August advisory says of models it marks EoS that "no security updates are planned". Firmware 1.0.5.50 came out after that advisory, and Netgear doesn't explain how the two fit together. Don't count on further MR70 updates.
- No September or December 2026 advisory was found. That doesn't prove there isn't one.

## Manual: Sync, LEDs and Reset

Neither manual ties these instructions to a firmware version. The MK62 manual covers the **sister models MR60/MS60**. Netgear's MR70 and MK73 manual PDFs refused automated downloads (HTTP 403), so confirm anything critical in the MR70 manual linked from the product page.

| Source | Covers | Read (UTC) | How read |
|---|---|---|---|
| [MK62 user manual](https://www.downloads.netgear.com/files/GDC/MK62/MK62_UM_EN.pdf), 202-12018-07, May 2022 | MR60, MS60 | 2027-01-01 16:48 | direct |
| MR70 user manual, pages [14](https://www.manualslib.com/manual/2616421/Netgear-Mr70.html?page=14) and [112](https://www.manualslib.com/manual/2616421/Netgear-Mr70.html?page=112) | MR70, MS70 | 2027-01-01 16:50 | mirror |

**Sync** (MK62 manual; search excerpts of the MS70 manual describe the same steps)
1. Put the satellite in the same room as the router and power it on.
2. Press **Sync** on the router, then **Sync** on the satellite within two minutes.
3. The satellite blinks white, then turns blue (synced) or amber (failed). If it's amber, repeat step 2, then try closer to the router.

The manual only says "press". Firmware 1.0.5.50 tells SHORT and LONG presses apart (`wps_pbcd` strings, both models); what LONG does hasn't been investigated, so use a short press.

**LEDs** (MK62 manual)

| LED | Router | Satellite |
|---|---|---|
| Pulsing white | Booting, syncing or resetting | Booting, syncing or resetting |
| Solid blue | Online, working normally | Synced, working normally |
| Solid amber | Can't connect to the internet | Failed to sync with the router |
| Pulsing amber | Firmware corrupted | Not listed |
| Pulsing red | Not listed | Firmware corrupted |

**Reset erases all settings** (both manuals): holding the recessed button for at least five seconds restores factory defaults, and the restart takes about two minutes. It isn't part of syncing.

## Check history

| Read (UTC) | Page | Device | Latest version shown | Installed then | Change since last check |
|---|---|---|---|---|---|
| 2027-01-01 16:50 | [MK73S product page](https://www.netgear.com/support/product/mk73s) (browser) | MR70 and MS70 | 1.0.5.50, marked "Latest" | See current status | First entry |
| 2027-01-01 16:50 | [MR70 product page](https://www.netgear.com/support/product/mr70) (browser) | MR70 | 1.0.5.50, marked "Latest" | Router: 1.0.5.50 | First entry |
| 2027-01-01 16:50 | [MS70 product page](https://www.netgear.com/support/product/ms70) (browser) | MS70 | 1.0.5.50, marked "Latest" | Satellite-1 and Satellite-2: 1.0.5.50 | First entry |
