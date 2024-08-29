

<img width="879" alt="image" src="https://github.com/user-attachments/assets/53141366-a180-42a6-9860-5296f6187f26">

Imagine your company’s digital assets, represented at the center of this visual, surrounded by a robust array of security tools like firewalls, SIEM/SOAR, anti-malware, and more. These tools are essential for protecting your assets, but there's a critical component that enhances their effectiveness: the ability to see your assets from the perspective of the threat actors.

This is where Cyber Threat Intelligence (CTI) becomes invaluable.

**Why CTI Is Important:**

* Understanding the Adversary's Perspective: Security tools and protocols are only as strong as the knowledge behind them. Threat actors are constantly evolving, finding new ways to bypass traditional defenses. CTI allows your organization to understand how these actors operate, what they target, and the methods they use. By "seeing your assets as threat actors do," your company can anticipate and counteract potential attacks before they happen.
* Proactive Defense: While firewalls, anti-malware, and other defenses focus on blocking known threats, CTI provides insights into emerging threats and attack vectors that are still unknown to your security systems. This proactive approach helps in fortifying defenses against future attacks, reducing the risk of breaches.
* Informed Decision-Making: With CTI, your Security Operation Center (SOC) can make more informed decisions on how to allocate resources and prioritize threats. By understanding the strategies of attackers, your team can focus on the most critical vulnerabilities and apply appropriate countermeasures.
* Enhanced Coordination: CTI bridges the gap between different security tools and processes. It enables your SOC to coordinate efforts more effectively, ensuring that all components of your security architecture work together harmoniously. This holistic approach strengthens your overall security posture.
Customer Assurance:

For sales professionals, the ability to explain CTI’s value is a powerful tool. Customers are increasingly concerned about advanced threats that traditional security measures might not detect. By highlighting CTI’s role in providing a comprehensive view of potential threats, you can offer clients a compelling reason to invest in your CTI platform, knowing it adds a critical layer of protection.

# Cyber Kill Chain from a CTI Perspective

<img width="484" alt="image" src="https://github.com/user-attachments/assets/094cb3a7-07fe-448b-b716-aec456aeca11">

The Cyber Kill Chain is a model that outlines the stages of a cyberattack, providing insight into the methods and objectives of threat actors. From a Cyber Threat Intelligence (CTI) perspective, understanding the kill chain is crucial for identifying and disrupting these attacks at various stages. The key stages are:

* **Reconnaissance:** Threat actors gather information about their target. CTI involves monitoring for signs of reconnaissance activities like abnormal DNS requests.

* **Intrusion:** Attackers exploit vulnerabilities to gain initial access. CTI can identify intrusion attempts through indicators like brute force attacks or activity from blacklisted geolocations.

* **Exploitation:** After gaining access, attackers exploit the system to achieve their objectives. CTI detects exploitation by tracking failed privilege escalations or unusual account activities.

* **Privilege Escalation:** Attackers attempt to gain higher-level access. CTI tools monitor for failed privilege escalations and other suspicious activities.

* **Lateral Movement:** Once inside, attackers move laterally to access critical systems. CTI helps identify lateral movement by observing patterns such as dormant accounts being reactivated.

* **Obfuscation (Anti-Forensics):** Attackers hide their tracks. CTI can detect obfuscation techniques by analyzing unexpected changes in system behavior.

* **Denial of Service:** Attackers may disrupt services as part of the attack. CTI can anticipate and prevent DoS attacks through early detection.

* **Exfiltration:** Finally, attackers steal data. CTI is crucial for detecting data exfiltration attempts by monitoring unusual data flows.

Understanding the Cyber Kill Chain allows organizations to anticipate threat actors’ next moves and respond proactively, leveraging CTI to disrupt attacks at multiple stages.

## The Unified Kill Chain

