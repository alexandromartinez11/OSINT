# OSINT - these are some tools that I use during investigation, reconn, etc... 

## Table of Contents

- [News](#news)
- [IPs and Domains](#ips-and-domains)
- [Internet-Wide Scanners](#internet-wide-scanners)
- [Malware & Vulns](#malware--vulns)
- [Threat Intel & IOCs](#threat-intel--iocs)
- [Email & Phishing](#email--phishing)
- [Usernames & People](#usernames--people)
- [Images & Geolocation](#images--geolocation)
- [Transport Tracking](#transport-tracking)
- [Business & Corporate Records](#business--corporate-records)
- [Search & Archives](#search--archives)
- [Analysis Utilities](#analysis-utilities)
- [Frameworks & Learning](#frameworks--learning)

## News

- [BleepingComputer | Cybersecurity, Technology News and Support](https://www.bleepingcomputer.com/) - Breaking security news, malware coverage, and tech support forums.
- [Dark Reading](https://www.darkreading.com/) - Enterprise security news and analysis.
- [Krebs on Security](https://krebsonsecurity.com/) - Investigative cybercrime reporting by Brian Krebs.
- [Risky Business](https://risky.biz/) - Weekly infosec podcast and news.
- [Full Disclosure Mailing List](https://seclists.org/fulldisclosure/) - Open mailing list for vulnerability disclosures and discussion.
- [Risky Business Newsletters](https://risky.biz/newsletters/) - Daily and weekly security news digests.
- [SecurityWeek](https://www.securityweek.com/) - Cybersecurity news, trends, and industry coverage.
- [The Hacker News](https://thehackernews.com/) - Fast-moving news on breaches, vulns, and threat actors.
- [The Record by Recorded Future](https://therecord.media/) - Cyber policy and threat news with a geopolitical angle.

## IPs and Domains

- [MX Lookup Tool - Check your DNS MX Records online - MxToolbox](https://mxtoolbox.com/MXLookup.aspx) - Look up mail server records and test email configuration.
- [AbuseIPDB - IP address abuse reports - Making the Internet safer, one IP at a time](https://www.abuseipdb.com/) - Community-reported malicious IP database.
- [checkip.amazonaws.com](https://checkip.amazonaws.com/) - Instantly shows your public IP address.
- [Dig web interface - online dns lookup tool](https://www.digwebinterface.com/) - Run dig-style DNS queries from the browser.
- [DomainTools](https://www.domaintools.com/) - WHOIS history and domain intelligence.
- [Hurricane Electric BGP Toolkit](https://bgp.he.net/) - Look up ASNs, prefixes, and BGP routing info.
- [Reverse IP lookup for 64.70.56.99 - SecurityTrails](https://securitytrails.com/list/ip/64.70.56.99) - Domains hosted on a given IP, plus DNS history.
- [Scamalytics](https://scamalytics.com/) - IP fraud risk scoring and proxy/VPN detection.
- [URL and website scanner - urlscan.io](https://urlscan.io/) - Scan a URL and see its requests, screenshots, and behavior.
- [IP and Domain Reputation Center || Cisco Talos Intelligence Group - Comprehensive Threat Intelligence](https://talosintelligence.com/reputation_center) - Cisco's IP and domain reputation lookups.
- [ICANN Lookup (WHOIS/RDAP)](https://lookup.icann.org/) - Official domain registration data lookup.
- [crt.sh - Certificate Transparency Search](https://crt.sh/) - Find SSL/TLS certificates and discover subdomains.
- [DNSdumpster](https://dnsdumpster.com/) - Passive DNS recon and subdomain mapping.
- [ViewDNS.info](https://viewdns.info/) - Collection of DNS, WHOIS, and reverse lookup tools.
- [IPinfo](https://ipinfo.io/) - IP geolocation, ASN, and ownership details.
- [BuiltWith - Website Technology Lookup](https://builtwith.com/) - Identify the tech stack behind any website.

## Internet-Wide Scanners

- [Shodan](https://www.shodan.io/) - Search engine for internet-connected devices and open services.
- [Censys Search](https://search.censys.io/) - Search hosts and certificates exposed on the internet.
- [GreyNoise Visualizer](https://viz.greynoise.io/) - Tells you if an IP is mass-scanning or just internet background noise.
- [PublicWWW - Source Code Search Engine](https://publicwww.com/) - Search websites by HTML, JS, and CSS source.

## Malware & Vulns

- [Automated Malware Analysis - Joe Sandbox Cloud Basic](https://www.joesandbox.com/) - Detonate files and URLs in a sandbox for behavior reports.
- [CVE - CVE](https://www.cve.org/) - Official CVE program and ID records.
- [CVE security vulnerability database](https://www.cvedetails.com/) - Searchable CVE database with scores and affected products.
- [Malpedia (Fraunhofer FKIE)](https://malpedia.caad.fkie.fraunhofer.de/) - Reference library of malware families and actors.
- [Vulnerability Database - Veracode](https://sca.analysiscenter.veracode.com/vulnerability-database/search) - Open source library vulnerability lookup.
- [VirusTotal - Home](https://www.virustotal.com/) - Scan files, URLs, domains, and IPs against many AV engines.
- [OpenSSF Scorecard - Security health metrics for Open Source](https://securityscorecards.dev/) - Security health scores for open source projects.
- [Default Passwords from Open Sez Me!](https://open-sez.me/) - Default credentials for routers and devices.
- [Hybrid Analysis](https://www.hybrid-analysis.com/) - Free malware sandbox with detailed reports.
- [ANY.RUN Interactive Sandbox](https://any.run/) - Live, interactive malware analysis in the browser.
- [MalwareBazaar (abuse.ch)](https://bazaar.abuse.ch/) - Database of malware samples and hashes.
- [NIST National Vulnerability Database](https://nvd.nist.gov/) - U.S. government CVE database with CVSS scores.
- [Exploit-DB](https://www.exploit-db.com/) - Archive of public exploits and proof-of-concepts.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CVEs confirmed as actively exploited in the wild.

## Threat Intel & IOCs

- [MITRE ATT&CK](https://attack.mitre.org/) - Knowledge base of adversary tactics and techniques.
- [AlienVault OTX](https://otx.alienvault.com/) - Community threat feeds and indicator sharing.
- [URLhaus (abuse.ch)](https://urlhaus.abuse.ch/) - Database of malware distribution URLs.
- [ThreatFox (abuse.ch)](https://threatfox.abuse.ch/) - Shared indicators of compromise (IOCs).
- [Pulsedive](https://pulsedive.com/) - Threat intel search and IOC enrichment.

## Email & Phishing

- [Have I Been Pwned](https://haveibeenpwned.com/) - Check if an email appeared in known data breaches.
- [EmailRep](https://emailrep.io/) - Email reputation and risk scoring.
- [Hunter.io - Email Finder](https://hunter.io/) - Find email addresses and patterns for a domain.
- [Google Admin Toolbox - Message Header Analyzer](https://toolbox.googleapps.com/apps/messageheader/) - Parse email headers and trace delivery hops.
- [PhishTank](https://phishtank.org/) - Community-verified phishing URL database.
- [OpenPhish](https://openphish.com/) - Real-time phishing URL feed.

## Usernames & People

- [WhatsMyName Web](https://whatsmyname.app/) - Check a username across hundreds of sites.
- [Sherlock (GitHub)](https://github.com/sherlock-project/sherlock) - CLI tool to hunt usernames across social networks.
- [Epieos](https://epieos.com/) - Find accounts linked to an email or phone number.
- [Social Searcher](https://www.social-searcher.com/) - Search public social media posts across platforms.
- [X Advanced Search](https://x.com/search-advanced) - Filtered search for posts by user, date, and keyword.

## Images & Geolocation

- [TinEye Reverse Image Search](https://tineye.com/) - Find where an image appears online.
- [Google Lens](https://lens.google.com/) - Identify objects, text, and places in images.
- [Yandex Images](https://yandex.com/images/) - Reverse image search, strong at faces and landmarks.
- [Google Earth](https://earth.google.com/) - Satellite imagery with historical views.
- [Mapillary](https://www.mapillary.com/) - Crowdsourced street-level photos.
- [SunCalc](https://www.suncalc.org/) - Sun position and shadow angles for verifying photo time and place.
- [WiGLE - Wireless Network Mapping](https://wigle.net/) - Crowdsourced map of Wi-Fi networks and cell towers.

## Transport Tracking

- [Flightradar24](https://www.flightradar24.com/) - Live and historical flight tracking.
- [ADS-B Exchange](https://globe.adsbexchange.com/) - Unfiltered flight tracking, including some blocked aircraft.
- [MarineTraffic](https://www.marinetraffic.com/) - Live ship positions and vessel details.

## Business & Corporate Records

- [OpenCorporates](https://opencorporates.com/) - Largest open database of company registrations.
- [SEC EDGAR Full-Text Search](https://www.sec.gov/edgar/search/) - Search U.S. public company filings.

## Search & Archives

- [Wayback Machine](https://web.archive.org/) - Archived snapshots of websites over time.
- [archive.today](https://archive.ph/) - On-demand page snapshots that bypass some paywalls.
- [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database) - Curated Google dorks for finding exposed data.
- [grep.app - Code Search](https://grep.app/) - Fast search across public GitHub code.

## Analysis Utilities

- [CyberChef](https://gchq.github.io/CyberChef/) - Browser-based tool to decode, decrypt, and transform data.

## Frameworks & Learning

- [OSINT Framework](https://osintframework.com/) - Categorized tree of free OSINT tools and resources.
- [Bellingcat Online Investigations Toolkit](https://bellingcat.gitbook.io/toolkit) - Bellingcat's curated tools for open-source investigations.
- [IntelTechniques Tools](https://inteltechniques.com/tools/) - Michael Bazzell's search tools and OSINT
