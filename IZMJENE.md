# Istorija izmjena

**Bosanski** | [English](#change-history) | [Nazad na AOF listu](README.md)

| Datum liste | Adresa | Dodano | Uklonjeno | Viđene u napadu | Za provjeru |
|---|---:|---:|---:|---:|---:|
| 1.1.2027. | 18.560 | 1.489 | 824 | 502 | 6.285 |
| 31.12.2026, treće osvježavanje | 17.895 | 269 | 70 | 499 | 6.285 |
| 31.12.2026, poslijepodne | 17.696 | 1.952 | 4 | 499 | 6.365 |
| 31.12.2026, jutro | 15.748 | 2.916 | 1.531 | 482 | 6.557 |
| 29.12.2026. | 14.363 | 5.969 | 3.051 | 444 | 1.629 |
| 28.12.2026. | 11.445 | 716 | 228 | 442 | 2.067 |
| 27.12.2026. | 10.957 | | | 161 | 1.274 |

**1.1.2027.**

- Novi izvor je ThreatFox (abuse.ch), preuzet preko javnog feeda ioc.waqasobeidy.com.
- Ostali izvori su ponovo preuzeti. Nove podatke imaju ThreatBook, stopartex.com, C2IntelFeeds, Offensive AI Intelligence i CSIRT Italia.
- Dodane su i tri adrese iz izvještaja Arctic Wolfa, SOCRadara i NorForgea.
- Uklonjene su adrese koje su stare ili više nemaju dovoljno svježih potvrda.
- Lista važi do 11.1.2027.
- Vodič ima novi [pregled po kontinentima i zemljama](VODIC.md#pregled-po-kontinentima-i-zemljama), sa savjetima za GeoIP blokadu.
- Dodan je dio [Šta dalje](VODIC.md#šta-dalje-moj-pogled-na-2027), moj pogled na sigurnost AI-a i strategija za 2027. u tri koraka, s planom za prvih 90 dana.
- U vodič su dodani vCenter, Trellix HX i HaloPSA iz CISA kataloga, CISA preporuka o AOF alatima i popisi adresa iz NemesIIS napada.

**31.12.2026, treće osvježavanje**

- Novi izvor je javni MISP feed italijanskog CSIRT-a.
- Dodano je i 30 adresa iz vlastitih zapažanja. Za njih nije potvrđena veza s AOF alatima.
- offensive.agency i C2IntelFeeds su ponovo preuzeti jer imaju novije podatke. Uklonjene su adrese koje više nemaju dovoljno svježih potvrda.
- Preporuke u vodiču i rok liste (10.1.2027) su isti.

**31.12.2026, poslijepodne**

- Izvori su ponovo preuzeti. Novi su stopartex.com, ARTEX Intel i VulnCheck.
- Najviše novih adresa ima podatak star do 14 dana iz ThreatBooka i stopartex.com.
- Uklonjene su i dvije adrese koje su prepoznate kao izlazi Tor mreže.
- Preporuke u vodiču i rok liste (10.1.2027) su isti.

**31.12.2026, jutro**

- Svi izvori koji su u međuvremenu objavili nove podatke su ponovo preuzeti. Uklonjene su adrese kojih više nema u svježim podacima ili su starije od 14 dana, osim onih viđenih u napadu.
- Novi izvori su ThreatBook, C2IntelFeeds, Offensive AI Intelligence, artex-threat-intel i Secure Data Solutions.
- Nepotvrđeni podaci idu u listu za blokadu samo ako istu adresu ima još bar jedan izvor. Zato je i broj adresa za provjeru veći.
- Preporuke u vodiču nisu mijenjane, samo brojke o listi.
- Rok liste je ostao isti, 10.1.2027.

**29.12.2026.**

- Lista je osvježena iz istih izvora i proširena novim podacima. Uklonjene su adrese bez svježeg podatka u zadnjih 14 dana, osim onih viđenih u napadu.
- Dodane su dvije adrese iz upada koji je objavio [Frappe](https://frappe.io/blog/frappe-cloud/security-incident-23-12-2026).
- Lista ima novo ime, New Year AIpocalypse AOF List, a vodič je New Year AIpocalypse Survival Guide. Adrese fajlova su iste.
- U vodič je dodana provjera crva na IIS serverima, a osvježen je i pregled CISA kataloga.
- Rok liste je ostao isti, 10.1.2027.

**28.12.2026.**

- Lista je osvježena iz istih izvora i proširena novim podacima. Novi izvori su Cipher Cortex i ThreatDefence.
- Dodan je [cyber vodič](VODIC.md) na bosanskom i engleskom.
- Vodič ima grafike i dva scenarija: kada prvo logovati, a kada odmah blokirati cijelu listu.
- Dodan je [`aof-lista-cista.txt`](lista/aof-lista-cista.txt), ista lista bez redova s oznakom `#`.
- Rok liste je ostao isti, 10.1.2027.

„Za provjeru“ su manje pouzdane adrese koje su samo u CSV-u i nisu u listi za blokadu.

---

# Change history

[Bosanski](#istorija-izmjena) | **English** | [Back to the AOF list](README.en.md)

| List date | Addresses | Added | Removed | Seen in attacks | To check |
|---|---:|---:|---:|---:|---:|
| 1 Jan 2027 | 18,560 | 1,489 | 824 | 502 | 6,285 |
| 31 Dec 2026, third refresh | 17,895 | 269 | 70 | 499 | 6,285 |
| 31 Dec 2026, afternoon | 17,696 | 1,952 | 4 | 499 | 6,365 |
| 31 Dec 2026, morning | 15,748 | 2,916 | 1,531 | 482 | 6,557 |
| 29 Dec 2026 | 14,363 | 5,969 | 3,051 | 444 | 1,629 |
| 28 Dec 2026 | 11,445 | 716 | 228 | 442 | 2,067 |
| 27 Dec 2026 | 10,957 | | | 161 | 1,274 |

**1 January 2027**

- ThreatFox (abuse.ch) is a new source, downloaded through the public feed ioc.waqasobeidy.com.
- The other sources were downloaded again. ThreatBook, stopartex.com, C2IntelFeeds, Offensive AI Intelligence and CSIRT Italia have new data.
- Three addresses from reports by Arctic Wolf, SOCRadar and NorForge were also added.
- Addresses that are old or no longer have enough recent confirmation were removed.
- The list is valid until 11 January 2027.
- The guide has a new [overview by continent and country](GUIDE.en.md#overview-by-continent-and-country), with advice on GeoIP blocking.
- A [What's next](GUIDE.en.md#whats-next-my-view-of-2027) part was added, my view of AI safety and a three-step strategy for 2027, with a plan for the first 90 days.
- vCenter, Trellix HX and HaloPSA from the CISA catalog, CISA advice on AOF tools and address lists from NemesIIS attacks were added to the guide.

**31 December 2026, third refresh**

- The public MISP feed of CSIRT Italia is a new source.
- 30 addresses from my own observations were also added. Their link to AOF tools is not confirmed.
- offensive.agency and C2IntelFeeds were downloaded again because they have newer data. Addresses without enough recent confirmation were removed.
- The recommendations in the guide and the expiry date (10 January 2027) are the same.

**31 December 2026, afternoon**

- The sources were downloaded again. New ones are stopartex.com, ARTEX Intel and VulnCheck.
- Most of the new addresses have data up to 14 days old from ThreatBook and stopartex.com.
- Two addresses recognized as Tor network exits were removed.
- The recommendations in the guide and the expiry date (10 January 2027) are the same.

**31 December 2026, morning**

- All sources that have published new data since then were downloaded again. Addresses that are no longer in fresh data or are older than 14 days were removed, except those seen in attacks.
- New sources: ThreatBook, C2IntelFeeds, Offensive AI Intelligence, artex-threat-intel and Secure Data Solutions.
- Unconfirmed data goes into the block list only when at least one more source has the same address. That is also why there are more addresses to check.
- The recommendations in the guide have not changed, only the numbers about the list.
- The expiry date has not changed: 10 January 2027.

**29 December 2026**

- The list was refreshed from the same sources and extended with new data. Addresses with no fresh data in the last 14 days were removed, except those seen in attacks.
- Two addresses were added from an intrusion published by [Frappe](https://frappe.io/blog/frappe-cloud/security-incident-23-12-2026).
- The list has a new name, New Year AIpocalypse AOF List, and the guide is now the New Year AIpocalypse Survival Guide. File paths are the same.
- The guide now covers a check for the worm on IIS servers, and the summary of the CISA catalog was updated.
- The expiry date has not changed: 10 January 2027.

**28 December 2026**

- The list was refreshed from the same sources and extended with new data. Cipher Cortex and ThreatDefence are new sources.
- The [cyber guide](GUIDE.en.md) was added in Bosnian and English.
- The guide has graphics and two scenarios: when to log first and when to block the whole list right away.
- [`aof-lista-cista.txt`](lista/aof-lista-cista.txt) was added: the same list without lines marked `#`.
- The expiry date has not changed: 10 January 2027.

"To check" means less reliable addresses that are only in the CSV and not in the block list.
