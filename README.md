<p align="center"><img src="assets/banner-bs.svg" alt="AOF lista: izloženi AI alati za ofanzivno testiranje" width="100%"></p>

<p align="center"><b>Bosanski</b> | <a href="README.en.md">English</a></p>

<p align="center">Vrijedi do <b>10.1.2027.</b> &nbsp;|&nbsp; <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/eramic">LinkedIn</a></p>

Besplatna lista IP adresa za one koji brane mrežu, a nemaju plaćen izvor podataka o prijetnjama. Većina su serveri na kojima je izložen neki AI alat za automatizovano penetracijsko testiranje, npr. ARTEX, CyberStrikeAI, PentAGI ili Cairn. Manji dio su adrese koje su FBI ili Wiz povezali sa stvarnim napadima.

> [!NOTE]
> Ovo je moj privatni projekat. Radim ga u svoje ime i ne predstavlja stavove mog poslodavca, klijenata ni bilo koje organizacije. Kontakt: [LinkedIn](https://www.linkedin.com/in/eramic)

> [!WARNING]
> Adresa na listi nije dokaz napada. Ove alate koriste i ovlašteni testeri, istraživači i studenti. Prvo uključite samo logovanje, pa tek onda blokadu.

## Brzi početak

1. Provjerite da na listi nisu vaše adrese, adrese partnera, usluga koje koristite ili vaših pentestera.
2. Učitajte [`lista/aof-lista.txt`](lista/aof-lista.txt) u firewall i nekoliko dana samo logujte.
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
| [`lista/aof-lista.txt`](lista/aof-lista.txt) | 10.957 adresa, jedna po redu, za firewall |
| [`lista/aof-lista.csv`](lista/aof-lista.csv) | iste adrese sa izvorom i datumom, plus 1.274 manje pouzdane sa preporukom `provjeri` |
| [`lista/opsezi-provjeriti.txt`](lista/opsezi-provjeriti.txt) | 25 cijelih /24 opsega, odvojeno jer mogu zahvatiti tuđe servere |

## Izvori

Podaci su prikupljeni korištenjem javnih izvora. Spojio sam ih, filtrirao i skratio.

| Izvor | Adresa | Podaci od | Licenca |
|---|---:|---|---|
| [offensive.agency](https://www.offensive.agency), data by ONYPHE, preko [dnevne kopije](https://github.com/jonathanhsong/AOF_IOCs) | 5.946 | 26.12.2026. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Defensive Networks ARTEX IOC Feed](https://github.com/Defensive-Networks/ARTEX_IOC_FEED) | 3.915 | 22.12.2026. | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| Vlastita pretraga javnih izvora | 3.822 | 27.12.2026. | |
| [FBI IC3, PSA](https://www.ic3.gov/PSA/2026/PSA261205) | 102 | 5.12.2026. | nije navedena |

U više izvora je 2.568 adresa, pa je zbir veći od ukupnog broja. Za 161 adresu postoji javna informacija da je viđena u napadu, prema FBI-ju ili [Wiz Researchu](https://github.com/wiz-sec-public/wiz-research-iocs). Izvori nisu odobrili ovu listu niti stoje iza nje.

**Izostavljeno:** adrese označene kao honeypot, CDN i dijeljene adrese koje su prepoznate, serveri žrtava i adrese koje traže ručnu provjeru, npr. obrazovne i državne ustanove.

## Ograničenja

- Nisam skenirao internet, otvarao panele, prijavljivao se na njih niti provjeravao pojedinačne adrese.
- Lista brzo zastarijeva. Provajderi dodjeljuju adrese drugima, pa blokada može pogoditi nekoga ko s ovim alatima nema veze.
- FBI za svoje adrese traži da se provjere prije blokade. offensive.agency svoje podatke opisuje kao trag za provjeru, a ne kao dovoljan razlog za blokadu.
- Ima lažnih pogodaka, a lista je nepotpuna. Preimenovane verzije i paneli koji nisu izloženi internetu nisu uhvaćeni.
- Lista ne zamjenjuje ažuriranje sistema, višefaktorsku prijavu, rezervne kopije ni nadzor mreže.
- Koristite je na vlastitu odgovornost. Dajem je bez ikakve garancije i ne odgovaram za štetu ili prekid rada zbog njene upotrebe.
- Ne koristite je za skeniranje, pristup tuđim sistemima ili napade. Pristup bez dozvole je u većini zemalja krivično djelo.

## Licenca

Zbog licence Defensive Networksa cijela lista je pod [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): smijete je dijeliti i mijenjati uz navođenje izvora, ali ne i komercijalno. Defensive Networks posebno dozvoljava i firmama da njihove podatke koriste za zaštitu vlastite mreže. Prodaja i ugradnja u plaćene proizvode nisu dozvoljene.

## Uklanjanje adrese i kontakt

Ako je na listi vaša adresa, pišite mi na [LinkedIn](https://www.linkedin.com/in/eramic). Navedite adresu i datum liste. Ne morate objašnjavati zašto je alat bio izložen. Iz izvornih lista adresu uklanjaju samo njihovi autori.
