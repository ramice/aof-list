![AI New Year Apocalypse Cyber Guide: a robot skull in a party hat with fireworks](assets/guide-en.svg)

# AI New Year Apocalypse: cyber guide

[Bosanski](VODIC.md) | **English** | [Back to the AOF list](README.en.md)

As of 28 December 2026. This guide is for small and mid-sized teams defending a network over the holidays and in January. The recommendations come from agencies and researchers, and each one links to its source. The selection and order are mine.

## What is happening

AOF tools (agentic offensive frameworks) such as ARTEX, CyberStrikeAI, PentAGI and Cairn carry out most steps of a penetration test on their own. Attackers use them too. Microsoft says ARTEX brings no new techniques, but can get from reconnaissance to privileged access in a matter of minutes ([Microsoft][ms]). Unit 42 investigated 25 operations run with Cairn against at least 19 organizations. In 10 of them the attackers gained access or pulled data, mostly through familiar weaknesses ([Help Net Security][helpnet]).

That leaves less time to patch. Microsoft released the NemesIIS fix on 8 December, and the first exploit attempt was seen the next morning. An attacker using ARTEX then planted web shells on 81 US government servers in under 13 hours ([Infrawatch][infrawatch]).

Attacks have been confirmed in Croatia too. In 2026 its NCSC-HR confirmed a series of AI agent attacks on targets in the public and financial sectors and ICT services ([Bug.hr][bughr]).

## The AOF list: where it all started

This guide grew out of the [AOF list](README.en.md), a free list of **11,445 IP addresses** linked to offensive AI tools. It is one file, needs no registration, and loads into the firewall you already have.

**What is in it.** The list combines six sources, among them the FBI, ONYPHE through offensive.agency, and Defensive Networks. Most addresses are servers with an exposed ARTEX, CyberStrikeAI, PentAGI or similar tool. For 442 addresses there is public information that they were seen in an attack. Honeypots, recognized CDN addresses and victim servers are left out.

**What it is for and how it helps:**

- **Looking back.** Compare the list with your old logs and see in a few minutes whether any of these addresses have already visited you.
- **Warning.** If a computer on your network connects to a listed address, you have a concrete lead to check.
- **Blocking.** Your firewall rejects these addresses before they reach your servers.
- **Context.** For each address, the CSV shows the source, how old the data is and whether it was seen in an attack.

**How to roll it out quickly.** The address for automatic download is:

```text
https://raw.githubusercontent.com/ramice/aof-list/main/lista/aof-lista.txt
```