![image](https://github.com/user-attachments/assets/65dd0fee-1722-46b9-bdcd-6be56f421976) Image Credit: [Wikipedia](https://en.m.wikipedia.org/wiki/File:The_Unified_Kill_Chain.png) 

From a cyber threat intelligence (CTI) perspective, understanding each phase of this lifecycle is crucial for identifying, analyzing, and responding to threats.

**Initial Foothold (Compromised System):**

* Reconnaissance: Attackers gather intelligence about the target, identifying vulnerabilities to exploit.
* Weaponization & Delivery: Developing and delivering malware or exploiting vulnerabilities to gain access.
* Exploitation & Installation: Compromising a system to establish a foothold, often using techniques like phishing or exploiting unpatched software.

**Network Propagation (Internal Network):**

* Lateral Movement: Once inside, attackers move laterally across the network, exploiting additional systems, often aiming to escalate privileges and access more sensitive areas.
* Credential Access: Attackers harvest credentials to gain further access and expand control within the network.
* Discovery: Identifying valuable assets and information within the network.

**Action on Objectives (Critical Asset Access):**

* Execution & Exfiltration: Attackers achieve their ultimate objectives, such as data theft, system manipulation, or disruption. They often exfiltrate sensitive data and cover their tracks.
* Collection & Exfiltration: Collecting and transferring data out of the network, possibly to sell or use for further attacks.
Objectives: The final goal of the attack, whether it's financial gain, espionage, or sabotage.

**CTI Perspective:**
* Threat Hunting: Understanding each phase helps threat hunters proactively identify signs of an attack at any stage, even before attackers achieve their objectives.

* Incident Response: CTI provides insights into the attacker's tactics, techniques, and procedures (TTPs), helping incident responders to effectively mitigate and recover from breaches.

* Threat Intelligence Sharing: Analyzing patterns across multiple attacks allows CTI teams to develop and share indicators of compromise (IOCs), helping other organizations defend against similar threats.
This lifecycle approach allows CTI professionals to anticipate attackers' next moves, providing critical intelligence for preventing and mitigating cyber threats.

# Active Scanning vs Passive Scanning

<img width="728" alt="image" src="https://github.com/user-attachments/assets/4bf70bb9-0c71-49ac-a9b5-5ae22d0bdc6c">


**Understanding Passive and Active Scanning**

Passive scanning is a technique used to gather information about a target without directly interacting with it. This method involves observing the target’s digital footprint on the internet without sending any requests that might alert the target to your presence. For example, one might monitor public databases, DNS records, or other online resources that provide insight into a target's infrastructure without leaving any trace.

In contrast, active scanning involves direct interaction with the target's systems. This could include sending requests to servers, probing for open ports, or testing for vulnerabilities. While active scanning is effective in identifying specific security weaknesses, it carries the risk of alerting the target that they are being investigated.

* **The Importance of Passive Scanning**
Although active scanning can be a powerful tool, the majority of threat intelligence relies on passive scanning. This approach allows for discreet monitoring and intelligence gathering, much like how threat actors operate.

* **Starting with a Simple Domain Name**
The intelligence-gathering process can begin with something as simple as a domain name. Threat actors don’t start their reconnaissance by requesting a list of all company assets in a neatly organized Excel sheet. Instead, they start with just a domain name. From that single piece of information, they can uncover the entire digital footprint of a company.

* **Uncovering Digital Footprints**
Using only a domain name, one can perform asset discovery through passive scanning methods. By tapping into resources like VirusTotal, PassiveTotal, web search engines, and internet-wide scanners, it’s possible to map out a company's online presence.

The gathered information can be cross-referenced with various databases, including IP and domain WHOIS data, vulnerability databases, and more, to assess the security posture and exposure of these assets. Passive vulnerability scanners and misconfiguration scanners are used to identify potential weaknesses without actively engaging with the company’s systems.

The collected data is then processed through various tools and engines to provide a comprehensive view of the potential threats facing the organization. This allows for the identification of security gaps, tracking of threat actors’ movements, and anticipation of their next steps.

# Understanding the Threat Intelligence Lifecycle
Threat Intelligence is a critical component of cybersecurity that involves gathering, analyzing, and applying information about potential and existing threats to enhance an organization's security posture. The threat intelligence lifecycle is a continuous process, consisting of several key phases that ensure the intelligence is relevant, accurate, and actionable. Let's walk through each phase of this lifecycle:

![image](https://github.com/user-attachments/assets/1fbcdf22-307a-47f5-9203-112c75bba3bf)


* **Planning & Feedback:** The process begins with defining the objectives and scope of the intelligence effort. This includes understanding what threats are most relevant to the organization and what information needs to be collected.
Feedback from previous detection efforts and customer input is crucial in refining these objectives. By incorporating feedback, future intelligence collection can be tailored to address specific vulnerabilities or areas of concern.

* **Collection:** During this phase, high-quality data is gathered from various sources, such as open-source intelligence (OSINT), internal logs, threat feeds, and more. The data collected feeds into AI and machine learning models, enhancing their ability to identify and predict potential threats.

* **Structure & Enrichment:** Raw data collected during the previous phase is parsed, normalized, and enriched. This step involves organizing the data so that it can be easily analyzed and understood. AI and ML technologies play a significant role here by extracting relevant information, detecting anomalies, and enriching the data with contextual insights.

* **Analysis:** Analysts examine the structured data to identify patterns, trends, and potential threats. The goal is to prioritize threats based on their severity and relevance to the organization. This phase often involves scoring threats to determine their potential impact, enabling organizations to focus on the most pressing issues.

* **Disseminate & Deploy:** The insights gained from the analysis are shared with relevant stakeholders, such as security teams or decision-makers. This step involves personalizing the intelligence to match the organization's specific threat profile. The intelligence is then deployed in the form of alerts, reports, or automated responses, helping to reduce the time to detection and enabling a quicker response to threats.

* **Planning & Feedback (again):** The cycle ends where it began, with planning and feedback. Insights gained from the deployment phase are used to refine the objectives for the next intelligence cycle, ensuring that the process continually improves.

# External Recon and Enumeration
Enumeration is a crucial phase in cybersecurity, especially during penetration testing and ethical hacking. It involves systematically extracting information about a target system, network, or application. The goal is to gather as much detail as possible about the target's environment to identify potential vulnerabilities that can be exploited.

In simple terms, think of enumeration as digging deeper into the information you’ve already gathered during the initial stages of an assessment, like reconnaissance. While reconnaissance is about finding out basic details (like who owns a domain or what IP addresses are in use), enumeration goes further to uncover specifics like:

* Usernames
* Shared resources (like shared folders or printers)
* Network services running on open ports
* Details about operating systems and software versions
* User privileges and group memberships

This information is critical because it gives an attacker or ethical hacker a clearer picture of the target system's structure, potential weak points, and attack vectors.

### **WHOIS Lookup** 
They are online services that provide access to WHOIS databases. These databases contain registration information about domain names and IP addresses. Here's a breakdown of what these services are and why they are used:

**What is WHOIS?**
WHOIS is a protocol and database used for querying information about domain names, IP addresses, and autonomous system numbers (ASNs). When someone registers a domain name, they must provide certain information, such as the domain owner's name, contact information, and technical details. This information is stored in a WHOIS database and can be accessed by anyone using WHOIS lookup services.

**What are https://www.whois.com/ and https://who.is/?**
They are websites that offer free WHOIS lookup services. These platforms allow users to enter a domain name or IP address and retrieve detailed registration information from the WHOIS database. They provide a user-friendly interface for conducting WHOIS queries, making it easy for anyone, regardless of technical expertise, to access domain registration details.

**Why are they Used?**
* Domain Ownership Verification: These services allow users to verify who owns a particular domain name. This is useful for businesses or individuals who want to check the legitimacy of a website or when considering purchasing a domain.

* Contact Information: WHOIS lookups provide contact details for the domain registrant, which can be helpful for resolving domain-related issues, reporting abuse, or negotiating domain purchases.

* Domain Registration Details: The services show key information about the domain, including the registrar, registration and expiration dates, and nameservers. This information can be critical for managing domain renewals and transfers.

* Cybersecurity and Investigations: Security professionals and investigators use WHOIS lookups to gather information about suspicious domains. By analyzing the registration details, they can identify patterns, detect potential fraud, or trace the origins of a cyber attack.

* Competitive Analysis: Businesses may use WHOIS services to gather information on competitors' domain registrations, helping them understand competitor strategies or identify potential acquisition opportunities.

* Historical Data: Some WHOIS services provide historical data showing how a domain's registration details have changed over time. This can be useful for tracking a domain's ownership history.

## Asset Discovery

When tasked with identifying everything that belongs to a company, the objective is to determine the full extent of the company’s assets. This includes identifying not only the primary company's assets but also those of any subsidiary companies. Here’s how you can approach this phase:

* **Identify Acquisitions:** Start by discovering any acquisitions or subsidiaries of the main company. This will expand the scope to include all companies under the main company's ownership.

* **Find ASN (Autonomous System Numbers):** For each company, identify their ASN, if applicable. This will reveal the IP address ranges owned by the company.

* **Conduct Reverse WHOIS Lookups:** Perform reverse WHOIS searches to uncover other related entries, such as organizational names and domains associated with the initial company. This process can be repeated recursively to discover additional related assets.

* **Utilize Tools Like Shodan and SSL Filters:** Leverage tools such as Shodan with organization filters and SSL certificate searches to identify other assets. The SSL search technique can also be applied recursively to uncover further connections.

This systematic approach will help you comprehensively map out all assets linked to the company, ensuring nothing is overlooked.

## Acquisitions

To begin, it’s important to identify which other companies are owned by the main company. One way to do this is by visiting [Crunchbase](https://www.crunchbase.com/), searching for the main company, and then checking the "Acquisitions" section. This will list all the companies acquired by the main company.

Another option is to visit the main company's Wikipedia page and look for information on their acquisitions.

Once you've identified all the companies under the main company's ownership, the next step is to determine how to find their assets.

## ASNs

An Autonomous System Number (ASN) is a unique identifier assigned to an Autonomous System (AS) by the Internet Assigned Numbers Authority (IANA). An AS is composed of blocks of IP addresses that follow a specific policy for connecting to external networks. A single organization manages these systems, although they may include several operators.

Identifying whether a company has an assigned ASN is valuable because it helps in discovering the company's IP ranges. These IP ranges can then be used to perform vulnerability assessments on all hosts within the scope and to search for domains associated with these IPs.

You can search for ASNs by company name, IP address, or domain on [BGP.he.net](https://bgp.he.net/). Depending on the company's region, additional resources such as [AFRINIC - Africa](https://www.afrinic.net/), [Arin - North America](https://www.arin.net/about/welcome/region/), [APNIC - Asia](https://www.apnic.net/), [LACNIC - Latin America](https://www.lacnic.net/), and [RIPE NCC - Europe](https://www.ripe.net/) might also be helpful for gathering more data. However, the most relevant information, including IP ranges and WHOIS details, is usually available through the first link.

Additionally, [BBOT's](https://github.com/blacklanternsecurity/bbot) subdomain enumeration automatically collects and summarizes ASNs at the conclusion of the scan.

A simplified explanation of why this information is important for reconnaissance (recon) in cybersecurity:

**Start of Authority (SOA) Records:**

* What It Is: The SOA record provides important administrative information about a domain, such as the primary DNS server (mname) and the contact email (rname).
* Why It's Important: This information helps attackers identify who is responsible for the domain's management, which could be useful for targeted attacks or social engineering.

**Nameservers:**

* What They Are: Nameservers are responsible for translating domain names into IP addresses.
* Why They're Important: Knowing the nameservers gives insight into the infrastructure of a company’s domain, helping attackers understand how traffic is routed and identifying potential points of vulnerability.

**Mail Exchangers (MX Records):**

* What They Are: MX records specify the mail servers responsible for receiving email on behalf of a domain.
* Why They're Important: Attackers can use this information to target email servers, which are often weak points in a network's security, especially for phishing or spam campaigns.

**TXT Records:**

* What They Are: TXT records contain various types of text-based data, such as domain verification details and Sender Policy Framework (SPF) records that help prevent email spoofing.
* Why They're Important: These records can reveal valuable information about how a company verifies its domains or manages email security, which can be exploited in attacks like spoofing or impersonation.

**A Records:**

* What They Are: A record maps a domain name to its corresponding IP addresses.
* Why They're Important: Identifying IP addresses associated with a domain allows attackers to locate the servers hosting the domain, which could then be targeted for attacks or scanned for vulnerabilities.

This data provides attackers with a comprehensive understanding of how a company's online infrastructure is set up, enabling them to identify weak points, target specific systems, and plan more effective attacks.

You can also discover an organization's IP ranges by using [ASN Lookup](http://asnlookup.com/), which offers a free API. Additionally, you can find the IP address and ASN associated with a domain by using [IPv4info](http://ipv4info.com/).

## Reverse DNS

Once you've identified all the IP ranges associated with the domains, you can perform reverse DNS lookups on those IPs to discover additional domains within the scope. It’s recommended to use either the victim's DNS server or a well-known DNS server (such as 1.1.1.1 or 8.8.8.8) for this purpose. Keep in mind that for reverse DNS to work, the administrator must manually enable the PTR record.

You can also use an online tool like [PTRArchive](http://ptrarchive.com/) to obtain this information.

## Reverse WHOIS (Loop)

A WHOIS record contains valuable information such as the organization's name, address, email address, and phone number. What’s even more useful is that you can uncover additional assets related to the company by performing reverse WHOIS lookups using any of these details (e.g., finding other WHOIS records where the same email address appears).

You can use the following online tools for reverse WHOIS lookups:

* [ViewDNS](https://viewdns.info/reversewhois/)
* [DomainEye](https://domaineye.com/reverse-whois)
* [ReverseWHOIS.io](https://www.reversewhois.io/)
* [Whoxy](https://www.whoxy.com/)
* [DomainTools Reverse WHOIS](http://reversewhois.domaintools.com/)
* [WHOISXMLAPI Reverse WHOIS Search](https://drs.whoisxmlapi.com/reverse-whois-search)
* [DomainIQ](https://www.domainiq.com/)

To automate this task, you can use DomLink, which requires a Whoxy API key. Additionally, you can perform automated reverse WHOIS discovery with Amass using the command: 

> amass intel -d tesla.com -whois.

Remember, each time you discover a new domain, you can use this technique to uncover even more domain names.

Trackers

When you find the same tracker ID on two different websites, it's likely that both sites are managed by the same team. For instance, seeing the same Google Analytics ID or Adsense ID across multiple pages can indicate common ownership or management.

Several websites and tools allow you to search for these trackers and more:

* * [Udon](https://github.com/dhn/udon)
* * [BuiltWith](https://builtwith.com/)
* * [Sitesleuth](https://www.sitesleuth.io/)
* * [PublicWWW](https://publicwww.com/)

<img width="1192" alt="image" src="https://github.com/user-attachments/assets/c486603b-1927-4fe0-aa4a-c5fa8cd1f3b8">

The results displayed in the screenshot from PublicWWW are showing the outcome of a search for a specific Google Analytics ID (UA-24230777). 

Here’s what the results mean:

* Google Analytics ID (UA-24230777):

This ID is used by Google Analytics to track user activity on websites. Each website with this ID installed will send tracking data to the same Google Analytics account.

* Web Pages Listed:

The list of URLs (websites) shown in the results are the sites that have this particular Google Analytics ID (UA-24230777) embedded in their source code.

This suggests that these websites are all being tracked by the same Google Analytics account, which likely indicates they are managed by the same entity or organization.

* Snippet Column:

The "Snippets" column shows the specific code snippet where this Google Analytics ID was found in the source code of the websites.
The presence of this ID in the code indicates where and how the tracking is implemented on each site.

* Significance:

If you were investigating a particular organization, finding multiple sites with the same Google Analytics ID could reveal a broader network of websites managed by that organization, even if the sites themselves appear unrelated.
This can help in asset discovery, competitive analysis, or understanding the digital footprint of an organization.

* * [Spy0nWeb](https://spyonweb.com/)

## Favicon

Did you know that you can uncover related domains and subdomains connected to your target by examining the hash of their favicon icon? In simple terms, "favihash" allows us to discover domains that share the same favicon hash as our target.

Additionally, you can use the favicon hash to search for specific technologies, as detailed in this blog post. This means that if you know the hash of the favicon associated with a vulnerable version of web technology, you can search for it on Shodan and potentially find other sites that are similarly vulnerable.

For more, please read: https://medium.com/@Asm0d3us/weaponizing-favicon-ico-for-bugbounties-osint-and-what-not-ace3c214e139 

## Copyright/Unique String

Look for unique text strings within web pages that might be consistently used across different websites managed by the same organization. A common example is the copyright notice. Once you've identified such a string, you can search for it using Google, other search engines, or even Shodan to find related websites.

> http.html:"Copyright string"

## CRT Time

It's common practice to schedule a cron job to renew all domain certificates on a server. As a result, even if the Certificate Authority (CA) doesn’t specify the exact time the certificate was issued in the validity period, you can still identify domains belonging to the same company by examining the certificate transparency logs.

For more, please read: https://swarm.ptsecurity.com/discovering-domains-via-a-time-correlation-attack/

## DMARC Information

You can use a web such as https://dmarc.live/info/google.com or a tool such as https://github.com/Tedixx/dmarc-subdomains to find domains and subdomains sharing the same dmarc information.

## Passive Takeover

The process involves using passive DNS data to identify these vulnerable records, then spinning up cloud instances with matching IPs to hijack the domain. The technique is relatively straightforward but requires financial resources for cloud instances and access to passive DNS data. This approach is often opportunistic, targeting random domains rather than specific ones.

For more, please read: https://kmsec.uk/blog/passive-takeover/

## Other Techniques

If you know the organization that owns the IP space, you can search for it on Shodan using the query: > org:"Tesla, Inc.". This will help you find hosts associated with the organization and potentially uncover unexpected domains listed in their TLS certificates.

Alternatively, you can access the TLS certificate of the main website to obtain the organization name and then search for that name within the TLS certificates of all web pages known by Shodan using the filter > ssl:"Tesla Motors". Tools like sslsearch can also assist in this process.

<img width="1163" alt="image" src="https://github.com/user-attachments/assets/d61f6c36-1d1b-4bf3-8546-74977c242d90">

These Shodan results provide an overview of Tesla’s online presence and security landscape:

* Countries: The highest number of IP addresses associated with Tesla are in India, followed by the United States, Brazil, the United Kingdom, and Canada.
* Ports: The most common open ports are 80 (HTTP), 443 (HTTPS), and 7547 (used for remote management).
* Organizations: The majority of IPs are associated with Amazon.com, Inc. and other hosting services like Incapsula and Fly.io.
* Vulnerabilities: The report highlights some potential vulnerabilities, such as FREAK, Logjam, and others, that could be present on Tesla-related systems.

This report can help identify where Tesla’s digital assets are located, what services are exposed, and what potential risks they might face.

<img width="1156" alt="image" src="https://github.com/user-attachments/assets/3e588019-ef88-4ece-af5e-09d73936a819">

This Shodan report provides insights into Tesla's online assets using the TLS certificate filter "Tesla Motors":

* Total Results: There are 4,531 results found.
* Countries: The majority of these assets are located in the United States (1,514), followed by India (327), Germany (253), Japan (227), and the United Kingdom (179).
* Ports: Most assets are accessible via port 443 (HTTPS), with a small number using port 2083 (cPanel).
* Organizations: Many assets are hosted by Akamai Technologies, Inc., and Amazon.com, Inc.
* Vulnerabilities: No specific vulnerability information is available for these assets.

This data helps identify where Tesla's SSL-enabled digital assets are located and which organizations are hosting them.

> **[Search Query Examples for Shodan](https://www.shodan.io/search/examples)**

The following tools can also help us find domains and subdomains related to a given domain. The quickest way to gather a large number of subdomains is by searching through external sources. The most commonly used tools for this purpose are listed below (for optimal results, configure the API keys):

* [BBOT](https://github.com/blacklanternsecurity/bbot)
* [Amass](https://github.com/owasp-amass/amass)
* [Subfinder](https://github.com/projectdiscovery/subfinder)
* [Findomain](https://github.com/Findomain/Findomain)
* [OneForAll](https://github.com/shmilylty/OneForAll/tree/master/docs/en-us)
* [Assetfinder](https://github.com/tomnomnom/assetfinder)
* [Sudomy](https://github.com/Screetsec/Sudomy)
* [Vita](https://github.com/junnlikestea/vita)
* [theHarvester](https://github.com/laramies/theHarvester)
* [SubDomainizer](https://github.com/nsonaniya2010/SubDomainizer)
* [Subscraper](https://github.com/Cillian-Collins/subscraper)
* [Censys-Subdomain-Finder](https://github.com/christophetd/censys-subdomain-finder)

Some other useful tools for asset discovery:

* [crt.sh](crt.sh) - Certificate Search
* [Gau](https://github.com/lc/gau) - Fetch known URLs from AlienVault's Open Threat Exchange, the Wayback Machine, and Common Crawl.
* [RapidDNS](https://rapiddns.io/) - A DNS query tool that makes querying subdomains or sites of the same IP easy!
* [Masscan](https://github.com/robertdavidgraham/masscan) - TCP port scanner that spews SYN packets asynchronously, scanning the entire Internet in under 5 minutes.
* [Brutespray](https://github.com/x90skysn3k/brutespray) - Bruteforcing from various scanner output - Automatically attempts default creds on found services.
* [DNS Checker](https://dnschecker.org/all-tools.php) - All Online Tools by DNS Checker

## Public Buckets
Public buckets refer to cloud storage buckets that are mistakenly or intentionally left accessible to the public, allowing anyone to view, download, or even modify the contents. These buckets are often hosted on platforms like Amazon S3, Google Cloud Storage, or Azure Blob Storage. Misconfigured public buckets can expose sensitive information, leading to data breaches.

* [GrayhatWarfare](https://buckets.grayhatwarfare.com/): This tool provides a searchable database of publicly accessible buckets, helping users discover exposed data.

* [OpenBuckets](https://www.openbuckets.io/): This tool allows for searching and monitoring of public cloud storage buckets, alerting users to potential data leaks.

Using these tools, security professionals can identify and mitigate risks associated with public buckets, ensuring sensitive data is properly secured.

## Email Discovery
With the domains and subdomains within your scope, you have everything needed to start searching for company emails. Below are some of the most effective APIs and tools for finding corporate email addresses:

* [theHarvester](https://github.com/laramies/theHarvester)
* [Hunter.io](https://hunter.io/) 
* [Snov.io](https://app.snov.io/) 
* [Minelead.io](https://minelead.io/) 

These tools help you efficiently gather email addresses associated with the domains you've identified.

## Credential Leaks
With the domains, subdomains, and emails you’ve gathered, you can begin searching for any credentials that may have been leaked in the past associated with those emails. Here are two useful tools:

* [Leak Lookup](https://leak-lookup.com/)
* [DeHashed](https://www.dehashed.com/)

These platforms help you check whether any of the email addresses tied to your target have been compromised in previous data breaches.

## GitHub Leaks
Credentials and APIs can sometimes be exposed in public repositories belonging to a company or its employees on GitHub. To detect such leaks, you can use the tool [Leakos](https://github.com/carlospolop/Leakos) to download all the public repositories of an organization and its developers, then automatically run [Gitleaks](https://github.com/zricethezav/gitleaks) over them.

Leakos can also be used to scan all the text in provided URLs with Gitleaks, as websites might occasionally contain exposed secrets as well.

## Paste Leaks
At times, attackers or even employees might post company-related content on paste sites. While this content may or may not contain sensitive information, it’s valuable to search for it. You can use the tool [Pastos](https://github.com/carlospolop/Pastos) to simultaneously search across more than 80 paste sites for potential leaks.

## Google Dorks
Google dorks, though an old technique, remain a powerful tool for uncovering exposed information that shouldn't be publicly accessible. However, the challenge lies in the fact that the [Google Hacking Database](https://www.exploit-db.com/google-hacking-database) contains thousands of potential queries, making it impractical to run them all manually.
***
