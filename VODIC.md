![New Year AIpocalypse Survival Guide: prijeteći robot s crvenim očima i Djed Mrazovom kapom, novogodišnje kuglice, vatromet i sat pred ponoć](assets/guide-bs.svg)

# New Year AIpocalypse Survival Guide: cyber vodič

**Bosanski** | [English](GUIDE.en.md) | [Nazad na AOF listu](README.md)

Stanje na dan 29.12.2026. Vodič je za male i srednje timove koji brane mrežu preko praznika i u januaru. Preporuke su iz objava agencija i istraživača, a izvor stoji uz svaku. Izbor i redoslijed su moji.

> [!CAUTION]
> Sumnjate da je napad u toku? Idite odmah na [scenarij 2](#scenarij-2-sumnjate-da-ste-pod-napadom).

![Plan u tri koraka: danas, ove sedmice i u januaru](assets/plan-bs.svg)

**Sadržaj:** [Danas](#danas) | [Ove sedmice](#ove-sedmice) | [U januaru](#u-januaru) | [AOF lista](#aof-lista-od-nje-je-sve-krenulo) | [Dva scenarija](#dva-scenarija-kada-logovati-a-kada-odmah-blokirati) | [Gdje prijaviti](#gdje-prijaviti) | [Izvori](#izvori)

## Šta se dešava

AOF alati (agentic offensive frameworks), kao što su ARTEX, CyberStrikeAI, PentAGI i Cairn, sami izvode većinu koraka penetracijskog testa. Koriste ih i napadači. Microsoft navodi da ARTEX ne donosi nove tehnike, ali da od izviđanja do privilegovanog pristupa može doći za nekoliko minuta ([Microsoft][ms]). Unit 42 je istražio 25 operacija alatom Cairn protiv najmanje 19 organizacija. U 10 organizacija napadači su dobili pristup ili izvukli podatke, uglavnom preko poznatih slabosti ([Help Net Security][helpnet]).

Vrijeme za zakrpe je zato kraće. Microsoft je 8.12. objavio zakrpu za NemesIIS, a prvi pokušaj zloupotrebe zabilježen je već narednog jutra. Napadač je zatim uz ARTEX postavio web shell na 81 server američkih državnih institucija za manje od 13 sati ([Infrawatch][infrawatch]).

![Vremenska linija NemesIIS-a: zakrpa 8.12, prvi pokušaj zloupotrebe narednog jutra, zatim web shell na 81 serveru za manje od 13 sati](assets/brzina-bs.svg)

Napadi su potvrđeni i u Hrvatskoj. Hrvatski NCSC-HR potvrdio je u 2026. niz napada AI agenata na ciljeve u javnom i finansijskom sektoru i IKT uslugama ([Bug.hr][bughr]).

## Danas

1. **Isključite s interneta ono što vam preko praznika ne treba.** Admin paneli za firewall, VPN, hypervisor, backup i cloud ne smiju biti javno dostupni. Sistemima koji moraju ostati dostupni ograničite pristup po državi ili IP adresi. ([CERT-EU][certeu], [FBI][fbi], [Australija][au], [Švicarska][ch-praznici])
2. **Zakrpite sisteme koji su dostupni s interneta.** CERT-EU traži da to bude po mogućnosti u roku od jednog dana od objave zakrpe, a švicarski NCSC za kritične ranjivosti odmah ili najkasnije za 24 sata. Ako ne možete zakrpiti, ograničite pristup ili ugasite sistem. ([CERT-EU][certeu], [Švicarska][ch])
3. **Prvo provjerite IIS i Exchange**, ako ih imate. Koraci su [ispod](#prvo-provjerite-ova-dva-sistema).
4. **Odredite ko je dežuran i šta smije sam uraditi.** Dežurni treba unaprijed imati ovlaštenje da instalira hitnu zakrpu, izoluje ili ugasi sistem, opozove pristupne podatke i pozove pomoć. ([CERT-EU][certeu])
5. **Uklonite početne lozinke i neaktivne naloge.** ([CERT-EU][certeu])
6. **Provjerite da se logovi zaista prikupljaju:** prijave, administratorske radnje, web serveri i firewall. Microsoft upozorava da prazan rezultat pretrage malo znači ako se logovi ne prikupljaju. ([Microsoft][ms])
7. **Učitajte [AOF listu](README.md) i prvo samo logujte.** Ako sumnjate da je napad već u toku, blokirajte odmah, prema [scenariju 2](#scenarij-2-sumnjate-da-ste-pod-napadom). To je jedan od najbržih koraka na ovom spisku, a načini uvoza su [ispod](#aof-lista-od-nje-je-sve-krenulo). Koristite je uz ostale korake: Wiz i britanski NCSC upozoravaju da napadači mijenjaju adrese preko proxyja, pa sama blokada po IP adresi ima ograničen učinak. ([Wiz][wiz], [NCSC UK][uk])

### Prvo provjerite ova dva sistema

**IIS sa ASP.NET-om na .NET Frameworku 3.5 ili 4.6.2 do 4.8.1 (NemesIIS, CVE-2026-142748).** Ranjivost se iskorištava u napadima.

1. Ako sumnjate da je server već kompromitovan, sačuvajte dokaze prije restarta.
2. Instalirajte .NET Framework zakrpu od 8.12. i vanrednu Windows zakrpu od 10.12. Jedna ne zamjenjuje drugu.
3. Restartujte cijeli server, i to svaki iza load balancera. Restart samog IIS-a ili application poola nije dovoljan.
4. Zamijenite ASP.NET machine keys, na svim serverima u farmi istovremeno. Zakrpa ne poništava ključ koji je napadač već uzeo.
5. Potražite nepoznate ASPX fajlove i neobične procese koje pokreće `w3wp.exe`.
6. Provjerite tragove crva koji se širi preko ove ranjivosti: fajl `iis.exe`, zakazane zadatke `WinDefUpd` i `WinDefUpdBoot`, izuzetke u Defenderu koje niste vi dodali i skeniranje interneta sa servera. Zakrpa ne uklanja crva koji je već na serveru. ([Microsoft][ms-iis])

Za Windows Server 2012 i 2012 R2 Qualys navodi da su pogođeni i da zakrpa nije navedena. ([Qualys][qualys], [Unit 42][unit42], [Infrawatch][infrawatch])

**Exchange Server (CVE-2026-145693).** Napad ide preko posebno pripremljenog maila koji korisnik otvori u Outlooku na webu. Microsoftova objava, zadnji put mijenjana 10.12., kaže da trajna zakrpa još nije izašla. Za Exchange SE provjerite da li je Emergency Mitigation Service primijenio privremenu zaštitu, a na serverima bez interneta pokrenite EOMT skriptu. Exchange 2016 i 2019 više nemaju podršku i Microsoft ih opisuje kao trajno ranjive. Exchange Online nije pogođen. ([Microsoft][exchange])

Ostalo provjerite u CISA-inom katalogu ranjivosti koje se iskorištavaju. Od 1. do 29.12. dodane su 64, između ostalog za Cisco ASA i FTD, Fortinet, F5 BIG-IP, VMware vCenter, Veeam, Drupal i Mitel MiCollab. ([CISA KEV][kev])

## Ove sedmice

1. **Uključite MFA na svim nalozima dostupnim s interneta**, i za servisne, gostujuće i naloge dobavljača gdje je to moguće. Za administratore koristite passkey ili sigurnosni ključ. ([Australija][au], [Microsoft][ms])
2. **Popišite sve što je vidljivo s interneta i ko je za to odgovoran.** Uključite partnerske portale, stare servise i integracije. ([NCSC UK][uk], [FBI][fbi])
3. **Pronađite i zamijenite izložene kredencijale** (lozinke, ključeve i tokene). Pretražite repozitorije, `.env` fajlove, skripte, CI/CD i kontejnere. Nađenu lozinku ili ključ zamijenite, jer brisanje iz koda nije dovoljno. ([FBI][fbi], [Microsoft][ms], [Google][google])
4. **Pregledajte aplikacije sa pristupom cloudu.** Uklonite nepotrebne OAuth i druge vanjske aplikacije. Uključite upozorenje na nove ključeve, dozvole i administratorske uloge. ([Kanada][ca], [FBI][fbi])
5. **Postavite EDR na servere**, prvo na one izložene internetu, i provjerite da li svaki agent javlja podatke. ([CERT-EU][certeu])
6. **Uključite upozorenja na promjene u ponašanju (behavioral analiza):** nagli rast neuspjelih prijava, mnogo grešaka pa uspješan zahtjev i neobičan izlazni saobraćaj sa servera. ([Kanada][ca], [Google][google], [Microsoft][ms])
7. **Ograničite broj zahtjeva** po nalogu, API tokenu i sesiji, a ne samo po IP adresi. ([NCSC UK][uk])
8. **Sakrijte detaljne greške od posjetilaca.** Stack trace, SQL greške i interne putanje ostavite samo u internim logovima. ([FBI][fbi], [Kanada][ca])
9. **Testirajte vraćanje iz rezervne kopije** i držite jednu kopiju van mreže. ([Australija][au], [Kanada][ca], [Hrvatska][bughr])

## U januaru

1. **Odvojite javne servere od ostatka mreže.** Sa njih blokirajte nepotreban SMB, RDP, SSH, LDAP i pristup bazama prema unutra, a izlaz na internet svedite na ono što im treba. ([Australija][au], [Google][google])
2. **Zamijenite trajne ključeve kratkotrajnim** i svakom servisnom nalogu dajte samo prava koja mu trebaju. ([FBI][fbi], [Google][google])
3. **Automatizujte prvu reakciju**, npr. opoziv naloga i izolaciju računara. Radnje trebaju biti unaprijed odobrene, usko ograničene i povratne. ([Australija][au], [FBI][fbi])
4. **Dogovorite pomoć za incidente prije nego što zatreba.** Švicarski NCSC navodi da su takve firme blizu popunjenih kapaciteta. ([Švicarska][ch])
5. **Uvježbajte plan** za napad koji traje par minuta, uključujući rad bez računara. ([Švicarska][ch], [Australija][au])
6. **Postavite mamce (engl. honeypots)**, npr. lažne ključeve i naloge koje niko ne bi smio koristiti. ([NCSC UK][uk], [Microsoft][ms])
7. **Ograničite vlastite AI alate.** Alat koji čita mailove, tikete ili fakture ne treba bez odobrenja čovjeka plaćati, mijenjati podatke ili postavke. ([FBI][fbi], [CERT-EU][certeu])
8. **Popravljajte i nalaze niskog rizika**, jer ih ovi alati povezuju u ozbiljan napad. ([CERT-EU][certeu-artex])
9. **Dogovorite uslove s dobavljačima:** brzo zakrpljivanje, MFA i obavještenje o incidentu. ([CERT-EU][certeu])

## AOF lista: od nje je sve krenulo

Ovaj vodič je nastao oko [AOF liste](README.md), besplatne liste od **17.907 IP adresa** povezane s ofanzivnim AI alatima. Jedan je fajl, bez registracije, i možete ga učitati u firewall koji već imate.

**Od čega se sastoji.** Lista spaja više izvora, među njima FBI, ONYPHE preko offensive.agency i Defensive Networks. Većina adresa su serveri na kojima je izložen ARTEX, CyberStrikeAI, PentAGI ili sličan alat. Za 499 adresa postoji javna informacija da su viđene u napadu. Honeypoti, prepoznate CDN adrese i serveri žrtava su izostavljeni.

**Čemu služi i kako pomaže:**

- **Pogled unazad.** Uporedite listu sa starim logovima i za nekoliko minuta vidite da li vas je neka od ovih adresa već posjetila.
- **Upozorenje.** Ako se računar iz vaše mreže spaja na adresu s liste, imate konkretan trag za provjeru.
- **Blokada.** Firewall odbija ove adrese prije nego što dođu do vaših servera.
- **Kontekst.** CSV pokazuje koliko je podatak star i da li je adresa viđena u napadu, a za većinu adresa i izvor.

**Kako je brzo uvesti.** Adresa za automatsko preuzimanje je:

```text
https://raw.githubusercontent.com/ramice/aof-list/main/lista/aof-lista-cista.txt
```

| Gdje | Kako |
|---|---|
| Palo Alto | External Dynamic List, tip IP List ([uputstvo][pan]) |
| FortiGate | IP address threat feed, pa u pravilo kao izvor ili odredište ([uputstvo][forti]) |
| pfSense | alias tipa URL Table (IPs) ([uputstvo][pfsense]) |
| OPNsense | alias tipa URL Table (IPs) ([uputstvo][opnsense]) |
| Linux | ipset i iptables, komande su [u README-u](README.md#brzi-početak-s-listom) |
| WAF, ACL i drugi firewall | uvezite TXT kao grupu ili listu adresa, ako je uređaj podržava |
| SIEM | uvezite CSV i poredite ga s logovima |

Nemate ništa od toga? Provjerite log web servera na Linuxu:

```bash
grep -wFf lista/aof-lista-cista.txt access.log
```

Poslije uvoza provjerite da li uređaj prikazuje oko 17.907 adresa. Neki uređaji imaju ograničenje broja adresa. Ovaj fajl sadrži samo adrese, bez redova s oznakom `#`, jer ih ne preskače svaki uređaj. Ista lista s datumom, rokom i izvorima na početku je [`aof-lista.txt`](lista/aof-lista.txt). Kada prvo logovati, a kada odmah blokirati, piše u [scenarijima](#dva-scenarija-kada-logovati-a-kada-odmah-blokirati). Adresa na listi nije dokaz napada, a lista vrijedi do 10.1.2027.

<details>
<summary><b>Primjeri uvoza za Palo Alto, pfSense i OPNsense</b></summary>

Primjeri su napisani prema dokumentaciji proizvođača i nisu isprobani na uređajima. Nazivi menija i opcija se razlikuju po verziji. Prije izmjene napravite rezervnu kopiju konfiguracije, a primjer prvo isprobajte van produkcije.

#### Palo Alto

1. Objects > External Dynamic Lists > Add. Tip je IP List, a u Source upišite adresu za preuzimanje.
2. Pošto je adresa HTTPS, izaberite Certificate Profile sa root i intermediate CA certifikatima koji odgovaraju serveru.
3. Kliknite Test Source URL, izaberite koliko često se lista provjerava, pa OK.
4. Policies > Security > Add. U jednom pravilu stavite listu kao Source, u drugom kao Destination, a akcija je Deny. Pravila stavite iznad onih koja dozvoljavaju saobraćaj.
5. Commit, pa provjerite učitane adrese u Objects > External Dynamic Lists i pogotke u Monitor > Logs > Traffic.

Broj adresa je ograničen po modelu, a višak se preskače uz zapis u System logu. ([lista][pan-cfg], [pravilo][pan-rule], [ograničenja][pan-limit])

#### pfSense i OPNsense

1. Firewall > Aliases, novi alias tipa URL Table (IPs) s adresom za preuzimanje i osvježavanjem jednom dnevno.
2. Napravite pravilo Block na WAN-u s aliasom kao izvorom i pravilo na LAN-u s aliasom kao odredištem. Uključite logovanje i stavite ih iznad pravila koja dozvoljavaju saobraćaj.
3. Provjerite učitane adrese: na pfSenseu Diagnostics > Tables, na OPNsenseu Firewall > Diagnostics > Aliases.

([pfSense][pfsense], [OPNsense][opnsense])

</details>

## Dva scenarija: kada logovati, a kada odmah blokirati

![Ako nema sumnje na napad, prvo logujte pa blokirajte. Ako sumnjate na napad, odmah blokirajte cijelu listu](assets/scenarij-bs.svg)

### Scenarij 1: imate vremena

Nema znakova napada i listu uvodite unaprijed.

1. Provjerite da na listi nisu vaše adrese, adrese partnera i usluga koje koristite.
2. Nekoliko dana samo logujte i pogledajte šta bi blokada zahvatila.
3. Zatim blokirajte u oba smjera i ostavite logovanje uključeno.

### Scenarij 2: sumnjate da ste pod napadom

> [!IMPORTANT]
> Ovdje nemate vremena za nekoliko dana logovanja. Preporučujem da odmah blokirate sve adrese s liste, u oba smjera. To može spriječiti ili usporiti napad, ali garancije nema. Napadač može doći i s adrese koje na listi nema, a adrese i mijenja preko proxyja ([Wiz][wiz], [NCSC UK][uk]).

**Primjer, izmišljen.** Firma ima ERP portal koji je dostupan s interneta. Petak je navečer, a dežurni u logu portala vidi stotine grešaka, zatim uspješan zahtjev s nepoznate adrese. Server portala odmah poslije toga šalje neobičan saobraćaj prema internetu.

1. **Blokirajte.** Na firewallu, WAF-u ili drugom sistemu blokirajte obostrano svu komunikaciju s adresama s [AOF liste](lista/aof-lista-cista.txt). Vremena za testiranje nema. Prekinite i veze koje su već otvorene, jer ih novo pravilo ne mora prekinuti. ([pfSense][pfstates])
2. **Izolujte portal.** Skinite ga s interneta i odvojite server od ostatka mreže. Sačuvajte logove i druge dokaze, ali izolaciju ne odgađajte zbog toga. ([FBI][fbi])
3. **Opozovite pristup i pregledajte server.** Zamijenite lozinke i ključeve do kojih je napadač mogao doći, i one koje portal koristi za bazu. Potražite web shellove, nove naloge i zakazane zadatke. ([FBI][fbi], [Kanada][ca])
4. **Prijavite incident**, i kad izgleda mali. Kontakti su [ispod](#gdje-prijaviti). ([CERT-EU][certeu])

Blokada ne zamjenjuje ostale korake. Ako prekine nešto što vam treba, napravite izuzetak samo za tu adresu, a ostatak liste ostavite blokiran.

## Gdje prijaviti

Kontakti su preuzeti sa navedenih stranica 28.12.2026. Ako je neko u opasnosti ili je krivično djelo u toku, prvo zovite policiju. Za ostale države pogledajte [spisak u engleskoj verziji](GUIDE.en.md#where-to-report): sve članice EU, Švicarska, Turska i druge.

| Država | Kontakt | Izvor |
|---|---|---|
| Albanija | soc@aksk.gov.al, +355 4 222 1039 | [AKSK][al] |
| Bosna i Hercegovina | Nadležna policijska tijela, jedinice za visokotehnološki kriminal ili CERT Republike Srpske | |
| Crna Gora | kontakt@cirt.me, +382 20 247 863 | [CIRT.ME][me] |
| Hrvatska | incident@cert.hr za građane i privatne firme. Državna tijela i lokalna uprava prijavljuju [NCSC-HR-u](https://ncsc.hr/hr/prijava-incidenta) | [Nacionalni CERT][hr] |
| Kosovo | reports@kos-cert.org ili obrazac na istoj stranici | [KOS-CERT][kos] |
| Sjeverna Makedonija | [obrazac](https://mkd-cirt.mk/onlajn-prijava), soc@mkd-cirt.mk ako obrazac ne radi, +389 2 3091 232 | [MKD-CIRT][mk] |
| Slovenija | cert@cert.si, +386 1 479 88 00 | [SI-CERT][si] |
| Srbija | info@cert.rs ili obrazac na www.cert.rs | [Nacionalni CERT][rs] |

Ako vaša organizacija ima zakonsku obavezu prijave, provjerite rok i nadležni organ.

## Izvori

<details>
<summary>Prikaži spisak izvora</summary>

| Izvor | Datum |
|---|---|
| [FBI: AI napadi i preporuke][fbi] | 5.12.2026. |
| [FBI: pregled ARTEX-a][fbi-artex] | 13.11.2026. |
| [CERT-EU: zatvorite vrata prije praznika][certeu] | 16.12.2026. |
| [CERT-EU: upozorenje o ARTEX-u][certeu-artex] | 5.11.2026. |
| [NCSC UK: odbrana od agentskih napada][uk] | 24.11.2026. |
| [NCSC Švicarska: AI agenti mijenjaju prijetnje][ch] | 16.12.2026. |
| [NCSC Švicarska: mjere za praznike][ch-praznici] | 24.12.2026. |
| [Preporuke NCSC-HR, prema Bug.hr-u][bughr] | 18.12.2026. |
| [EU CSIRTs Network: upozorenja članica o AI napadima][cnw], za dodatno čitanje | 16.12.2026. |
| [Australija, cyber.gov.au: iskustva s AI alatima][au] | nije naveden |
| [Kanadski centar za cyber sigurnost][ca] | izmijenjeno 21.11.2026. |
| [CISA KEV katalog][kev] | verzija od 29.12.2026. |
| [Microsoft o ARTEX-u][ms] | 25.11.2026., izmijenjeno 15.12. |
| [Microsoft o Exchangeu][exchange] | izmijenjeno 10.12.2026. |
| [Google i Mandiant][google] | 30.10.2026. |
| [Wiz Research][wiz] | 23.11.2026. |
| [Fortinet][fortinet], za dodatno čitanje | 22.12.2026. |
| [Infrawatch o NemesIIS kampanji][infrawatch] | 11.12.2026. |
| [Qualys o NemesIIS-u][qualys] | 9.12.2026., izmijenjeno 16.12. |
| [Unit 42 o NemesIIS-u][unit42] | izmijenjeno 17.12.2026. |
| [Microsoft o NemesIIS-u i crvu][ms-iis] | 11.12.2026., dopunjeno 15.12. |
| [Singapur, CSA i policija: upozorenje o AI napadima][sg], za dodatno čitanje | 27.12.2026. |
| [Help Net Security o Cairnu][helpnet] | 12.11.2026. |

Preporuke su prepričane i skraćene. Za tačan tekst otvorite izvor. Navedene organizacije nisu odobrile ovaj vodič niti stoje iza njega.

</details>

## Pravne napomene i ograničenja

- **Privatni projekat.** Vodič i lista su moj privatni projekat i ne predstavljaju stavove mog poslodavca, klijenata ni bilo koje organizacije.
- **Bez garancije.** Sadržaj dajem takav kakav jeste i ne garantujem da je tačan, potpun ili ažuran. Koristite ga na vlastitu odgovornost. U mjeri u kojoj to zakon dozvoljava, ne odgovaram za štetu, gubitak podataka ili prekid rada zbog njegove upotrebe.
- **Nije stručni ni pravni savjet.** Vodič je opšti i ne zamjenjuje procjenu vašeg sistema, uputstva proizvođača ni pravni savjet. Obaveze prijave i rokovi zavise od vaše države i djelatnosti.
- **Adresa na listi nije optužba.** Ne tvrdim da je vlasnik, provajder ili korisnik adrese počinio napad ili krivično djelo.
- **Samo za odbranu.** Ne koristite listu ni vodič za skeniranje, pristup tuđim sistemima, napade ili otkrivanje identiteta osoba. Pristup bez dozvole je u većini zemalja krivično djelo.
- **Lični podaci.** IP adrese i logovi se u nekim državama mogu smatrati ličnim podacima. Za njihovu obradu u svojoj mreži odgovarate sami.
- **Bez povezanosti.** Navedene agencije, firme i autori izvora nisu odobrili ovaj projekat niti stoje iza njega. Nazivi proizvoda i zaštitni znakovi pripadaju njihovim vlasnicima.
- **Tuđe stranice i kontakti.** Linkovi i kontakti se mogu promijeniti i ne odgovaram za njihov sadržaj. Prije prijave ih provjerite.
- **Izmjene na sistemima.** Promjene prvo isprobajte gdje je to moguće i imajte plan za vraćanje. Prije rada provjerite da li je proizvođač objavio nešto novije.

Tekst vodiča je pod licencom [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), kao i lista. To se ne odnosi na tuđe sadržaje na koje vode linkovi. Uslovi i izvori liste su [u README-u](README.md#licenca).

[fbi]: https://www.ic3.gov/PSA/2026/PSA261205
[fbi-artex]: https://www.ic3.gov/CSA/2026/261113.pdf
[certeu]: https://cert.europa.eu/blog/close-the-doors-before-the-break
[certeu-artex]: https://cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex
[uk]: https://www.ncsc.gov.uk/sites/default/files/2026-12/Familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks.pdf
[ch]: https://www.bacs.admin.ch/en/newnsb/e49tO-t4z6Nk
[au]: https://www.cyber.gov.au/advisory/recent-experiences-of-ai-enabled-offensive-security-tools
[ca]: https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks
[ms]: https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
[google]: https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
[wiz]: https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks
[fortinet]: https://www.fortinet.com/blog/industry-trends/artex-rise-of-autonomous-ai-attack-campaigns
[infrawatch]: https://infrawatch.com/blog/artex-us-government-servers-nemesiis
[qualys]: https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now
[unit42]: https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
[ms-iis]: https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
[sg]: https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-021/
[exchange]: https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
[kev]: https://github.com/cisagov/kev-data
[helpnet]: https://www.helpnetsecurity.com/2026/11/12/cairn-autonomous-ai-cyberattacks/
[hr]: https://cert.hr/prijava-incidenta/prijava-kibernetickog-incidenta/
[rs]: https://www.cert.rs/files/shares/Uputstvo%20za%20prijavu%20incidenta.pdf
[me]: https://www.trusted-introducer.org/directory/teams/cirtme.html
[ch-praznici]: https://www.bacs.admin.ch/en/26-bedrohung-festtage-en
[bughr]: https://www.bug.hr/sigurnost/ai-agenti-napadaju-kriticne-ciljeve-u-hrvatskoj-ncsc-hr-preporucuje-zurne-mjere-65281
[cnw]: https://github.com/enisaeu/CNW/blob/main/advisories/2026/CNW-2026-08_AI-frameworks.md
[si]: https://www.cert.si/en/incident-reporting/
[kos]: https://kos-cert.org/kontakt
[mk]: https://mkd-cirt.mk/en/
[al]: https://aksk.gov.al/raporto-2/
[pan]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/formatting-guidelines-for-an-external-dynamic-list/ip-address-list
[forti]: https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/891236
[pfsense]: https://docs.netgate.com/pfsense/en/latest/firewall/aliases-types.html
[opnsense]: https://docs.opnsense.org/manual/aliases.html
[pan-cfg]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/configure-the-firewall-to-access-an-external-dynamic-list
[pan-rule]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists/enforce-policy-on-an-external-dynamic-list
[pan-limit]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists
[pfstates]: https://docs.netgate.com/pfsense/en/latest/troubleshooting/firewall.html