| Where | How |
|---|---|
| Palo Alto | External Dynamic List, type IP List ([instructions][pan]) |
| FortiGate | IP address threat feed, then use it in a policy as source or destination ([instructions][forti]) |
| pfSense | alias of type URL Table (IPs) ([instructions][pfsense]) |
| OPNsense | alias of type URL Table (IPs) ([instructions][opnsense]) |
| Linux | ipset and iptables, the commands are [in the README](README.en.md#quick-start-with-the-list) |
| WAF, ACL and other firewalls | import the TXT as an address group or list, if the device supports it |
| SIEM | import the CSV and match it against your logs |

None of these? Check a web server log on Linux:

```bash
grep -v '^#' lista/aof-lista.txt > aof.txt
grep -wFf aof.txt access.log
```

After importing, check that the device shows about 11,445 addresses. The file starts with lines marked `#`, and some devices limit the number of addresses. Log first, then block. An address on the list is not proof of an attack, and the list is valid until 10 January 2027.

### Import examples

The examples are based on vendor documentation and have not been tested on devices. Menu and option names differ by version. Back up your configuration before changing it, and try the example outside production first.

#### FortiGate

This example **blocks** the addresses in both directions right away and logs the attempts. Replace `wan1` and `internal` with the names of your interfaces.

```text
config system external-resource
    edit "AOF-lista"
        set type address
        set resource "https://raw.githubusercontent.com/ramice/aof-list/main/lista/aof-lista.txt"
        set refresh-rate 1440
        set server-identity-check basic
    next
end

config firewall policy
    edit 0
        set name "AOF-in-block"
        set srcintf "wan1"
        set dstintf "internal"
        set srcaddr "AOF-lista"
        set dstaddr "all"
        set action deny
        set match-vip enable
        set schedule "always"
        set service "ALL"
        set logtraffic all
    next
    edit 0
        set name "AOF-out-block"
        set srcintf "internal"
        set dstintf "wan1"
        set srcaddr "all"
        set dstaddr "AOF-lista"
        set action deny
        set schedule "always"
        set service "ALL"
        set logtraffic all
    next
end
```

1. Move both policies above the ones that allow traffic.
2. Open Security Fabric > External Connectors, edit the connector and click View Entries to see the loaded addresses.
3. If you want to log only at first, create just the connector and compare the addresses with your existing logs. Do not create a new ACCEPT policy only for logging, because it can let through traffic you otherwise block.
4. If your version does not accept `server-identity-check`, leave that line out.

These policies do not cover access to the FortiGate itself (admin, VPN). Use a local-in policy for that. ([Fortinet, feed][forti], [Fortinet, file format][forti-format], [Fortinet, match-vip][forti-vip])

#### Palo Alto

1. Objects > External Dynamic Lists > Add. The type is IP List, and Source is the download address.
2. Because the address is HTTPS, select a Certificate Profile with the root and intermediate CA certificates that match the server.
3. Click Test Source URL, choose how often the list is checked, then OK.
4. Policies > Security > Add. Use the list as Source in one rule and as Destination in another, with the action Deny. Put the rules above the ones that allow traffic.
5. Commit, then check the loaded addresses in Objects > External Dynamic Lists and the matches in Monitor > Logs > Traffic.

The number of addresses is limited by model, and extra entries are skipped with a System log entry. ([list][pan-cfg], [rule][pan-rule], [limits][pan-limit])

#### pfSense and OPNsense

1. Firewall > Aliases, new alias of type URL Table (IPs) with the download address, refreshed once a day.
2. Create a Block rule on WAN with the alias as source and a rule on LAN with the alias as destination. Turn on logging and put them above the rules that allow traffic.
3. Check the loaded addresses: Diagnostics > Tables on pfSense, Firewall > Diagnostics > Aliases on OPNsense.

([pfSense][pfsense], [OPNsense][opnsense])

## Today

1. **Take offline whatever you do not need over the holidays.** Admin panels for firewalls, VPNs, hypervisors, backup and cloud must not be publicly reachable. Limit access by country or IP address for systems that must stay reachable. ([CERT-EU][certeu], [FBI][fbi], [Australia][au], [Switzerland][ch-praznici])
2. **Patch systems that are reachable from the internet.** CERT-EU asks for this ideally within one day of a fix being released. The Swiss NCSC says critical vulnerabilities should be fixed immediately, or within 24 hours at the latest. If you cannot patch, restrict access or take the system offline. ([CERT-EU][certeu], [Switzerland][ch])
3. **Check IIS and Exchange first**, if you run them. The steps are [below](#check-these-two-systems-first).
4. **Decide who is on call and what they may do alone.** They should have authority in advance to install an urgent patch, isolate or shut down a system, revoke credentials and call for help. ([CERT-EU][certeu])
5. **Remove default passwords and dormant accounts.** ([CERT-EU][certeu])
6. **Check that logs are really being collected:** sign-ins, admin actions, web servers and firewall. Microsoft warns that an empty hunting result means little if the logs are not collected. ([Microsoft][ms])
7. **Load the [AOF list](README.en.md) and only log matches at first.** It is one of the quickest steps here, and the ways to import it are [above](#the-aof-list-where-it-all-started). Use it together with the other steps: Wiz and the UK NCSC warn that attackers rotate addresses through proxies, so blocking by IP alone has a limited effect. ([Wiz][wiz], [NCSC UK][uk])

### Check these two systems first

**IIS with ASP.NET on .NET Framework 3.5 or 4.6.2 to 4.8.1 (NemesIIS, CVE-2026-142748).** This vulnerability is being exploited.

1. If you suspect the server is already compromised, preserve evidence before restarting.
2. Install the .NET Framework update of 8 December and the out-of-band Windows update of 10 December. One does not replace the other.
3. Restart the server, including every node behind a load balancer. The NemesIIS fix is not complete without a restart.
4. Rotate the ASP.NET machine keys, on all servers in a farm at the same time. The patch does not cancel a key the attacker already has.
5. Look for unknown ASPX files and unusual processes started by `w3wp.exe`.

For Windows Server 2012 and 2012 R2, Qualys says they are affected and that no fix is listed. ([Qualys][qualys], [Unit 42][unit42], [Infrawatch][infrawatch])

**Exchange Server (CVE-2026-145693).** The attack uses a specially crafted email that a user opens in Outlook on the web. Microsoft's post, last changed on 10 December, says a permanent fix is not out yet. On Exchange SE, check that the Emergency Mitigation Service has applied the temporary protection. On servers without internet access, run the EOMT script. Exchange 2016 and 2019 are out of support and Microsoft describes them as permanently vulnerable. Exchange Online is not affected. ([Microsoft][exchange])

Check the rest against CISA's catalog of exploited vulnerabilities. From 1 to 23 December it gained 57 entries, including Cisco ASA and FTD, Fortinet, F5 BIG-IP, VMware vCenter, Veeam, Drupal and Mitel MiCollab. ([CISA KEV][kev])

## This week

1. **Turn on MFA for every account reachable from the internet**, including service, guest and supplier accounts where possible. Use passkeys or security keys for administrators. ([Australia][au], [Microsoft][ms])
2. **List everything visible from the internet and who owns it.** Include partner portals, old services and integrations. ([NCSC UK][uk], [FBI][fbi])
3. **Find and replace exposed secrets.** Search repositories, `.env` files, scripts, CI/CD and containers. Replace any password or key you find, because deleting it from the code is not enough. ([FBI][fbi], [Microsoft][ms], [Google][google])
4. **Review applications with access to your cloud.** Remove OAuth and other third-party apps you do not need. Alert on new keys, permissions and admin roles. ([Canada][ca], [FBI][fbi])
5. **Put EDR on servers**, starting with those exposed to the internet, and check that every agent is reporting. ([CERT-EU][certeu])
6. **Alert on behavior:** a sudden rise in failed sign-ins, many errors followed by a successful request, and unusual outbound traffic from servers. ([Canada][ca], [Google][google], [Microsoft][ms])
7. **Rate-limit** by account, API token and session, not only by IP address. ([NCSC UK][uk])
8. **Hide detailed errors from visitors.** Keep stack traces, SQL errors and internal paths in internal logs. ([FBI][fbi], [Canada][ca])
9. **Test restoring from backup** and keep one copy offline. ([Australia][au], [Canada][ca], [Croatia][bughr])

## In January

1. **Separate public servers from the rest of the network.** Block unnecessary SMB, RDP, SSH, LDAP and database traffic from them to the inside, and limit their internet access to what they need. ([Australia][au], [Google][google])
2. **Replace permanent keys with short-lived ones** and give each service account only the rights it needs. ([FBI][fbi], [Google][google])
3. **Automate the first response**, such as revoking accounts and isolating machines. These actions should be approved in advance, narrow and reversible. ([Australia][au], [FBI][fbi])
4. **Arrange incident response help before you need it.** The Swiss NCSC says such providers are close to capacity. ([Switzerland][ch])
5. **Rehearse the plan** for an attack that takes minutes, including working without computers. ([Switzerland][ch], [Australia][au])
6. **Set up decoys**, such as fake keys and accounts nobody should ever use. ([NCSC UK][uk], [Microsoft][ms])
7. **Limit your own AI tools.** A tool that reads email, tickets or invoices should not make payments or change records or settings without human approval. ([FBI][fbi], [CERT-EU][certeu])
8. **Fix low-severity findings too**, because these tools chain them into a serious attack. ([CERT-EU][certeu-artex])
9. **Agree terms with suppliers:** fast patching, MFA and incident notification. ([CERT-EU][certeu])

## If you think an attack is under way

1. Isolate the affected system and preserve logs and other evidence. Do not delay urgent containment while waiting for log exports. ([FBI][fbi])
2. Revoke compromised credentials, then replace every password and key the attacker could have reached. ([FBI][fbi], [Canada][ca], [CERT-EU][certeu])
3. Look for what was left behind: new accounts and keys, web shells, scheduled tasks and changed account recovery addresses. ([Canada][ca])
4. Report the incident right away, even if it looks small. ([CERT-EU][certeu])

### Where to report

Contacts taken from the linked pages on 28 December 2026. If someone is in danger or the crime is still going on, call the police first. Some CERTs mainly serve government and critical infrastructure and may refer you to the police.

| Country | How to report | Source |
|---|---|---|
| Albania | soc@aksk.gov.al, +355 4 222 1039 | [AKSK](https://aksk.gov.al/raporto-2/) |
| Austria | reports@cert.at, +43 1 5056416 78 | [CERT.at](https://www.cert.at/en/services/incident-report/) |
| Belgium | info@ccb.belgium.be, emergency +32 2 501 05 60 | [CCB](https://ccb.belgium.be/en/cert/report-incident) |
| Bosnia and Herzegovina | Competent police bodies, high-tech crime units or the CERT of Republika Srpska | |
| Bulgaria | cert@govcert.bg, 24/7 +359 2 445 77 66 | [CERT Bulgaria](https://www.govcert.bg/en/contact-us/) |
| Croatia | incident@cert.hr for citizens and private companies. State bodies and local government report to [NCSC-HR](https://ncsc.hr/hr/prijava-incidenta) | [National CERT](https://cert.hr/prijava-incidenta/prijava-kibernetickog-incidenta/) |
| Cyprus | info@csirt.cy, +357 22693094 | [CSIRT-CY](https://www.csirt.cy/en/contact-us) |
| Czechia | [form](https://portal.nukib.gov.cz/chci-vyridit/hlaseni-incidentu) | [NÚKIB](https://nukib.gov.cz/cs/kontakty/) |
| Denmark | report through virk.dk. Contact: CSIRT@fe-ddis.dk, +45 3332 5566 | [FE](https://www.fe-ddis.dk/da/arbejdsomrade-a/Cybertruslen/) |
| Estonia | raport.cert.ee, 24/7 +372 663 0299 | [CERT-EE](https://www.ria.ee/en/cyber-security/handling-cyber-incidents-cert-ee) |
| Finland | [form](https://www.kyberturvallisuuskeskus.fi/en/contact-us/e-services/report-information-security-incident) | [NCSC-FI](https://www.kyberturvallisuuskeskus.fi/en/contact-us/contact) |
| France | cert-fr@ssi.gouv.fr, 24/7 3218 or +33 9 70 83 32 18 | [CERT-FR](https://cert.cyber.gouv.fr/contact-us) |
| Germany | [form for companies](https://mip2.bsi.bund.de/meldungen/meldung-ohne-registrierung-erstellen/?meldestelle=10&formular=32), service center 0800 274 1000 | [BSI](https://www.bsi.bund.de/EN/Service-Navi/Kontakt/kontakt_node.html) |
| Greece | [incident reporting page](https://cyber.gov.gr/kyvernoepitheseis/anafora-symvanton/) | [National Cybersecurity Authority](https://cyber.gov.gr/el-csirt/) |
| Hungary | CSIRT@nki.gov.hu, +36 1 336 4833 | [NCSC Hungary](https://en.nki.gov.hu/) |
| Iceland | cert@cert.is or the online form (electronic ID) | [CERT-IS](https://island.is/en/report-security-incidents-to-cert-is) |
| Ireland | certreport@ncsc.gov.ie | [NCSC Ireland](https://www.ncsc.gov.ie/incidentreporting/) |
| Italy | info@csirt.gov.it | [CSIRT Italia, TF-CSIRT directory](https://tf-csirt.org/trusted-introducer/directory/teams/csirt-it/) |
| Kosovo | reports@kos-cert.org or the form on the same page | [KOS-CERT](https://kos-cert.org/kontakt) |
| Latvia | cert@cert.lv, 24/7 +371 67085888 | [CERT.LV](https://cert.lv/uploads/par-mums/RFC_2350_CERT-LV_21072025.pdf) |
| Lithuania | [form](https://www.nksc.lt/pranesti.html), phone 1843 | [NKSC](https://www.nksc.lt/kontaktai.html) |
| Luxembourg | info@circl.lu, +352 247 88444 | [CIRCL](https://www.circl.lu/report/) |
| Malta | csirtmalta@gov.mt, +356 2568 9830, emergency +356 9993 8085 | [CSIRTMalta, Trusted Introducer directory](https://www.trusted-introducer.org/directory/teams/csirtmalta-mt.html) |
| Montenegro | kontakt@cirt.me, +382 20 247 863 | [CIRT.ME, Trusted Introducer directory](https://www.trusted-introducer.org/directory/teams/cirtme.html) |
| Netherlands | [incident report page](https://www.ncsc.nl/cyberincidenten-melden-bij-het-ncsc), 24/7 | [NCSC-NL](https://www.ncsc.nl/contact) |
| North Macedonia | [form](https://mkd-cirt.mk/onlajn-prijava), soc@mkd-cirt.mk if the form fails, +389 2 3091 232 | [MKD-CIRT](https://mkd-cirt.mk/en/) |
| Norway | incidents@cert.no, 24/7 02497 or +47 23 31 07 50 | [NSM](https://nsm.no/fagomrader/digital-sikkerhet/nasjonalt-cybersikkerhetssenter/kontakt-ncsc/) |
| Poland | [form](https://incydent.cert.pl/#!/lang=en) | [CERT Polska](https://cert.pl/en/cvd/) |
| Portugal | cert@cert.pt, +351 210 497 399, after hours +351 910 599 284 | [CERT.PT](https://www.cncs.gov.pt/pt/certpt/rfc-2350) |
| Romania | office@dnsc.ro, +40 31 6202187, emergency +40 31 6202180 | [DNSC, TF-CSIRT directory](https://tf-csirt.org/trusted-introducer/directory/teams/dnsc/) |
| Serbia | info@cert.rs or the form at www.cert.rs | [National CERT](https://www.cert.rs/files/shares/Uputstvo%20za%20prijavu%20incidenta.pdf) |
| Slovakia | [form](https://jiskb.nbu.gov.sk/public-report/incident), incident@nbu.gov.sk only if the form fails | [SK-CERT](https://www.sk-cert.sk/sk/rady-a-navody/nahlasit-incident/index.html) |
| Slovenia | cert@cert.si, +386 1 479 88 00 | [SI-CERT](https://www.cert.si/en/incident-reporting/) |
| Spain | [form](https://www.incibe.es/incibe-cert/incidentes/notificaciones), advice on 017 | [INCIBE-CERT](https://incibe.es/en/incibe-cert/incidents/incident-handling) |
| Sweden | cert@cert.se, +46 10 382 80 00. Mandatory reports: [Cyberportalen](https://cyberportal.mcf.se/) | [CERT-SE](https://cert.se/rapportera/) |
| Switzerland | [form](https://www.report.ncsc.admin.ch/en/). In an emergency call the police on 112 or 117 | [NCSC](https://www.bacs.admin.ch/en/report-to-ncsc) |
| Türkiye | trcert@siberguvenlik.gov.tr, +90 312 412 17 70 (mainly government and critical infrastructure) | [TR-CERT, TF-CSIRT directory](https://tf-csirt.org/trusted-introducer/directory/teams/tr-cert/) |
| United Kingdom | [form](https://report.ncsc.gov.uk/) | [NCSC UK](https://www.ncsc.gov.uk/section/about-this-website/contact-us) |
| United States | [FBI IC3](https://www.ic3.gov) or a local FBI field office | [FBI](https://www.ic3.gov/PSA/2026/PSA261205) |

Elsewhere, contact your national CERT. If your organization is legally required to report, check the deadline and the competent authority.

## For you personally

- Turn on MFA wherever you can, starting with email and your bank.
- Install updates regularly.
- Be careful with unexpected emails, messages and calls. Share personal data only when it is really necessary.

Source: [Swiss NCSC][ch]. It gives the advice on updates to small and mid-sized companies, and the email and bank examples are mine.

## Sources

| Source | Date |
|---|---|
| [FBI: AI attacks and recommendations][fbi] | 5 Dec 2026 |
| [FBI: ARTEX overview][fbi-artex] | 13 Nov 2026 |
| [CERT-EU: close the doors before the break][certeu] | 16 Dec 2026 |
| [CERT-EU: ARTEX warning][certeu-artex] | 5 Nov 2026 |
| [NCSC UK: defending against agentic attacks][uk] | 24 Nov 2026 |
| [NCSC Switzerland: AI agents are changing the threat][ch] | 16 Dec 2026 |
| [NCSC Switzerland: holiday measures][ch-praznici] | 24 Dec 2026 |
| [NCSC-HR recommendations, via Bug.hr][bughr] | 18 Dec 2026 |
| [EU CSIRTs Network: member warnings on AI attacks][cnw], further reading | 16 Dec 2026 |
| [Australia, cyber.gov.au: experiences with AI tools][au] | not stated |
| [Canadian Centre for Cyber Security][ca] | modified 21 Nov 2026 |
| [CISA KEV catalog][kev] | version of 23 Dec 2026 |
| [Microsoft on ARTEX][ms] | 25 Nov 2026, modified 15 Dec |
| [Microsoft on Exchange][exchange] | modified 10 Dec 2026 |
| [Google and Mandiant][google] | 30 Oct 2026 |
| [Wiz Research][wiz] | 23 Nov 2026 |
| [Fortinet][fortinet], further reading | 22 Dec 2026 |
| [Infrawatch on the NemesIIS campaign][infrawatch] | 11 Dec 2026 |
| [Qualys on NemesIIS][qualys] | 9 Dec 2026, modified 16 Dec |
| [Unit 42 on NemesIIS][unit42] | data up to 12 Dec 2026 |
| [Help Net Security on Cairn][helpnet] | 12 Nov 2026 |

The recommendations are paraphrased and shortened. Open the source for the exact text. The organizations named here have not approved or endorsed this guide.

## Legal notes and limitations

- **Personal project.** The guide and the list are my personal project and do not represent the views of my employer, clients or any organization.
- **No warranty.** The content is provided as is, and I do not guarantee that it is accurate, complete or up to date. Use it at your own risk. To the extent permitted by law, I am not liable for damage, data loss or downtime caused by its use.
- **Not professional or legal advice.** This guide is general and does not replace an assessment of your own systems, vendor instructions or legal advice. Reporting duties and deadlines depend on your country and sector.
- **An address on the list is not an accusation.** I do not claim that the owner, provider or user of an address carried out an attack or committed a crime.
- **For defense only.** Do not use the list or the guide for scanning, accessing other people's systems, attacks or identifying people. Unauthorized access is a crime in most countries.
- **Personal data.** IP addresses and logs can be considered personal data in some countries. You are responsible for how you process them on your network.
- **No affiliation.** The agencies, companies and source authors named here have not approved or endorsed this project. Product names and trademarks belong to their owners.
- **Other people's sites and contacts.** Links and contacts can change, and I am not responsible for their content. Check them before you report.
- **Changes to systems.** Test changes first where you can and have a way to roll back. Check whether the vendor has published something newer before you start.

The text of the guide is under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), like the list. This does not apply to other people's content behind the links. The terms and sources of the list are [in the README](README.en.md#license).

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
[exchange]: https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
[kev]: https://github.com/cisagov/kev-data
[helpnet]: https://www.helpnetsecurity.com/2026/11/12/cairn-autonomous-ai-cyberattacks/
[ch-praznici]: https://www.bacs.admin.ch/en/26-bedrohung-festtage-en
[bughr]: https://www.bug.hr/sigurnost/ai-agenti-napadaju-kriticne-ciljeve-u-hrvatskoj-ncsc-hr-preporucuje-zurne-mjere-65281
[cnw]: https://github.com/enisaeu/CNW/blob/main/advisories/2026/CNW-2026-08_AI-frameworks.md
[pan]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/formatting-guidelines-for-an-external-dynamic-list/ip-address-list
[forti]: https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/891236
[pfsense]: https://docs.netgate.com/pfsense/en/latest/firewall/aliases-types.html
[opnsense]: https://docs.opnsense.org/manual/aliases.html
[forti-format]: https://docs.fortinet.com/document/fortigate/7.6.3/administration-guide/9463
[forti-vip]: https://community.fortinet.com/t5/FortiGate/Technical-Tip-DENY-Policy-for-Virtual-IP-Firewall-Policy/ta-p/192456
[pan-cfg]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/configure-the-firewall-to-access-an-external-dynamic-list
[pan-rule]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists/enforce-policy-on-an-external-dynamic-list
[pan-limit]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists
