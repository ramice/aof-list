<p align="center"><img src="assets/banner-en.svg" alt="New Year AIpocalypse AOF List" width="100%"></p>

# New Year AIpocalypse AOF List

**IP list and Survival Guide for defending your network**

<p align="center"><a href="README.md">Bosanski</a> | <b>English</b></p>

<h3 align="center"><a href="GUIDE.en.md">Open the Survival Guide</a> &nbsp;|&nbsp; <a href="lista/aof-lista.txt">Open the AOF list</a></h3>

<p align="center">List valid until <b>11 January 2027</b> &nbsp;|&nbsp; <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/eramic">LinkedIn</a></p>

Two things for people who defend a network and have no paid threat intelligence feed:

- **[AOF list](lista/aof-lista.txt):** 18,560 IP addresses linked to offensive AI tools, from several sources, in one file for your firewall. Free and with no registration.
- **[Survival Guide](GUIDE.en.md), a cyber guide:** what to do today, this week and in January, based on recommendations from the FBI, CERT-EU, Microsoft, Google and others, each with a link to its source. It also has an [overview of attacks by continent and the top 10 countries](GUIDE.en.md#overview-by-continent-and-country), and [my view of AI safety and strategy for 2027](GUIDE.en.md#whats-next-my-view-of-2027).

With the list you can:

- check old logs and see whether any of these addresses have already visited you
- get a warning when a computer on your network connects to one of them
- block them at the firewall before they reach your servers

[How to load it on Palo Alto, FortiGate, pfSense, OPNsense, Linux and in a SIEM](GUIDE.en.md#the-aof-list-where-it-all-started). The list does not replace patches, MFA and closed admin panels, so also see [what to do today](GUIDE.en.md#today).

## About the list

Most entries are servers with an exposed AI tool for automated penetration testing, such as ARTEX, CyberStrikeAI, PentAGI or Cairn. A smaller part are addresses that published reports, for example from the FBI and Wiz, link to real attacks.

**Refreshed on 1 January 2027:** 1,489 addresses added and 824 removed since the version of 31 December 2026. [Change history](IZMJENE.md#change-history)

> [!NOTE]
> This is my personal project. I run it in my own name and it does not represent the views of my employer, clients or any organization. Contact: [LinkedIn](https://www.linkedin.com/in/eramic)

> [!WARNING]
> An address on this list is not proof of an attack. Authorized testers, researchers and students use these tools too. If there is no sign of an attack, start with logging only, and block later. If you suspect an attack is under way, I recommend blocking the whole list right away, following [scenario 2](GUIDE.en.md#scenario-2-you-suspect-you-are-under-attack).

## Quick start with the list

1. Check that the list does not contain your own addresses or those of your partners, the services you use or your pentesters.
2. Load [`lista/aof-lista-cista.txt`](lista/aof-lista-cista.txt) into your firewall and only log matches for a few days.
3. Then block in both directions and keep logging on. If a computer on your network tries to reach a listed address, investigate it.
4. Remove the rules when the list expires, or load a newer one.

Most firewalls can load the list as an external address source (for example an External Dynamic List on Palo Alto, or a URL Table alias on pfSense and OPNsense). On Linux, logging only, for IPv4:

```bash
ipset create aof hash:ip -exist
grep -vE '^#|:' lista/aof-lista.txt | sed 's/^/add aof /' | ipset restore -exist
iptables -I INPUT  -m set --match-set aof src -j LOG --log-prefix "AOF-in "
iptables -I OUTPUT -m set --match-set aof dst -j LOG --log-prefix "AOF-out "
```

## Files

| File | Contents |
|---|---|
| [`GUIDE.en.md`](GUIDE.en.md) | the guide with recommendations and sources, [Bosnian version](VODIC.md) |
| [`lista/aof-lista.txt`](lista/aof-lista.txt) | 18,560 addresses, one per line, with the date, expiry and sources at the top |
| [`lista/aof-lista-cista.txt`](lista/aof-lista-cista.txt) | the same addresses without lines marked `#`, for automatic download to a firewall |
| [`lista/aof-lista.csv`](lista/aof-lista.csv) | the same addresses with a date, most of them also with a source, plus 6,285 less reliable ones marked `provjeri` |
| [`lista/opsezi-provjeriti.txt`](lista/opsezi-provjeriti.txt) | 26 whole /24 ranges, kept apart because they can include unrelated servers |
| [`IZMJENE.md`](IZMJENE.md) | change history of the list and guide |
| [`licence/`](licence) | MIT licenses of the sources |

The CSV is in Bosnian: `izvori` = sources, `vidjena_u_napadu` = seen in an attack (`da` = yes, `nepoznato` = unknown), `zadnji_podatak` = date of the latest data, `preporuka` = recommendation (`blokiraj` = block, `provjeri` = check first), `vlastita pretraga` = my own search, `vlastita zapazanja` = my own observations.

## Sources of the list

Sources of the recommendations are listed [in the guide](GUIDE.en.md#sources).

Most of the data comes from public sources. I merged, filtered and shortened it. Unconfirmed data, for example from C2IntelFeeds, goes into the block list only when at least one more source has the same address. The rest of those addresses are in the CSV, marked `provjeri`.

| Source | Addresses | Data as of | License |
|---|---:|---|---|
| [offensive.agency](https://www.offensive.agency), data by ONYPHE, via a [daily mirror](https://github.com/jonathanhsong/AOF_IOCs) | 6,193 | 31 Dec 2026 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Defensive Networks ARTEX IOC Feed](https://github.com/Defensive-Networks/ARTEX_IOC_FEED) | 1,583 | 22 Dec 2026 | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| [Cipher Cortex, artex-iocs](https://github.com/CipherCortex/artex-iocs) | 967 | 31 Dec 2026 | [MIT](licence/CipherCortex-MIT.txt) |
| [ThreatDefence, agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections) | 219 | 31 Dec 2026 | [MIT](licence/ThreatDefence-MIT.txt) |
| My own search of public sources | 3,424 | 27 Dec 2026 | |
| My own observations, link to AOF tools not confirmed for 30 of the 31 addresses | 31 | 31 Dec 2026 | |
| [ThreatBook, ARTEX feed](https://threatbook.io/hubfs/Feeds/ARTEX.txt) | 3,391 | 1 Jan 2027 | not stated |
| [C2IntelFeeds](https://github.com/drb-ra/C2IntelFeeds) | 5,725 | 1 Jan 2027 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
| [Offensive AI Intelligence](https://github.com/fareedfauzi/offensive-ai-intel) | 8,707 | 31 Dec 2026 | [MIT](licence/OffensiveAIIntelligence-MIT.txt) |
| [artex-threat-intel](https://github.com/dale-sapalonah/artex-threat-intel) | 112 | 29 Dec 2026 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Secure Data Solutions, artex-hunting-pack](https://github.com/SecureDataSolutions/artex-hunting-pack) | 71 | 30 Dec 2026 | [MIT](licence/SecureDataSolutions-MIT.txt) |
| [stopartex.com](https://stopartex.com/iocs) | 6,518 | 1 Jan 2027 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [ARTEX Intel](https://artexintel.com/iocs) | 37 | 31 Dec 2026 | not stated |
| [VulnCheck](https://www.vulncheck.com/blog/hunting-for-artex) | 21 | 16 Dec 2026 | not stated |
| [CSIRT Italia, public MISP feed](https://www.csirt.gov.it/feed-misp/) | 1,544 | 1 Jan 2027 | TLP:CLEAR |
| [ThreatFox, abuse.ch](https://threatfox.abuse.ch), via [ioc.waqasobeidy.com](https://ioc.waqasobeidy.com) | 4,152 | 1 Jan 2027 | [abuse.ch terms](https://threatfox.abuse.ch/faq/) |
| [FBI IC3, PSA](https://www.ic3.gov/PSA/2026/PSA261205) | 102 | 5 Dec 2026 | not stated |

The table shows the main sources, so the sum does not match the total. For 502 addresses there is public information that they were seen in an attack, according to published reports, for example from the FBI and [Wiz Research](https://github.com/wiz-sec-public/wiz-research-iocs). The sources have not approved or endorsed this list.

**Left out:** addresses tagged as honeypots, CDN and shared addresses that were recognized, victim servers, and addresses that need a manual check, such as educational and government institutions.

## Limitations

- I did not scan the internet, open or log in to any panel, or check individual addresses.
- The list goes stale quickly. Providers reassign addresses, so a block can hit someone who has nothing to do with these tools.
- The FBI asks that its addresses be vetted before blocking. offensive.agency describes its data as a lead to check, not as sufficient grounds for a block.
- The list also has some Tor exit addresses and probably addresses of ordinary customer connections. Several people share or inherit them, so blocking can also affect someone with no link to the attacks.
- There are false positives, and the list is incomplete. Renamed versions and panels that are not exposed to the internet are not covered.
- The list does not replace patching, multi-factor authentication, backups or network monitoring.
- Use it at your own risk. I provide it without any warranty and, to the extent permitted by law, I am not liable for damage or downtime caused by its use.
- An address on the list is not an accusation against its owner, provider or user.
- Do not use it for scanning, accessing other people's systems or attacks. Unauthorized access is a crime in most countries.

Other notes, including personal data and trademarks, are [in the guide](GUIDE.en.md#legal-notes-and-limitations).

## License

Because of the Defensive Networks license, the whole list is under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it with attribution, but not commercially. Defensive Networks separately allows companies to use its data to protect their own network. Selling the list or including it in paid products is not allowed.

## Address removal and contact

If your address is on the list, message me on [LinkedIn](https://www.linkedin.com/in/eramic). Include the address and the date of the list. You do not have to explain why the tool was exposed. Only the original authors can remove it from their own lists.
