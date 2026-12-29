---
layout: post
title: "ARTEX: What It Is, Who Is Using It, and How to Hunt for It"
date: 2026-12-28
categories: [detection-engineering]
tags: [artex, cti, threat-hunting, detection-engineering, financial-sector]
description: "A defender's walkthrough of ARTEX: how it works, the malware seen next to it, the actors using it, and what to hunt for."
---

If you work anywhere near a bank or a fintech, somebody has probably asked you about ARTEX by now. There is a lot of reporting on it, and some of it contradicts the rest (we will get to that). I wanted one page that covers what the tool is, who is using it, and what a defender can do about it on a Monday morning.

A quick warning before we start: this is a long one. If you only care about hunting, skip to [the defense section](#how-to-hunt-for-it). I won't judge. The story is also still moving, so everything here is as of 28 December 2026.

## So what is ARTEX?

ARTEX is a penetration testing framework that lets AI agents do the hands-on work. You give it a target and a goal, and it plans the steps, runs the tools, reads the output, and decides what to try next.

It showed up on GitHub on [26 July 2026](https://censys.com/blog/artex-agentic-asbestos/) under an open-source license, and [CrowdStrike](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) says it was developed in China. The [FBI](https://www.ic3.gov/csa/2026/261113.pdf) dates malicious use to at least August, so it took attackers about a month (if that) to pick it up.

On 8 October the author said the project was going closed-source, and the FBI says the repository became unavailable the same day. By then it hardly mattered. Forks and mirrors are still around, and so is a commercial version called ARTEX Pro. According to [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), that one comes from ThreatBook, a China-based security company that claimed ownership of ARTEX in November.

One thing to get straight, because I keep seeing it mixed up: ARTEX is not a malware family. There is no "ARTEX sample" that lands on a victim's laptop. It runs on the attacker's server and reaches out to you from there, which changes how you hunt for it. MITRE sees it the same way. When it added ARTEX to ATT&CK on 22 December, it filed it [as a tool](https://attack.mitre.org/software/S9069/), not as malware.

## Taking it apart

[Censys](https://censys.com/blog/artex-agentic-asbestos/) and [Sophos](https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign) have the best public detail on the internals. The main pieces are:

- **The planner.** Takes the operator's goal and breaks it into small jobs, which ARTEX calls "intents".
- **The workers.** Agents that pick up intents, run tools, and write back what they found.
- **The graphs.** ARTEX keeps one map of the assets it knows about and another of what it has explored. That is how it remembers that the forgotten staging server from an hour ago might be useful now.
- **The console.** A web interface, on port 8787 by default, with a PostgreSQL database behind it. The backend is written in Go.
- **The model.** ARTEX doesn't ship with one. Operators plug in whatever they like, and the FBI says attackers have mostly used DeepSeek's Flash models.

The tools it runs are boring: Nmap, curl, wget, Python HTTP clients, a headless browser. That should be a bit of a relief. You already know how to detect most of this stuff. What you may not be ready for is how much of it arrives at once. Sophos found one operator running up to 16 tasks in parallel.

It also gets things wrong. In that same campaign, ARTEX marked every goal as met in 114 of 124 tasks, but it was grading its own homework, and Sophos caught at least one finding that was false.

### Somebody backdoored the hacking tool

This is my favorite part of the whole story. After the original repository vanished, copycat Docker images appeared with a backdoor in the login code. Anyone who knew the trick could send a command through the login form and have it run as root, before the password was even checked. That is root inside the ARTEX container, not on the whole server, but the container also holds the database password and the AI API keys.

[BadByte](https://badbyte.io/artex-backdoor-docker-image/) found at least 62 consoles running the backdoored build in early November. If your red team pulled an ARTEX image from Docker Hub to "just have a look", go and check which one. The bad images were `tomicdd/artex` and `congdonglinux/artex`. Docker removed both on 5 November, but cached copies still work.

## The malware that comes with it

ARTEX gets attackers in. To stay in, they bring regular malware.

| Malware | Seen with | What we know |
|---|---|---|
| WISP | Storm-3358 | A remote access trojan (RAT) that Microsoft describes as open source. Microsoft published its C2 addresses but says little else about it. |
| vshell | Storm-3358 | Another RAT that Microsoft describes as open source. |
| AdaptixC2 | Storm-3358, and the server Sophos found | An open-source C2 framework. Sophos found a Go-based backdoor staged as `msdtc.exe`, the name of a real Windows service. |
| BLOODALCHEMY | Vapor Panda | A backdoor from the espionage side. Not tied to the bank attacks. |
| Pressgang, Graphode, Cobalt Strike | Vapor Panda | Reported by [CrowdStrike](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/) in December. Pressgang is a Linux implant, and Graphode is a Windows backdoor that uses OneDrive for C2. Cobalt Strike was staged but not seen deployed. |

According to [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/), Storm-3358 got in through flaws in internet-facing systems, such as anonymous file upload and server-side request forgery (SSRF). The ARTEX agents then fetched the RATs with netcat and curl, and the group used them for persistence and lateral movement.

I have not reversed any of these samples, so treat this section as a summary of vendor reporting. If you want to start somewhere, this is the hash Sophos published for the fake `msdtc.exe`. Search for the hash rather than the name, because on victims' machines the file had a random one:

```
527b66e91b4b7d382fadffc6127e07b0c0543ef1c2d18ac0f16dfde9da8934d5
```

You may also see posts about an ARTEX version with ransomware built in. That traces back to a [forum ad](https://pasqualepillitteri.it/en/news/37040/artex-ransomware-dark-web-forum-listing) in late November with no sample and no proof. People lie on crime forums. I would wait.

## Who is using it?

Lots of people, which is the problem with a free tool. "We were hit by ARTEX" tells you about as much as "we were hit by Nmap".

### The ones after money

**Storm-3358** is Microsoft's name for a group based in Cambodia. It has been going after financial organizations since October, mostly in Southeast Asia, plus a smaller number of large financial firms elsewhere.

**The South Korea attacker** has no name. [CrowdStrike](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) says with moderate confidence that this is someone financially motivated, and probably a Chinese speaker. They left their own working directories open to the internet, including Claude Code session logs where they asked where stolen Korean data usually gets sold. (Opsec is hard, apparently.)

**TAG-217** is what [Recorded Future](https://www.recordedfuture.com/blog/tag-217-artex-south-korean-banks) calls the activity it links to those same Korean attacks. It could well be the same actor, but Recorded Future doesn't say so outright, so I won't either.

**The Seoul crew** is the only group here that has been arrested. [Seoul police](https://zdnet.co.kr/view/?no=20261027074733) say seven people broke into more than 90 South Korean organizations, and that about 60 of those fell in some 40 days after the leader, a former penetration tester, started pairing ARTEX with an AI coding agent. They allegedly demanded 360 million won from 38 victims. One paid, and it paid 300,000 won. Police [haven't tied them](https://dailysecurityreview.com/cyber-security/seoul-police-identify-7-suspects-in-artex-ai-assisted-hacking-spree/) to the bank attacks.

**Crafty Falcon** is the one I would worry about most. [CERT-In](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0058) describes unauthorized transfers and drained crypto wallets at Indian financial firms. Of all the actors here, it is the only one publicly tied to serious money leaving the building. (South Korea's regulator has also [counted](https://www.khan.co.kr/article/202611051415001) about 1 billion won in thefts, without naming a culprit.) CERT-In doesn't state a motive (I think we can guess), and it lists ARTEX as one of four AI tools found, so we can't say ARTEX moved the money.

**Inception** is an extortion group that surfaced in November, with ties to The Com (a loose network of cybercrime groups). Unit 42 [linked it to ARTEX](https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/) in December with moderate to high confidence. It says some of the stolen data was likely taken with the tool, but it can't tell whether Inception ran ARTEX itself or worked with somebody who did.

**A would-be crypto thief** pointed ARTEX at 292 crypto payment domains with orders to drain them, according to [Check Point](https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/). Some agents came back saying they had found a way to cash out. They had hallucinated it, and the wallet stayed at zero.

### The ones after secrets

**Vapor Panda** is a China-linked espionage group. [CrowdStrike](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/) counted about 290 organizations targeted in almost 60 countries by December. Targeted, not breached. The [October report](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/) confirmed deeper activity at nine.

**Storm-0940** is another China-aligned group. [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) blames it for the ConnectWise supply chain compromise and says it was there to steal data.

**O-UNC-103** is [Okta's](https://www.okta.com/blog/threat-intelligence/state-aligned-artex-operator-targets-chipmakers-and-newsmakers/) label for a cluster that likely aligns with Chinese state interests. It goes after chipmakers and media.

Microsoft has also [named](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) Salt Typhoon, Crystal Typhoon, Onyx Sleet, and Pearl Sleet as ARTEX users, without much detail. In [Microsoft's naming system](https://learn.microsoft.com/en-us/defender-xdr/microsoft-threat-actor-naming), Typhoon means China and Sleet means North Korea, so this isn't only a China story.

### The one nobody can place

Sophos found an attacker's server with 103 named targets on it, about 80% of them in financial services. Some were definitely broken into, though Sophos gives no verified total. It also won't say who did it. It could be a spy, a criminal building up access to sell, or somebody doing very unauthorized research.

### Then December happened

The targets got a lot bigger.

**US government agencies.** In a New York Times report on 4 December ([summary](https://thenextweb.com/news/artex-hackers-china-cia-fbi-breaches-nyt)), US officials said ARTEX was used to get into systems used by the CIA and the FBI, and that China-linked hackers were most likely behind it. That is officials talking to reporters, not a public attribution.

Five days later, a Chinese-speaking actor put working web shells on 81 US government servers in under 13 hours. The way in was NemesIIS, an ASP.NET flaw that Microsoft had patched only the day before. [Infrawatch](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) found the actor's own logs, and it is almost certain the tool was ARTEX or a fork of it.

It may not all be spies, though. [SOCRadar](https://cyberscoop.com/exposed-servers-artex-ai-agents-target-us-government-defense-suppliers/) studied five exposed servers used to go after US government organizations and defense suppliers. Most of that activity ran on ARTEX, and SOCRadar found no evidence of a state directing it.

**Big US banks.** In mid-December, The Wall Street Journal reported ([summary](https://thenextweb.com/news/ai-cyberattacks-us-banks-china-state-actors-wsj)) that several of the largest US banks think state-backed hackers are behind many of the AI attacks on them, often using ARTEX, and mostly to gather intelligence. The sources are anonymous, so I would treat that as a strong hint and not as proof.

**Stolen customer data.** On 23 December, [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/) described an ARTEX server holding thousands of stolen records, including passports, bank statements, and know-your-customer (KYC) documents. Microsoft thinks they came from financial institutions in Western countries. One task summary described pulling about 19 million records (records, not people) out of a production database in nine minutes.

### How sure is everybody?

Not every claim above rests on the same amount of evidence. Here are the big ones, with how sure the source is:

| Claim | Who says so | How sure, and why |
|---|---|---|
| ARTEX, or a fork of it, was used on the 81 US government servers | [Infrawatch](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) | Almost certain. The attacker's logs use ARTEX's own terms, and its folder and script names match. |
| State-backed hackers are behind many of the AI attacks on big US banks | The banks, in The Wall Street Journal ([summary](https://thenextweb.com/news/ai-cyberattacks-us-banks-china-state-actors-wsj)) | High probability. These are internal assessments, described by anonymous sources. |
| Inception's attacks are linked to ARTEX | Unit 42, in [CyberScoop](https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/) | Moderate to high. It can't say whether Inception ran the tool itself. |
| The Korean bank attacker is after money and probably speaks Chinese | [CrowdStrike](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) | Moderate. It points to Chinese-language prompts, and to ARTEX being made in China. |
| ARTEX was used on four Korean banks | South Korea's Financial Security Institute, in [News1](https://www.fnnews.com/news/202610050601202252) | No level given. The same attack IP showed up at all four, and servers in the attacks had the ARTEX console name. |
| China-linked hackers used ARTEX to get into systems used by the CIA and the FBI | US officials, in The New York Times ([summary](https://thenextweb.com/news/artex-hackers-china-cia-fbi-breaches-nyt)) | They say ARTEX was used, and that China is most likely behind it. The agencies haven't confirmed the China part. |
| ARTEX was used against the UK's Department for Work and Pensions | Government insiders, in The Times, via [Fast Company](https://fastcompany.com/91655107/artex-cybersecurity-explained) | Only suspected. The prime minister said AI was used, but didn't name a tool. |

> Finding ARTEX in your logs tells you how you were attacked, not who did it. In this post alone, the people using it are linked to China, North Korea, Cambodia, and South Korea.
{: .callout .assessment}

## The timeline

| When | What happened |
|---|---|
| 26 July | ARTEX is published on GitHub |
| August | Earliest malicious use, according to the FBI |
| Late September | South Korean financial firms start getting hit |
| 8 October | The author announces the project is going closed-source |
| 9 October to 11 November | The campaign Sophos found is active |
| 14 October | South Korea's regulator counts [16 breached firms and about 100,000 leaked records](https://www.koreatimes.co.kr/business/banking-finance/20261014/ai-driven-cyberattacks-hit-16-financial-firms-expose-100000-records) |
| 16 October | ConnectWise discloses the compromise that Microsoft later pins on Storm-0940 |
| 17 October | Vapor Panda's campaign begins |
| 26 October | Seoul police announce seven suspects in a separate ARTEX case |
| 4 November | CERT-In names Crafty Falcon |
| 5 November | South Korea's count reaches [37 firms and about 473,000 records](https://www.khan.co.kr/article/202611051415001) |
| 6 November | Microsoft reports on Storm-3358 |
| 13 November | The FBI publishes its FLASH alert |
| 30 November | [CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) publishes its own alert on ARTEX and similar tools |
| 4 December | US officials link ARTEX to breaches of CIA and FBI systems, according to The New York Times |
| 9 to 10 December | Web shells land on 81 US government servers |
| 15 December | Unit 42 links ARTEX to Inception, and CISA adds a Sigma rule to its alert |
| 23 December | Microsoft describes stolen bank data on an ARTEX server |

Be careful with the Korean numbers. You will see 67,000 people, 68,000 people, 100,000 records, and 473,000 records depending on where you look, and records are not people. The last one is the newest official count I found, and it covers the whole hacking wave. ARTEX hasn't been shown to be behind all of it.

The strongest public evidence covers four banks. South Korea's Financial Security Institute found the same attack IP at KB Kookmin, Shinhan, Hana, and Busan, and servers tied to those attacks showed the same ARTEX console name, according to [News1](https://www.fnnews.com/news/202610050601202252). One of its officials also [said](https://biz.heraldcorp.com/article/10892497) that server logs in the Shinhan case pointed to ARTEX. [ZDNet Korea](https://zdnet.co.kr/view/?no=20261004170058) cautioned at the time that no official investigation had confirmed that.

## Why banks and fintechs?

None of the reports I used answers this in full. So most of this part is my opinion, and you are welcome to disagree.

The obvious answer is money. If you break into a manufacturer, you still have to find a way to get paid. If you break into a payment company, the payment system is right there. In India, attackers reportedly used the victims' own payment APIs to send it.

The second reason is information. If the Wall Street Journal's sources are right, many of the attackers hitting the biggest US banks want intelligence more than cash. Customer data is worth stealing on its own, too. The export Microsoft described had names, home addresses, account numbers, and identity-check results in it.

The third is the edges. The Korean attackers didn't walk through the front door of core banking. They reportedly got into a loan inquiry service for brokers and a mobile work system for employees. Financial firms have piles of these: partner portals, broker tools, old APIs, that one staging site from 2019. An AI agent doesn't get bored checking all of them.

The fourth is cost. Going after a hundred companies used to take a team. CrowdStrike's assessment is that AI tooling helped a single actor pull off several intrusions in a short time. Check Point put the AI bill for that whole failed crypto operation at $145 to $300. When trying is that cheap, you can aim at the richest targets and accept that most attempts will fail.

## How to hunt for it

ARTEX runs on the attacker's side, so stop looking for ARTEX on your endpoints and start looking for what it leaves behind.

### 1. Temp files with odd names

This is one of the more specific clues we have. [Sophos](https://www.sophos.com/en-us/blog/artex-attackers-apply-agentic-ai) saw temporary files named like `i12345_b2.ps1` (the letter i, a job number, an underscore, a short purpose) and others starting with `artx`, especially in `C:\Windows\Temp`. [Huntress](https://www.huntress.com/blog/detecting-artex-intrusions) found `artx` scripts in `C:\Users\Public` as well. [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/) has also seen names that start with `zz` and a job number, like `zz11965_probe`. Commands may also contain markers such as `MARKER123` or `ARTX123`.

Here is a Sigma rule to get you started:

```yaml
title: Possible ARTEX Agent Temporary File
id: ba967944-7fd4-4893-a1b4-57d345aadaf0
status: experimental
description: >
    Detects files in common Windows staging folders whose names match patterns
    reported for the ARTEX agentic offensive framework.
references:
    - https://www.sophos.com/en-us/blog/artex-attackers-apply-agentic-ai
    - https://www.huntress.com/blog/detecting-artex-intrusions
    - https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/
    - https://github.com/cisagov/Detection_Rules/tree/HEAD/Sigma_Rules/2026/ARTEX
date: 2026-12-28
tags:
    - attack.execution
    - attack.t1059
logsource:
    category: file_event
    product: windows
detection:
    selection_folder:
        TargetFilename|contains:
            - '\Windows\Temp\'
            - '\Users\Public\'
            - '\ProgramData\'
            - '\AppData\Local\Temp\'
    selection_name:
        - TargetFilename|contains: '\artx'
        - TargetFilename|re|i: '\\i[0-9]{2,}[a-z0-9]*_[a-z0-9_-]+\.[a-z0-9]{2,4}$'
        - TargetFilename|re|i: '\\zz[0-9]{3,}'
    filter_common_names:
        TargetFilename|contains:
            - '\i386_'
            - '\i586_'
            - '\i686_'
            - '\i18n_'
            - '\i915_'
    condition: selection_folder and selection_name and not filter_common_names
falsepositives:
    - Software that names temporary files with the letter i and a number
    - Authorized penetration tests that use ARTEX
level: medium
```

The patterns have been checked against sample file names, but the rule hasn't been run against real ARTEX activity. Try it on your own logs before you let it wake anybody up. Attackers can also rename files, so a quiet rule doesn't mean you are clean.

CISA has [a Sigma rule of its own](https://github.com/cisagov/Detection_Rules/tree/HEAD/Sigma_Rules/2026/ARTEX) now. It is mostly a long list of hashes, addresses, and strings, so the two work well side by side.

### 2. Your database doing things databases shouldn't

If you do one hunt from this post, make it this one. In the Sophos campaign, SQL injection plus an overprivileged database account led to command execution. [Huntress](https://www.huntress.com/blog/detecting-artex-intrusions) saw something similar on 27 November: an incident it assessed as ARTEX-related began with SQL Server launching `cmd.exe` as SYSTEM. Look for:

- `xp_cmdshell` being enabled or called
- `sqlservr.exe` starting `cmd.exe` or PowerShell
- SQL Server Agent jobs nobody recognizes, especially failed ones with names like `zz201_136494`
- An application's service account checking whether it has admin rights
- New MySQL user-defined functions
- Queries running through linked servers you forgot existed
- A database server making outbound connections it has never made before

This catches plenty of attackers who have never touched an AI tool, too.

### 3. Your web server running commands

Web shells are how somebody kept a door open on those 81 US government servers. On one hacked IIS server, [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) saw ARTEX run `cmd /c echo artex-7421` about a second after the exploit, just to check that it worked. (Yes, it signed its own name.) Look for:

- `w3wp.exe`, the IIS worker process, starting `cmd.exe`, PowerShell, or `whoami.exe`
- `w3wp.exe` starting `vbc.exe`, the Visual Basic compiler. Normal ASP.NET sites can do this too, so check the web logs before you panic
- `.aspx`, `.jsp`, or `.php` files in your web folders that nobody deployed, including hidden ones
- `artex` followed by a number in any command line

### 4. One source trying everything

A normal scanner runs its list and leaves. An agent reads your error message, changes something, and tries again. Look for a single source or session throwing several kinds of attack at one app within minutes, with small changes after each failure.

Speed alone doesn't prove AI, because ordinary scanners are fast too.

User agents are worth one quick search. [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) has seen `artex-enrich/` and `norma/`, and the [FBI](https://www.ic3.gov/PSA/2026/PSA261205) says to look for the word `artex` there and in file names. Don't count on it, though. Microsoft points out that an agent can change those whenever it wants.

### 5. Servers talking to AI services

The FBI suggests watching for unexpected calls to AI APIs such as `api.deepseek.com` or `api.anthropic.com`. Please don't block these and call it a day. Half your developers are probably using them. A production database server calling one is a different conversation.

Keep in mind that in the Sophos and CrowdStrike cases, the AI traffic came from the attacker's own servers. You may never see it.

### 6. Changes around payments

For the fintech people: line up changes to beneficiaries, approvers, and payment records with the transactions that follow. CERT-In [warns](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0062) about attackers editing records and approval relationships, then letting the legitimate process send the money. Every single step can look authorized. (If that page won't load for you, [this article](https://bfsi.eletsonline.com/cert-in-payment-workflow-advisory/) covers it.)

### The ATT&CK version

If your team tracks its detections in MITRE ATT&CK, this is how the post lines up. MITRE lists [84 techniques and sub-techniques](https://attack.mitre.org/software/S9069/) for ARTEX, taken from everyone who has used it, so don't read that page as one group's playbook. These are the ones this post helps you find or fix:

| Tactic | Technique | ID | Where in this post |
|---|---|---|---|
| Reconnaissance | Active Scanning: Vulnerability Scanning | T1595.002 | Hunt 4 |
| Reconnaissance | Active Scanning: Wordlist Scanning | T1595.003 | Hunt 4 |
| Initial Access | Exploit Public-Facing Application | T1190 | Hunts 2 to 4, NemesIIS patch |
| Execution | Command and Scripting Interpreter: PowerShell | T1059.001 | Hunts 1 to 3 |
| Execution | Command and Scripting Interpreter: Windows Command Shell | T1059.003 | Hunts 2 and 3 |
| Persistence | Server Software Component: Web Shell | T1505.003 | Hunt 3, NemesIIS patch |
| Credential Access | Unsecured Credentials: Credentials In Files | T1552.001 | Fix 3 |
| Collection | Data from Information Repositories: Databases | T1213.006 | Hunt 2 |
| Command and Control | Ingress Tool Transfer | T1105 | Hunt 1 |
| Impact | Data Manipulation: Stored Data Manipulation | T1565.001 | Hunt 6 |
| Impact | Financial Theft | T1657 | Hunt 6 |
{: .attack}

The last two aren't on MITRE's ARTEX page. I added them because they fit what CERT-In describes: somebody edits the payment records, and then the money goes out.

### Indicators, and a typo to watch for

Most of these are the addresses Microsoft linked to Storm-3358. The last three come from the Sophos and CrowdStrike reports.

| Type | Indicator | Context |
|---|---|---|
| IP | `199.19.95[.]66` | WISP C2, Storm-3358 (Microsoft) |
| IP | `199.19.95[.]67` | WISP C2, Storm-3358 (Microsoft) |
| IP | `199.19.95[.]68` | WISP C2, Storm-3358 (Microsoft) |
| IP | `91.92.240[.]238` | ARTEX server, Storm-3358 (Microsoft) |
| IP | `85.11.168[.]45` | ARTEX server, Storm-3358 (Microsoft) |
| IP | `178.16.54[.]129` | ARTEX server, Storm-3358 (Microsoft) |
| IP | `31.77.229[.]35` | ARTEX server, Storm-3358 (Microsoft) |
| IP | `85.11.167[.]52` | C2, Storm-3358 (Microsoft) |
| IP | `85.202.161[.]25` | Main ARTEX server in the campaign Sophos found |
| IP | `45.249.89[.]172` | Second server in the same campaign, also used for AdaptixC2 (Sophos) |
| IP | `38.244.50[.]120` | ARTEX server likely behind the Korean attacks (CrowdStrike) |
{: .ioc}

If you copied Microsoft's Sentinel query, look at it again. The query has `178.15.54[.]129`, while Microsoft's own table and the FBI alert both have `178.16.54[.]129`. It looks like a typo, and as written the query would miss that server.

IPs also get old quickly, so use these to search your past logs before you think about blocking. And if you pull indicators from the FBI alert, note that some belong to the ConnectWise compromise and have nothing to do with the bank attacks.

## What to fix first

One thing can't wait for a list. If you run IIS, install both of Microsoft's December fixes: the one for NemesIIS (CVE-2026-142748), which hits ASP.NET, and the one for a second IIS flaw (CVE-2026-105519), released two days later. Then reboot, because restarting IIS isn't enough. [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) saw ARTEX in many of the NemesIIS attacks. If a server might have been hit, replace its ASP.NET machine keys too, because the patches won't lock out somebody who already stole them.

For everything else, if I had to pick, in this order:

1. **Find your forgotten stuff.** Old subdomains, staging sites, retired APIs, partner portals. Turn off what you don't need.
2. **Take admin rights away from application database accounts.** Disable `xp_cmdshell` while you are in there.
3. **Rotate leaked secrets, then clean up Git.** In that order. Deleting a key from your history does nothing if the key still works.
4. **Restrict what your servers can fetch.** Allow-list outbound requests and block internal address ranges, which takes most of the fun out of SSRF.
5. **Protect the approval process.** Changing who approves payments should need a second person.
6. **Automate containment.** The [FBI](https://www.ic3.gov/PSA/2026/PSA261205) recommends letting core steps, like revoking credentials and isolating systems, run automatically, with staff reviewing afterward.

Microsoft has one more idea that I really like, called "fake wins". You plant decoys that convince the agent it has already succeeded, so it stops. In [Microsoft's own tests](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), fake wins combined with other decoys cut the attack traffic reaching real systems. Tracebit tried stranger bait, planting [retro video games](https://cyberscoop.com/tracebit-research-retro-video-games-distract-ai-hacking-agents/) in a mock cloud environment. The AI agents went after about 21% fewer objectives and took nearly three times as long. I haven't found anyone independent who has tested fake wins, so if you try it, please write it up.

## What we still don't know

- How many organizations have been breached with ARTEX. Most public numbers count targets.
- Whether TAG-217 and CrowdStrike's unnamed attacker are the same.
- Who ran the campaign Sophos found.
- How much was stolen in India. Reuters ([reprint](https://1027wbow.com/2026/11/05/india-flags-chinese-linked-ai-tools-in-hacking-campaign-against-financial-firms/)) reported about $2 million taken from two Mumbai lenders, but CERT-In hasn't said whether that was Crafty Falcon.
- Whether ARTEX was used against the UK's Department for Work and Pensions. The prime minister has [called that attack AI-enabled](https://www.irishnews.com/news/uk/cyber-attack-on-dwp-was-ai-enabled-burnham-says-GGZZ5UCMIVIGDGL3AQ3ELKUX2Q/), but the ARTEX [claim](https://fastcompany.com/91655107/artex-cybersecurity-explained) comes from unnamed insiders.

## Wrapping up

If ARTEX disappeared tomorrow, something else would take its place. CERT-In already lists three other tools like it. The good news is that the way in is still SQL injection, leaked secrets, missing patches, and servers nobody remembers. We know how to fix those. We just have less time to do it than we used to.

If you have seen ARTEX in your environment, or you think I got something wrong, please tell me. I would much rather fix this post than leave a mistake in it.
