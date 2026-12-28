<p align="center"><img src="assets/banner-bs.svg" alt="AOF List i AI New Year Apocalypse Cyber Guide" width="100%"></p>

# AOF List & AI New Year Apocalypse Cyber Guide

<p align="center"><b>Bosanski</b> | <a href="README.en.md">English</a></p>

<h3 align="center"><a href="VODIC.md">Otvori cyber vodič</a> &nbsp;|&nbsp; <a href="lista/aof-lista.txt">Otvori AOF listu</a></h3>

<p align="center">Lista vrijedi do <b>10.1.2027.</b> &nbsp;|&nbsp; <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/eramic">LinkedIn</a></p>

Ovdje su dvije stvari za one koji brane mrežu, a nemaju plaćen izvor podataka o prijetnjama:

- **[AOF lista](lista/aof-lista.txt):** 11.445 IP adresa povezanih s ofanzivnim AI alatima, iz šest izvora, u jednom fajlu za vaš firewall. Besplatno i bez registracije.
- **[Cyber vodič](VODIC.md):** šta uraditi danas, ove sedmice i u januaru, prema preporukama FBI-ja, CERT-EU-a, Microsofta, Googlea i drugih, sa linkom na izvor uz svaku.

Uz listu možete:

- provjeriti stare logove i vidjeti da li vas je neka od ovih adresa već posjetila
- dobiti upozorenje kad se računar iz vaše mreže spoji na neku od njih
- blokirati ih na firewallu prije nego što dođu do vaših servera

