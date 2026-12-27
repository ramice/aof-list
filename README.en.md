<p align="center"><img src="assets/banner-en.svg" alt="AOF lista: exposed offensive AI tools" width="100%"></p>

<p align="center"><a href="README.md">Bosanski</a> | <b>English</b></p>

<p align="center">Valid until <b>10 January 2027</b> &nbsp;|&nbsp; <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/eramic">LinkedIn</a></p>

A free IP list for people who defend a network and have no paid threat intelligence feed. Most entries are servers with an exposed AI tool for automated penetration testing, such as ARTEX, CyberStrikeAI, PentAGI or Cairn. A smaller part are addresses that the FBI or Wiz linked to real attacks.

> [!NOTE]
> This is my personal project. I run it in my own name and it does not represent the views of my employer, clients or any organization. Contact: [LinkedIn](https://www.linkedin.com/in/eramic)

> [!WARNING]
> An address on this list is not proof of an attack. Authorized testers, researchers and students use these tools too. Start with logging only, and block later.

## Quick start

1. Check that the list does not contain your own addresses or those of your partners, the services you use or your pentesters.
2. Load [`lista/aof-lista.txt`](lista/aof-lista.txt) into your firewall and only log matches for a few days.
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
| [`lista/aof-lista.txt`](lista/aof-lista.txt) | 10,957 addresses, one per line, for firewalls |
| [`lista/aof-lista.csv`](lista/aof-lista.csv) | the same addresses with source and date, plus 1,274 less reliable ones marked `provjeri` |
| [`lista/opsezi-provjeriti.txt`](lista/opsezi-provjeriti.txt) | 25 whole /24 ranges, kept apart because they can include unrelated servers |

The CSV is in Bosnian: `izvori` = sources, `vidjena_u_napadu` = seen in an attack (`da` = yes, `nepoznato` = unknown), `zadnji_podatak` = date of the latest data, `preporuka` = recommendation (`blokiraj` = block, `provjeri` = check first), `vlastita pretraga` = my own search.

## Sources

The data was collected using public sources. I merged, filtered and shortened it.

| Source | Addresses | Data as of | License |
|---|---:|---|---|
| [offensive.agency](https://www.offensive.agency), data by ONYPHE, via a [daily mirror](https://github.com/jonathanhsong/AOF_IOCs) | 5,946 | 26 Dec 2026 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Defensive Networks ARTEX IOC Feed](https://github.com/Defensive-Networks/ARTEX_IOC_FEED) | 3,915 | 22 Dec 2026 | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| My own search of public sources | 3,822 | 27 Dec 2026 | |
| [FBI IC3, PSA](https://www.ic3.gov/PSA/2026/PSA261205) | 102 | 5 Dec 2026 | not stated |

2,568 addresses appear in more than one source, so the sum is higher than the total. For 161 addresses there is public information that they were seen in an attack, according to the FBI or [Wiz Research](https://github.com/wiz-sec-public/wiz-research-iocs). The sources have not approved or endorsed this list.

**Left out:** addresses tagged as honeypots, CDN and shared addresses that were recognized, victim servers, and addresses that need a manual check, such as educational and government institutions.

## Limitations

- I did not scan the internet, open or log in to any panel, or check individual addresses.
- The list goes stale quickly. Providers reassign addresses, so a block can hit someone who has nothing to do with these tools.
- The FBI asks that its addresses be vetted before blocking. offensive.agency describes its data as a lead to check, not as sufficient grounds for a block.
- There are false positives, and the list is incomplete. Renamed versions and panels that are not exposed to the internet are not covered.
- The list does not replace patching, multi-factor authentication, backups or network monitoring.
- Use it at your own risk. I provide it without any warranty and I am not liable for damage or downtime caused by its use.
- Do not use it for scanning, accessing other people's systems or attacks. Unauthorized access is a crime in most countries.

## License

Because of the Defensive Networks license, the whole list is under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it with attribution, but not commercially. Defensive Networks separately allows companies to use its data to protect their own network. Selling the list or including it in paid products is not allowed.

## Address removal and contact

If your address is on the list, message me on [LinkedIn](https://www.linkedin.com/in/eramic). Include the address and the date of the list. You do not have to explain why the tool was exposed. Only the original authors can remove it from their own lists.
