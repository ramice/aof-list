![New Year AIpocalypse Survival Guide: a menacing robot with red eyes in a Santa hat, ornaments, fireworks and a clock near midnight](assets/guide-en.svg)

# New Year AIpocalypse Survival Guide

[Bosanski](VODIC.md) | **English** | [Back to the AOF list](README.en.md)

As of 1 January 2027. This guide is for small and mid-sized teams defending a network over the holidays and in January. The recommendations come from agencies and researchers, and each one links to its source. The selection and order are mine. The GeoIP blocking advice and the [What's next](#whats-next-my-view-of-2027) part are my own opinion.

> [!CAUTION]
> Do you suspect an attack is under way? Go straight to [scenario 2](#scenario-2-you-suspect-you-are-under-attack).

![A plan in three steps: today, this week and in January](assets/plan-en.svg)

**Contents:** [Overview by country](#overview-by-continent-and-country) | [Today](#today) | [This week](#this-week) | [In January](#in-january) | [What's next](#whats-next-my-view-of-2027) | [AOF list](#the-aof-list-where-it-all-started) | [Two scenarios](#two-scenarios-when-to-log-and-when-to-block-right-away) | [Where to report](#where-to-report) | [Sources](#sources)

## What is happening

AOF tools (agentic offensive frameworks) such as ARTEX, CyberStrikeAI, PentAGI and Cairn carry out most steps of a penetration test on their own. Attackers use them too. Microsoft says ARTEX brings no new techniques, but can get from reconnaissance to privileged access in a matter of minutes ([Microsoft][ms]). Unit 42 investigated 25 operations run with Cairn against at least 19 organizations. In 10 of them the attackers gained access or pulled data, mostly through familiar weaknesses ([Help Net Security][helpnet]).

That leaves less time to patch. Microsoft released the NemesIIS fix on 8 December, and the first exploit attempt was seen the next morning. An attacker using ARTEX then planted web shells on 81 US government servers in under 13 hours ([Infrawatch][infrawatch]).

![NemesIIS timeline: patch on 8 December, first exploit attempt the next morning, then web shells on 81 servers in under 13 hours](assets/brzina-en.svg)

Attacks have been confirmed in Croatia too. In 2026 its NCSC-HR confirmed a series of AI agent attacks on targets in the public and financial sectors and ICT services ([Bug.hr][bughr]). On 18 December ENISA, the EU CSIRTs Network and Europol said in a joint statement that these tools have already been used in the EU and that several member states are responding to such incidents ([CSA summary][csa]).

## Overview by continent and country

As of 1 January 2027. The figures on targets and on addresses come from different data, so they should not be compared directly.

![Published attacks by continent: Europe 122, Asia 107, North America 101, South America 17, Oceania 12, Africa 6. The United States has the most addresses seen in an attack, 117, followed by Hong Kong with 72](assets/pregled-en.svg)

### Where the targets are

From July to 31 December 2026, [stopartex.com][stopartex] listed 483 attacks linked to ARTEX and other AI tools. A country is given for 350 of them.

| Continent | Published attacks | Of these ARTEX, confirmed or suspected | Published in December | Most affected |
|---|---:|---:|---:|---|
| Europe | 122 | 27 | 80 | Germany 17, Switzerland 15, France 13 |
| Asia | 107 | 28 | 56 | South Korea 33, Taiwan 17, India 14 |
| North America | 101 | 32 | 65 | United States 89, Canada 12 |
| South America | 17 | 5 | 6 | Brazil 13, Argentina 2, Colombia 2 |
| Oceania | 12 | 1 | 6 | Australia 10, New Zealand 3 |
| Africa | 6 | 2 | 6 | Nigeria 2, South Africa 2 |

One attack can hit several countries, so the total is higher than 350. Technology companies are the most common target in Europe, and the financial sector in Asia. From the Western Balkans and its neighbours, Croatia is listed with two attacks and Slovenia with one. A country missing from the list may still have been attacked.

Two examples: Portugal's cybersecurity centre (CNCS) counted 40 incidents involving ARTEX up to the first week of December ([SAPO Tek][sapo]). In Taiwan at least 60 government websites were attacked within 48 hours of the NemesIIS vulnerability being disclosed ([Liberty Times][ltn]).

The list has only attacks that were made public, so countries that publish more are probably overrepresented. Some attacks were blocked, and in some the use of AI tools is only suspected.

### Top 10 countries attacks come from

The order is based on the 502 addresses on the list that were seen in an attack. These ten countries account for 72% of them.

| | Country | Addresses seen in an attack | Addresses on the whole list |
|---:|---|---:|---:|
| 1 | United States | 117 | 4,712 |
| 2 | Hong Kong | 72 | 2,989 |
| 3 | Netherlands | 27 | 733 |
| 4 | Czechia | 27 | 40 |
| 5 | Singapore | 24 | 1,136 |
| 6 | Brazil | 23 | 187 |
| 7 | Germany | 21 | 1,091 |
| 8 | Taiwan | 19 | 91 |
| 9 | Japan | 17 | 958 |
| 10 | Canada | 14 | 244 |

> [!NOTE]
> The table shows where the server is, not who the attacker is. Attackers rent servers and use proxies in other countries, so this is not proof that an attack comes from that state or its citizens.

The number of addresses is not the number of attacks. All 27 Czech addresses, for example, are from a single FBI list. Locations are from the [DB-IP](https://db-ip.com) database (IP Geolocation by DB-IP, June 2026) and are approximate. For Hong Kong it gives 2,989 addresses on the whole list, while network registry data gives 2,047. The differences at the bottom of the table are small, so the order may change with the next report.

### If you are planning GeoIP blocking

Take these figures into account too:

- **Blocking a few countries covers only some of the addresses.** China and Hong Kong together have 85 of the 502 addresses seen in an attack, about 17%. The United States has the most, 117, and most companies would find it hard to block because of cloud services and updates.
- **An attacker can change country.** All it takes is another server or a proxy, so use GeoIP together with the [AOF list](README.en.md), patches and MFA.
- **Allowing is easier than blocking.** For VPNs, admin panels and portals used only by your own people, allow the countries they really sign in from and block the rest.
- **Log first.** Check that the block would not catch customers, suppliers, travelling staff, cloud services and updates.
- **GeoIP databases make mistakes.** Update them regularly and keep a quick way to add an exception.

These are my recommendations based on the figures above. Limiting access by country is also in the [first step](#today).

## Today

1. **Take offline whatever you do not need over the holidays.** Admin panels for firewalls, VPNs, hypervisors, backup and cloud must not be publicly reachable. Limit access by country or IP address for systems that must stay reachable. ([CERT-EU][certeu], [FBI][fbi], [Australia][au], [Switzerland][ch-praznici])
2. **Patch systems that are reachable from the internet.** CERT-EU asks for this ideally within one day of a fix being released. The Swiss NCSC says critical vulnerabilities should be fixed immediately, or within 24 hours at the latest. If you cannot patch, restrict access or take the system offline. ([CERT-EU][certeu], [Switzerland][ch])
3. **Check IIS and Exchange first**, if you run them. The steps are [below](#check-these-two-systems-first).
4. **Decide who is on call and what they may do alone.** They should have authority in advance to install an urgent patch, isolate or shut down a system, revoke credentials and call for help. CISA asks for such actions to be approved and tested in advance. ([CERT-EU][certeu], [CISA][cisa])
5. **Remove default passwords and dormant accounts.** ([CERT-EU][certeu])
6. **Check that logs are really being collected:** sign-ins, admin actions, web servers and firewall. Microsoft warns that an empty hunting result means little if the logs are not collected. ([Microsoft][ms])
7. **Load the [AOF list](README.en.md) and only log matches at first.** If you suspect an attack is already under way, block right away, following [scenario 2](#scenario-2-you-suspect-you-are-under-attack). It is one of the quickest steps here, and the ways to import it are [below](#the-aof-list-where-it-all-started). Use it together with the other steps: Wiz and the UK NCSC warn that attackers rotate addresses through proxies, so blocking by IP alone has a limited effect. ([Wiz][wiz], [NCSC UK][uk])

### Check these two systems first

**IIS with ASP.NET on .NET Framework 3.5 or 4.6.2 to 4.8.1 (NemesIIS, CVE-2026-142748).** This vulnerability is being exploited.

1. If you suspect the server is already compromised, preserve evidence before restarting.
2. Install the .NET Framework update of 8 December and the out-of-band Windows update of 10 December. One does not replace the other.
3. Reboot the whole server, including every node behind a load balancer. Restarting only IIS or the application pool is not enough.
4. Rotate the ASP.NET machine keys, on all servers in a farm at the same time. The patch does not cancel a key the attacker already has.
5. Look for unknown ASPX files and unusual processes started by `w3wp.exe`.
6. Check for traces of the worm that spreads through this vulnerability: the file `iis.exe`, scheduled tasks `WinDefUpd` and `WinDefUpdBoot`, Defender exclusions you did not add, and internet scanning from the server. The patch does not remove a worm that is already there. ([Microsoft][ms-iis])

[Sophos][sophosioc], [Bitdefender][bitioc] and [Huntress][huntioc] have published addresses and files from NemesIIS attacks. They are not part of the AOF list, because no link to AI tools is stated for them, so search for them separately.

For Windows Server 2012 and 2012 R2, Qualys says they are affected and that no fix is listed. ([Qualys][qualys], [Unit 42][unit42], [Infrawatch][infrawatch])

**Exchange Server (CVE-2026-145693).** The attack uses a specially crafted email that a user opens in Outlook on the web. Microsoft's post, last changed on 10 December, says a permanent fix is not out yet. On Exchange SE, check that the Emergency Mitigation Service has applied the temporary protection. On servers without internet access, run the EOMT script. Exchange 2016 and 2019 are out of support and Microsoft describes them as permanently vulnerable. Exchange Online is not affected. ([Microsoft][exchange])

**Added to the CISA catalog on 30 and 31 December.** If you run any of these systems, check them now:

- **VMware vCenter (CVE-2026-149566).** Broadcom lists 8.0 U3n, 9.0.2.0400 and 9.1.2.0100 as the fixed versions. There is no workaround. ([Broadcom][vcenter])
- **Trellix HX (CVE-2026-13403, CVE-2026-107101 and CVE-2026-107105).** Trellix has released packages and hotfixes by version. ([Trellix][trellix])
- **HaloPSA (CVE-2026-160777).** CISA says an attacker can gain administrator access without signing in. ([CISA KEV][kev])

Check the rest against CISA's catalog of exploited vulnerabilities. In December it gained 73 entries, including Cisco ASA and FTD, Fortinet, F5 BIG-IP, VMware vCenter, Veeam, Drupal and Mitel MiCollab. ([CISA KEV][kev])

## This week

1. **Turn on MFA for every account reachable from the internet**, including service, guest and supplier accounts where possible. Use passkeys or security keys for administrators. ([Australia][au], [Microsoft][ms])
2. **List everything visible from the internet and who owns it.** Include partner portals, old services and integrations. ([NCSC UK][uk], [FBI][fbi])
3. **Find and replace exposed credentials** (passwords, keys and tokens). Search repositories, `.env` files, scripts, CI/CD and containers. Replace any password or key you find, because deleting it from the code is not enough. ([FBI][fbi], [Microsoft][ms], [Google][google])
4. **Review applications with access to your cloud.** Remove OAuth and other third-party apps you do not need. Alert on new keys, permissions and admin roles. ([Canada][ca], [FBI][fbi])
5. **Put EDR on servers**, starting with those exposed to the internet, and check that every agent is reporting. ([CERT-EU][certeu])
6. **Alert on changes in behavior (behavioral analysis):** a sudden rise in failed sign-ins, many errors followed by a successful request, and unusual outbound traffic from servers. ([Canada][ca], [Google][google], [Microsoft][ms])
7. **Rate-limit** by account, API token and session, not only by IP address. ([NCSC UK][uk])
8. **Hide detailed errors from visitors.** Keep stack traces, SQL errors and internal paths in internal logs. ([FBI][fbi], [Canada][ca])
9. **Test restoring from backup** and keep one copy offline. ([Australia][au], [Canada][ca], [Croatia][bughr])

## In January

1. **Separate public servers from the rest of the network.** Block unnecessary SMB, RDP, SSH, LDAP and database traffic from them to the inside, and limit their internet access to what they need. ([Australia][au], [Google][google])
2. **Replace permanent keys with short-lived ones** and give each service account only the rights it needs. ([FBI][fbi], [Google][google])
3. **Automate the first response**, such as revoking accounts and isolating machines. These actions should be approved in advance, narrow and reversible. ([Australia][au], [FBI][fbi])
4. **Arrange incident response help before you need it.** The Swiss NCSC says such providers are close to capacity. ([Switzerland][ch])
5. **Rehearse the plan** for an attack that takes only a few minutes, including working without computers. ([Switzerland][ch], [Australia][au])
6. **Set up decoys (honeypots)**, such as fake keys and accounts nobody should ever use. ([NCSC UK][uk], [Microsoft][ms])
7. **Limit your own AI tools.** A tool that reads email, tickets or invoices should not make payments or change records or settings without human approval. ([FBI][fbi], [CERT-EU][certeu])
8. **Fix low-severity findings too**, because these tools chain them into a serious attack. ([CERT-EU][certeu-artex])
9. **Agree terms with suppliers:** fast patching, MFA and incident notification. ([CERT-EU][certeu])

## What's next: my view of 2027

Up to this point the guide is about what to do now. This part is my own opinion on AI safety and on how organizations should adapt their strategy. Sources for the facts are at the [end of the guide](#sources).

### Who guarantees that AI is safe?

We all know that AI models have guardrails meant to keep them to safe actions. It is good that they exist, because they make abuse harder. The attacks of 2026 still show that we cannot rely on them.

ARTEX was released in July 2026 as a tool for authorized penetration testing. Its author withdrew it in October after reports of abuse, but copies stayed in circulation. Technically, a test and an attack are very similar work. What separates them is the consent of the system's owner, and ARTEX does not check for it. Its instructions tell the AI agents in advance that they are working on an authorized test.

Attackers did not need an uncensored model for this. The most common models on their servers are publicly available ones that rarely or never refuse a task when it is presented as a penetration test. Anyone who wants to can also plug in a model with its guardrails removed.

So this is what I think:

> **Guardrails are chosen by whoever controls the AI. When that is the attacker, we must not count on them.**

### What about drone swarms?

What guarantees that we will not be attacked tomorrow by a drone swarm run by an AI without guardrails? Nothing does, and parts of that scenario already exist.

Examples have already been published of a drone swarm used in combat and of a drone that, according to reports, chose its own target. The technology in those drones is different from the one in ARTEX. The question is the same: who sets the limit, and who answers when the AI crosses it?

International humanitarian law applies to such weapons too, but there is no dedicated binding treaty on autonomous weapons. In November, states agreed to work on rules for two more years, without deciding whether those rules will be binding. The EU AI Act does not apply to systems used exclusively for military, defence or national security purposes. Even a full ban would not be a guarantee, because an attacker does not have to obey the law.

An organization has little influence over any of that. It can decide what will stop an AI that refuses nothing.

### How to adapt the strategy

The attacker's AI will not refuse anything and will not get tired. So I would reduce the strategy for 2027 to three steps that help no matter which AI is attacking. The deadlines and the division of work below are my suggestion, so adapt them to your organization.

![Strategy for 2027 in three steps: reduce what AI can find, respond without waiting, and expect someone to get in](assets/dalje-en.svg)

An attack usually has four phases, and each step interrupts at least one of them. If the first step fails, the other two remain.

![Four phases of an attack and where you stop it. Searches: turn off what does not belong on the internet, step 1. Gets in: patching and MFA, step 1. Spreads: automatic isolation and separate networks, steps 2 and 3. Does damage: cut the session and use a separate backup, steps 2 and 3](assets/napad-en.svg)

#### Step 1: Reduce what AI can find

An AI searches everything that is publicly reachable, so every forgotten system is an opportunity for it. Ask the same question about every system:

![Does this system have to be on the internet? If nobody needs it, turn it off. If only our people need it, put it behind a VPN. If everyone needs it, keep it and guard it. A system without an owner gets a 7-day deadline and is then turned off](assets/korak1-en.svg)

1. List everything visible from the internet: domains, IP addresses, portals, APIs and cloud services. Scan your own addresses from outside and compare the result with the list.
2. For each system, write down its owner and the reason it is public.
3. Decide using the picture above. Admin panels, remote access and old portals go first.
4. Set a patch deadline for what stays: 24 hours for critical vulnerabilities and those already used in attacks, 14 days for the rest. If you cannot meet the deadline, take the system off the internet until it is patched.
5. Repeat the scan every week, because new services also appear unannounced.

| | |
|---|---|
| **Who leads** | The person responsible for the network or infrastructure, with the system owners |
| **Done when** | An outside scan finds nothing that is not on the list |
| **Common mistake** | The panel goes behind a VPN, but the VPN is left without patches and MFA. The VPN is publicly reachable too. |

#### Step 2: Respond without waiting

An AI can advance within minutes, and in that time a person often does not even get to read the alert. So the first response is approved in advance and runs automatically. A person then checks it and restores access if the alarm was false.

![Four signals and the automatic response. Account: many failed sign-ins and then a successful one, the account is locked. Server: a web server starts a shell or gets a new script file, it is cut off from the network. Key: used from an unknown network, it is revoked. Data: an account downloads far more than usual, the session is cut](assets/korak2-en.svg)

1. Check that the logs for these four signals really arrive. Without them the automation has nothing to respond to.
2. Run alerts only for two weeks. Write down every false alarm and adjust the threshold.
3. Turn on one response at a time, starting with accounts, because a lock is the easiest to undo.
4. Write down the exceptions. A system whose shutdown could endanger people or stop core work is not cut off automatically. The alarm goes straight to the person on duty.
5. Keep a backup administrator account that the automation cannot lock. Store it separately and set an alarm on every sign-in with it.
6. Practice restoring. The person on duty should know how to unlock a wrongly locked account within minutes.

| | |
|---|---|
| **Who leads** | The person responsible for security monitoring. System owners sign off on responses and exceptions. |
| **Done when** | A test account locks itself, at night and on weekends too |
| **Common mistake** | Everything is turned on at once. After the first big false alarm, someone switches off all of the automation. |

#### Step 3: Expect someone to get in

The goal is that an attacker who captures one server stays on it. So between parts of the network there are only the links that are needed, and everything else is closed.

![Separate networks. From the internet, public servers are reachable only on the needed ports. Public servers have one specific link to critical systems and must not open a connection to staff computers. Critical systems can write a backup but cannot delete it. Administrators use a separate computer and account](assets/korak3-en.svg)

1. Pick at most ten systems the organization cannot work without. Start with those.
2. Put public servers in a separate part of the network. Leave only the link they need to critical systems, and limit their internet access to the addresses they need.
3. Use a separate account and a separate computer for administration, one where nobody reads email.
4. Keep one backup offline. A production account must not have the right to delete backups.
5. Every three months, restore one critical system from backup and measure how long it takes. Compare that with how long the organization can manage without it.
6. Write down how you work for one day without power, internet or the building. That plan applies to a cyber attack, an outage and a physical attack, such as one by drone.

| | |
|---|---|
| **Who leads** | The person responsible for infrastructure, with the owners of critical systems |
| **Done when** | A tester you give access to a public server cannot reach an administrator account or a backup |
| **Common mistake** | There is a backup, but nobody has tried to restore it, or it is reachable with the same account as production. |

#### The first 90 days

If you suspect an attack is already under way, go to [scenario 2](#scenario-2-you-suspect-you-are-under-attack) first. The urgent measures under [Today](#today) do not wait for this plan.

![Plan for the first 90 days. Days 1 to 30: list, owners, turning off what is not needed and hiding admin panels. Days 31 to 60: four signals, two weeks of alerts, then automatic isolation and practice in restoring access. Days 61 to 90: separating public servers, an offline backup, restoring one system and a test attack from inside](assets/plan90-en.svg)

A small team does not have to do everything at once. If you have time for only three things, do these: take admin panels off the internet, turn on automatic account locking, and restore one system from backup.

To start 2027, ask yourselves one question:

> If an AI that refuses nothing attacks us tomorrow, what will stop it?

## The AOF list: where it all started

This guide grew out of the [AOF list](README.en.md), a free list of **18,560 IP addresses** linked to offensive AI tools. It is one file, needs no registration, and loads into the firewall you already have.

**What is in it.** The list combines several sources, among them the FBI, ONYPHE through offensive.agency, and Defensive Networks. Most addresses are servers with an exposed ARTEX, CyberStrikeAI, PentAGI or similar tool. For 502 addresses there is public information that they were seen in an attack. Honeypots, recognized CDN addresses and victim servers are left out.

**What it is for and how it helps:**

- **Looking back.** Compare the list with your old logs and see in a few minutes whether any of these addresses have already visited you.
- **Warning.** If a computer on your network connects to a listed address, you have a concrete lead to check.
- **Blocking.** Your firewall rejects these addresses before they reach your servers.
- **Context.** The CSV shows how old the data is and whether the address was seen in an attack, and for most addresses also the source.

**How to roll it out quickly.** The address for automatic download is:

```text
https://raw.githubusercontent.com/ramice/aof-list/main/lista/aof-lista-cista.txt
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
grep -wFf lista/aof-lista-cista.txt access.log
```

After importing, check that the device shows about 18,560 addresses. Some devices limit the number of addresses. This file has only addresses, without lines marked `#`, because not every device skips them. The same list with the date, expiry and sources at the top is [`aof-lista.txt`](lista/aof-lista.txt). When to log first and when to block right away is covered in the [scenarios](#two-scenarios-when-to-log-and-when-to-block-right-away). An address on the list is not proof of an attack, and the list is valid until 11 January 2027.

<details>
<summary><b>Import examples for Palo Alto, pfSense and OPNsense</b></summary>

The examples are based on vendor documentation and have not been tested on devices. Menu and option names differ by version. Back up your configuration before changing it, and try the example outside production first.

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

</details>

## Two scenarios: when to log and when to block right away

![With no sign of an attack, log first and then block. If you suspect an attack, block the whole list right away](assets/scenarij-en.svg)

### Scenario 1: you have time

There is no sign of an attack and you are adding the list in advance.

1. Check that the list does not contain your own addresses or those of your partners and the services you use.
2. Only log matches for a few days and see what a block would catch.
3. Then block in both directions and keep logging on.

### Scenario 2: you suspect you are under attack

> [!IMPORTANT]
> Here you do not have time for a few days of logging. I recommend blocking every address on the list right away, in both directions. This may stop or slow the attack, but there is no guarantee. An attacker can also come from an address that is not on the list, and can rotate addresses through proxies ([Wiz][wiz], [NCSC UK][uk]).

**Example, invented.** A company has an ERP portal that is reachable from the internet. It is Friday evening, and the person on call sees hundreds of errors in the portal log, then a successful request from an unknown address. Right after that, the portal server starts sending unusual traffic to the internet.

1. **Block.** On the firewall, WAF or other system, block all communication in both directions with the addresses on the [AOF list](lista/aof-lista-cista.txt). There is no time for testing. Also cut connections that are already open, because a new rule may not end them. ([pfSense][pfstates])
2. **Isolate the portal.** Take it off the internet and separate the server from the rest of the network. Preserve logs and other evidence, but do not delay isolation because of that. ([FBI][fbi])
3. **Revoke access and examine the server.** Replace the passwords and keys the attacker could have reached, including those the portal uses for its database. Look for web shells, new accounts and scheduled tasks. ([FBI][fbi], [Canada][ca])
4. **Report the incident**, even if it looks small. Contacts are [below](#where-to-report). ([CERT-EU][certeu])

Blocking does not replace the other steps. If it breaks something you need, make an exception for that address alone and keep the rest of the list blocked.

## Where to report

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
| Latvia | cert@cert.lv, 24/7 +371 67085888 | [CERT.LV](https://cert.lv/uploads/par-mums/RFC_2350_CERT-LV_21072025.pdf) |
| Lithuania | [form](https://www.nksc.lt/pranesti.html), phone 1843 | [NKSC](https://www.nksc.lt/kontaktai.html) |
| Luxembourg | info@circl.lu, +352 247 88444 | [CIRCL](https://www.circl.lu/report/) |
| Malta | csirtmalta@gov.mt, +356 2568 9830, emergency +356 9993 8085 | [CSIRTMalta, Trusted Introducer directory](https://www.trusted-introducer.org/directory/teams/csirtmalta-mt.html) |
| Montenegro | kontakt@cirt.me, +382 20 247 863 | [CIRT.ME, Trusted Introducer directory](https://www.trusted-introducer.org/directory/teams/cirtme.html) |
| Netherlands | [incident report page](https://www.ncsc.nl/cyberincidenten-melden-bij-het-ncsc), 24/7 | [NCSC-NL](https://www.ncsc.nl/contact) |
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

## Sources

<details>
<summary>Show the list of sources</summary>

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
| [CISA KEV catalog][kev] | version of 31 Dec 2026 |
| [CISA: defending against AOF tools][cisa] | 1 Dec 2026 |
| [Broadcom on vCenter][vcenter] | not stated |
| [Trellix on HX appliances][trellix] | 14 Dec 2026, updated 16 Dec |
| [stopartex.com: list of attacks][stopartex] | 31 Dec 2026 |
| [CSA on the joint statement by ENISA, the CSIRTs Network and Europol][csa] | statement of 18 Dec 2026 |
| [Microsoft on ARTEX][ms] | 25 Nov 2026, modified 15 Dec |
| [Microsoft on Exchange][exchange] | modified 10 Dec 2026 |
| [Google and Mandiant][google] | 30 Oct 2026 |
| [Wiz Research][wiz] | 23 Nov 2026 |
| [Fortinet][fortinet], further reading | 22 Dec 2026 |
| [Infrawatch on the NemesIIS campaign][infrawatch] | 11 Dec 2026 |
| [Qualys on NemesIIS][qualys] | 9 Dec 2026, modified 16 Dec |
| [Unit 42 on NemesIIS][unit42] | modified 17 Dec 2026 |
| [Microsoft on NemesIIS and the worm][ms-iis] | 11 Dec 2026, updated 15 Dec |
| [Singapore, CSA and police: warning about AI attacks][sg], for further reading | 27 Dec 2026 |
| [Help Net Security on Cairn][helpnet] | 12 Nov 2026 |
| [Elastic on ARTEX: permissions and limits][elastic] | 13 Nov 2026 |
| [Diplo on the autonomous weapons talks][ccw] | November 2026 |
| [EU AI Act, Article 2][aiact] | not stated |

The recommendations are paraphrased and shortened. Open the source for the exact text. The organizations named here have not approved or endorsed this guide.

</details>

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

[elastic]: https://www.elastic.co/jp/security-labs/threat-command/agentic-offensive-frameworks-detection-artex
[ccw]: https://www.diplomacy.edu/updates/ccw-review-conference-autonomous-weapons-mandate/
[aiact]: https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2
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
[vcenter]: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937
[trellix]: https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/
[cisa]: https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d
[csa]: https://labs.cloudsecurityalliance.org/research/csa-research-note-enisa-csirts-europol-joint-statement-20261/
[stopartex]: https://stopartex.com/attacks
[sapo]: https://tek.sapo.pt/noticias/computadores/artigos/portugal-ja-registou-40-incidentes-de-seguranca-ligados-a-ferramenta-de-ataques-autonomos-com-ia/
[ltn]: https://ai.ltn.com.tw/article/breakingnews/5671744
[sophosioc]: https://github.com/sophoslabs/IoCs/blob/master/NemesIIS_IOCs_Dec2026.csv
[bitioc]: https://github.com/bitdefender/malware-ioc/blob/master/2026_12-nemesiis-iocs.csv
[huntioc]: https://github.com/huntresslabs/threat-intel/blob/main/2026/2026-12/20261210_IoC_NemesIIS.csv
[helpnet]: https://www.helpnetsecurity.com/2026/11/12/cairn-autonomous-ai-cyberattacks/
[ch-praznici]: https://www.bacs.admin.ch/en/26-bedrohung-festtage-en
[bughr]: https://www.bug.hr/sigurnost/ai-agenti-napadaju-kriticne-ciljeve-u-hrvatskoj-ncsc-hr-preporucuje-zurne-mjere-65281
[cnw]: https://github.com/enisaeu/CNW/blob/main/advisories/2026/CNW-2026-08_AI-frameworks.md
[pan]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/formatting-guidelines-for-an-external-dynamic-list/ip-address-list
[forti]: https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/891236
[pfsense]: https://docs.netgate.com/pfsense/en/latest/firewall/aliases-types.html
[opnsense]: https://docs.opnsense.org/manual/aliases.html
[pan-cfg]: https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/configure-the-firewall-to-access-an-external-dynamic-list
[pan-rule]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists/enforce-policy-on-an-external-dynamic-list
[pan-limit]: https://docs.paloaltonetworks.com/network-security/security-policy/administration/objects/external-dynamic-lists
[pfstates]: https://docs.netgate.com/pfsense/en/latest/troubleshooting/firewall.html