[Kako je uvesti na Palo Altu, FortiGateu, pfSenseu, OPNsenseu, Linuxu i u SIEM-u](VODIC.md#aof-lista-od-nje-je-sve-krenulo). Lista ne zamjenjuje zakrpe, MFA i zatvorene admin panele, pa pogledajte i [šta uraditi danas](VODIC.md#danas).

## O listi

Većina adresa su serveri na kojima je izložen neki AI alat za automatizovano penetracijsko testiranje, npr. ARTEX, CyberStrikeAI, PentAGI ili Cairn. Manji dio su adrese koje objavljeni izvještaji, npr. FBI-ja i Wiza, povezuju sa stvarnim napadima.

**Osvježeno 28.12.2026:** dodano je 716 adresa, a uklonjeno 228 u odnosu na verziju od 27.12. Uključena su i dva nova izvora. [Istorija izmjena](IZMJENE.md)

> [!NOTE]
> Ovo je moj privatni projekat. Radim ga u svoje ime i ne predstavlja stavove mog poslodavca, klijenata ni bilo koje organizacije. Kontakt: [LinkedIn](https://www.linkedin.com/in/eramic)

> [!WARNING]
> Adresa na listi nije dokaz napada. Ove alate koriste i ovlašteni testeri, istraživači i studenti. Ako nema znakova napada, prvo uključite samo logovanje, pa tek onda blokadu. Ako sumnjate da je napad u toku, preporučujem da odmah blokirate cijelu listu, prema [scenariju 2](VODIC.md#scenarij-2-sumnjate-da-ste-pod-napadom).

## Brzi početak s listom

1. Provjerite da na listi nisu vaše adrese, adrese partnera, usluga koje koristite ili vaših pentestera.
2. Učitajte [`lista/aof-lista-cista.txt`](lista/aof-lista-cista.txt) u firewall i nekoliko dana samo logujte.
3. Zatim blokirajte u oba smjera i ostavite logovanje uključeno. Ako računar iz vaše mreže pokušava da se spoji na adresu sa liste, provjerite ga.
4. Uklonite pravila kad lista istekne ili učitajte noviju.

Većina firewalla može učitati listu kao vanjski izvor adresa (npr. External Dynamic List na Palo Altu ili URL Table alias na pfSenseu i OPNsenseu). Na Linuxu, samo logovanje za IPv4:

```bash
ipset create aof hash:ip -exist
grep -vE '^#|:' lista/aof-lista.txt | sed 's/^/add aof /' | ipset restore -exist
iptables -I INPUT  -m set --match-set aof src -j LOG --log-prefix "AOF-in "
iptables -I OUTPUT -m set --match-set aof dst -j LOG --log-prefix "AOF-out "
```

## Fajlovi

| Fajl | Sadržaj |
|---|---|
| [`VODIC.md`](VODIC.md) | vodič sa preporukama i izvorima, [engleska verzija](GUIDE.en.md) |
| [`lista/aof-lista.txt`](lista/aof-lista.txt) | 11.445 adresa, jedna po redu, s datumom, rokom i izvorima na početku |
| [`lista/aof-lista-cista.txt`](lista/aof-lista-cista.txt) | iste adrese bez redova s oznakom `#`, za automatsko preuzimanje na firewall |
| [`lista/aof-lista.csv`](lista/aof-lista.csv) | iste adrese sa izvorom i datumom, plus 2.067 manje pouzdane sa preporukom `provjeri` |
| [`lista/opsezi-provjeriti.txt`](lista/opsezi-provjeriti.txt) | 26 cijelih /24 opsega, odvojeno jer mogu zahvatiti tuđe servere |
| [`IZMJENE.md`](IZMJENE.md) | istorija izmjena liste i vodiča |
| [`licence/`](licence) | MIT licence za Cipher Cortex i ThreatDefence |

## Izvori liste

Izvori preporuka su navedeni [u vodiču](VODIC.md#izvori).

Podaci su prikupljeni korištenjem javnih izvora. Spojio sam ih, filtrirao i skratio.

| Izvor | Adresa | Podaci od | Licenca |
|---|---:|---|---|
| [offensive.agency](https://www.offensive.agency), data by ONYPHE, preko [dnevne kopije](https://github.com/jonathanhsong/AOF_IOCs) | 6.327 | 27.12.2026. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Defensive Networks ARTEX IOC Feed](https://github.com/Defensive-Networks/ARTEX_IOC_FEED) | 3.915 | 22.12.2026. | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| [Cipher Cortex, artex-iocs](https://github.com/CipherCortex/artex-iocs) | 2.657 | 28.12.2026. | [MIT](licence/CipherCortex-MIT.txt) |
| [ThreatDefence, agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections) | 219 | 25.12.2026. | [MIT](licence/ThreatDefence-MIT.txt) |
| Vlastita pretraga javnih izvora | 3.789 | 27.12.2026. | |
| [FBI IC3, PSA](https://www.ic3.gov/PSA/2026/PSA261205) | 102 | 5.12.2026. | nije navedena |

U više izvora su 4.813 adrese, pa je zbir veći od ukupnog broja. Za 442 adrese postoji javna informacija da su viđene u napadu, prema objavljenim izvještajima, npr. FBI-ja i [Wiz Researcha](https://github.com/wiz-sec-public/wiz-research-iocs). Izvori nisu odobrili ovu listu niti stoje iza nje.

**Izostavljeno:** adrese označene kao honeypot, CDN i dijeljene adrese koje su prepoznate, serveri žrtava i adrese koje traže ručnu provjeru, npr. obrazovne i državne ustanove.

**Druge liste:** [Vision](https://aof.vision.security/) objavljuje svoju listu AOF adresa, ali traži prijavu poslovnim mailom. Njihovi podaci nisu uključeni ovdje.

## Ograničenja

- Nisam skenirao internet, otvarao panele, prijavljivao se na njih niti provjeravao pojedinačne adrese.
- Lista brzo zastarijeva. Provajderi dodjeljuju adrese drugima, pa blokada može pogoditi nekoga ko s ovim alatima nema veze.
- FBI za svoje adrese traži da se provjere prije blokade. offensive.agency svoje podatke opisuje kao trag za provjeru, a ne kao dovoljan razlog za blokadu.
- Ima lažnih pogodaka, a lista je nepotpuna. Preimenovane verzije i paneli koji nisu izloženi internetu nisu uhvaćeni.
- Lista ne zamjenjuje ažuriranje sistema, višefaktorsku prijavu, rezervne kopije ni nadzor mreže.
- Koristite je na vlastitu odgovornost. Dajem je bez ikakve garancije i, u mjeri u kojoj to zakon dozvoljava, ne odgovaram za štetu ili prekid rada zbog njene upotrebe.
- Adresa na listi nije optužba protiv njenog vlasnika, provajdera ili korisnika.
- Ne koristite je za skeniranje, pristup tuđim sistemima ili napade. Pristup bez dozvole je u većini zemalja krivično djelo.

Ostale napomene, uključujući lične podatke i zaštitne znakove, su [u vodiču](VODIC.md#pravne-napomene-i-ograničenja).

## Licenca

Zbog licence Defensive Networksa cijela lista je pod [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): smijete je dijeliti i mijenjati uz navođenje izvora, ali ne i komercijalno. Defensive Networks posebno dozvoljava i firmama da njihove podatke koriste za zaštitu vlastite mreže. Prodaja i ugradnja u plaćene proizvode nisu dozvoljene.

## Uklanjanje adrese i kontakt

Ako je na listi vaša adresa, pišite mi na [LinkedIn](https://www.linkedin.com/in/eramic). Navedite adresu i datum liste. Ne morate objašnjavati zašto je alat bio izložen. Iz izvornih lista adresu uklanjaju samo njihovi autori.
