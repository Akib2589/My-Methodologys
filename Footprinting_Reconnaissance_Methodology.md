# CEH Module 02 — Footprinting and Reconnaissance: Detailed Methodology

Source: CEH_Module_02_Footprinting_and_Reconnaissance.pdf
Module: Footprinting and Reconnaissance (Module 2 of CEH v12/AI-enhanced edition)

---

## 1. FOOTPRINTING CONCEPTS

### 1.1 Definition
Footprinting (also known as reconnaissance) is the preparatory phase where an attacker seeks to gather as much information as possible about a target of evaluation prior to launching an attack. It is the first step in ethical hacking. The output is a "blueprint" — the unique security profile of the target organization acquired by footprinting.

### 1.2 Types of Footprinting

| Type | Description | Techniques Involved |
|------|-------------|---------------------|
| **Passive Footprinting** | Gathering information about the target without direct interaction. Technically difficult because no active traffic is sent to the target from a host or anonymous host/service over the Internet. Only archived and stored information is collected. | OSINT gathering, proprietary databases and paid services, sharing intelligence with partner organizations or industry groups |
| **Active Footprinting** | Gathering information about the target with direct interaction. The target may recognize the ongoing information gathering process. Requires more preparation than passive footprinting, as it may leave traces that alert the target. | DNS interrogation, social engineering, network/port scanning, user and service enumeration |

### 1.3 Information Obtained in Footprinting

**Organization Information** (from website and Whois database):
- Employee details (names, contact addresses, designations, work experience)
- Addresses and mobile/telephone numbers
- Branch and location details
- Partners of the organization
- Web links to other company-related sites
- Background of the organization
- Web technologies
- News articles, press releases, and related documents
- Legal documents related to the organization
- Patents and trademarks related to the organization

**Network Information** (from Whois database analysis, trace routing):
- Domain and sub-domains
- Network blocks
- Network topology, trusted routers, and firewalls
- IP addresses of reachable systems
- Whois records
- DNS records and related information

**System Information** (from network footprinting, DNS footprinting, website footprinting, email footprinting):
- Web server OS
- Location of web servers
- Publicly available email addresses
- Usernames, passwords

### 1.4 Objectives of Footprinting
- Build a hacking strategy by gathering information about the target organization's network
- Identify the easiest way to break through the organization's security perimeter
- Provide an outline of the security posture (placement of firewalls, proxies, and other security solutions)
- Reduce an unknown entity to a specific range of domain names, network blocks, and individual IP addresses
- Identify vulnerabilities in target systems to select appropriate exploits
- Build an information database regarding security weaknesses of the target organization
- Identify the weakest link in the organization's security perimeter

### 1.5 Footprinting Threats
- Social Engineering
- System and Network Attacks
- Information Leakage
- Privacy Loss
- Corporate Espionage
- Business Loss

---

## 2. FOOTPRINTING METHODOLOGY (OVERALL)

The footprinting methodology is a procedure for collecting information about a target organization from all available sources. It involves gathering URLs, locations, establishment details, number of employees, specific range of domain names, contact information, and other related information from publicly accessible sources such as search engines, social networking sites, Whois databases, and so on.

**Common footprinting techniques by source:**
- Search engines (Google, Bing, Yahoo, etc.)
- Internet research services (Whois, DNS, job sites, people search, etc.)
- Social networking sites (LinkedIn, Facebook, Twitter, Instagram, etc.)
- Whois databases
- DNS interrogation
- Network/port scanning
- Social engineering

---

## 3. FOOTPRINTING THROUGH SEARCH ENGINES

### 3.1 Search Engine Basics
Search engines use automated software (crawlers) to continuously scan active websites and add retrieved results to a search engine index stored in a massive database. When a user queries the index, it returns SERPs (Search Engine Results Pages) including web pages, videos, images, and different file types ranked by relevance.

**Major search engines:** Google, Bing, Yahoo, Ask, Aol, Baidu, Yandex, WolframAlpha, DuckDuckGo

**Information extractable via search engines:**
- Technology platforms
- Employee details
- Login pages
- Intranet portals
- Contact information

---

### 3.2 Advanced Google Hacking Techniques (Google Dorking)

Google hacking refers to the use of advanced Google search operators for creating complex search queries to extract sensitive or hidden information.

**Syntax:** `operator:search_term` (no spaces between operator and query)

#### 3.2.1 Google Advanced Search Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `site:` | Restricts search results to the specified site or domain | `games site:www.certifiedhacker.com` |
| `allinurl:` | Restricts results to pages containing all query terms in the URL | `allinurl: google career` |
| `inurl:` | Restricts results to pages containing the specified word in the URL | `inurl: copy site:www.google.com` |
| `intext:` | Displays results containing the specific keyword within the body of the webpage | `intext:"vpn configuration"` |
| `allintitle:` | Restricts results to pages containing all query terms in the title | `allintitle: detect malware` |
| `intitle:` | Restricts results to pages containing the specified term in the title | `malware detection intitle:help` |
| `inanchor:` | Restricts results to pages containing query terms in anchor text on links | `Anti-virus inanchor:Norton` |
| `allinanchor:` | Restricts results to pages containing all query terms in anchor text | `allinanchor: best cloud service provider` |
| `cache:` | Displays Google's cached version of a web page | `cache:www.eff.org` |
| `link:` | Searches websites/pages containing links to the specified website/page | `link:www.googleguide.com` |
| `related:` | Displays websites similar or related to the URL specified | `related:www.microsoft.com` |
| `info:` | Finds information for the specified web page | `info:gothotel.com` |
| `location:` | Finds information for a specific location | `location: 4 seasons restaurant` |
| `filetype:` | Searches for results based on a file extension | `jasmine:jpg` |
| `source:` | Displays information from a specific website in Google News | `Malware news source:"Hacker News"` |
| `phonebook:` | Finds residential and business phone numbers | `phonebook:Sundar Pichai` |
| `before:` | Filters results to content published before a specified date | `ransomware before:2020-06-29` |
| `after:` | Finds information published after a certain date | `site:wikipedia.org after:2023-01-01 artificial intelligence` |

**Note:** You cannot combine `link:` with a regular keyword search. When combining `link:` with another advanced operator, Google may not return all matching pages.

#### 3.2.2 What a Hacker Can Do with Google Hacking
- Create complex search-engine queries to filter large amounts of search results
- Locate specific strings of text within search results
- Detect websites and web servers vulnerable to exploitation
- Locate private and sensitive information about the target
- Launch attacks such as buffer overflow and SQL injection once a vulnerable site is identified

**Sensitive information extractable via GHDB queries:**
- Error messages containing sensitive information
- Files containing passwords
- Sensitive directories
- Pages containing logon portals
- Pages containing network or vulnerability data (IDS, firewall logs, configurations)
- Advisories and server vulnerabilities
- Software version information
- Web application source code
- Connected IoT devices and their control panels (if unprotected)
- Hidden web pages such as intranet and VPN services

#### 3.2.3 Example Google Dork Query
```
intitle:intranet inurl:intranet +intext:"human resources"
```
Finds sensitive information about a target organization and its employees for social engineering attacks.

#### 3.2.4 Google Hacking with AI (ShellGPT Example)
**Prompt:** "Use filetype search operator to obtain pdf files on the target website eccouncil.org and store the result in the recon1.txt file"

**Command:**
```bash
lynx --dump "http://www.google.com/search?q=site:eccouncil.org+filetype:pdf" | grep "http" | cut -d "=" -f2 | grep -o "http[^&]*" > recon1.txt
```

**Breakdown:**
- `lynx --dump "..."` — Initiates Lynx web browser in dump mode to access Google search results for PDF files within the eccouncil.org domain
- `grep "http"` — Filters lines containing "http"
- `cut -d "=" -f2` — Splits each line using "=" delimiter, selects second field
- `grep -o "http[^&]*"` — Searches for patterns starting with "http" followed by any characters except "&"
- `> recon1.txt` — Redirects output to recon1.txt

---

### 3.3 Google Hacking Database (GHDB)
**Source:** https://www.exploit-db.com/google-hacking-database

The GHDB is a subset of Exploit-DB focusing on Google search queries ("Google Dorks") to find sensitive information inadvertently exposed on the web.

**GHDB Categories:**
1. Footholds
2. Files Containing Usernames
3. Sensitive Directories
4. Web Server Detection
5. Vulnerable Files
6. Vulnerable Servers
7. Error Messages
8. Files Containing Juicy Info
9. Files Containing Passwords
10. Sensitive Online Shopping Info
11. Network or Vulnerability Data
12. Pages Containing Login Portals
13. Various Online Devices
14. Advisories and Vulnerabilities

**GHDB Use Cases:**
- Reconnaissance: Gather information about potential targets (exposed files, directories, devices)
- Exploiting Misconfigurations: Identify sensitive information exposed through misconfigured web servers/services
- Finding Vulnerable Systems: Locate systems running outdated or vulnerable software versions
- Credential Harvesting: Sensitive information (usernames, passwords) for credential stuffing or brute force attacks
- Identifying Open Ports and Services: Reveal open ports and services on a network

**SearchSploit:** Command-line search tool for Exploit-DB that allows offline searches through a locally checked-out copy of the repository. Useful for security assessments of segregated or air-gapped networks.

---

### 3.4 VPN Footprinting through Google Hacking Database

| Google Dork | Description |
|-------------|-------------|
| `inurl:"/sslvpn_logon.shtml" intitle:"User Authentication" "WatchGuard Technologies"` | Finds pages containing login portals |
| `inurl:/sslvpn/Login/Login` | Finds VPN login portals |
| `site:vpn.*.*/ intitle:"login"` | — |
| `inurl:weblogin intitle:("USG20-VPN" \| "USG20W-VPN" \| USG40 \| USG40W \| USG60 \| USG60W \| USG110 \| USG210 \| USG310 \| USG1100 \| USG1900 \| USG2200\| "ZyWALL110" \| "ZyWALL310" \| "ZyWALL1100" \|ATP100 \| ATP100W \| ATP200 \| ATP500\| ATP700 \| ATP800 \| VPN50 \| VPN100 \| VPN300 \| VPN000\| "FLEX")` | Finds hosts with Zyxel hardcoded password vulnerability |
| `intext:Please Login SSL VPN inurl:remote/login intext:FortiClient` | Finds Fortinet VPN login pages |
| `site:vpn.*.*/ intext:"login" intitle:"login"` | Retrieves various VPN login pages |
| `intitle:"index of" /etc/openvpn/` | Retrieves juicy information and sensitive directories |
| `"-----BEGIN OpenVPN Static key V1-----" ext:key` | Finds OpenVPN static keys |
| `intitle:"index of" "vpn-config.*"` | Retrieves juicy information about the vpn-config file |
| `Index of / *.ovpn` | Finds OpenVPN configuration files, some certificates, and keys |
| `inurl:"/vpn/tmindex.html" vpn` | Finds Netscaler and Citrix Gateway VPN login portals |
| `intitle:"SSL VPN Service" + intext:"Your system administrator provided the following information..."` | Finds Cisco ASA login web pages |

#### 3.4.1 VPN Footprinting with AI (ChatGPT Example)
**Prompt:** "Use inurl search operator to obtain the Fortinet VPN login pages"

**Command:**
```bash
lynx –dump http://www.google.com/search?q=inurl:%22remote+login%22+fortinet+OR+fortigate+OR+%22ssl+vpn%22 | grep "http | cut -d "" -f2 | grep -o "http[^&]*"
```

---

### 3.5 Footprinting through SHODAN Search Engine
**Source:** https://www.shodan.io

Shodan is a search engine that enables footprinting at various levels. Used to detect devices and networks with vulnerabilities. Can search for VoIP and VPN footprinting results.

**Capabilities:**
- Detect devices and networks with vulnerabilities
- Search for VoIP and VPN footprinting
- Find IoT devices with open ports and services
- Search for known vulnerabilities and exploits across Exploit DB, Metasploit, CVE, OSVDB, and Packetstorm

---

### 3.6 Other Techniques for Footprinting through Search Engines

#### 3.6.1 Google Advanced Search, Advanced Image Search, and Reverse Image Search
- **Google Advanced Search:** https://www.google.com/advanced_search — Perform complex web searching without typing operators
- **Google Advanced Image Search:** https://www.google.com/advanced_image_search — Search based on image color, domain, file type, size, keyword
- **Reverse Image Search:** https://www.google.com/imghp — Use an image as a search query; upload an image or paste URL

**Reverse image search tools:** Google Image Search, TinEye Reverse Image Search, Yahoo Image Search, Bing Image Search, Pinterest Reverse image search

#### 3.6.2 Gathering Information from Video Search Engines
**Video search engines:** YouTube, Google Videos, Yahoo Videos, Bing Videos

**Video analysis tools:** YouTube Metadata, YouTube DataViewer, MW Metadata, EZGif, VideoReverser.com

An attacker can analyze video content to gather hidden information such as time/date and thumbnail, reverse a video, or convert a video into text and other formats.

#### 3.6.3 Gathering Information from Meta Search Engines
**Meta search engines:** Startpage, MetaGer, eTools.ch

Meta search engines do not have their own indexes; they send queries to third-party search engines simultaneously and rank results by relevance. They filter out identical results and provide privacy by hiding the user's IP address.

#### 3.6.4 Gathering Information from FTP Search Engines
**FTP search engines:** NAPALM FTP Indexer, FreewareWeb FTP File Search, Mamont, Globalfilesearch.com

**FTP client:** FileZilla (https://filezilla-project.org)

| Google Dork | Description |
|-------------|-------------|
| `site:.in | .com | .net intitle:"index of" ftp` | — |
| `intitle:"index of" "*/ftp.txt"` | — |
| `intext:"index of" "ftp"` | Finds files containing juicy information |
| `inurl:WS_FTP.log` | — |
| `intitle:index.of /cftp /robots.txt` | — |
| `intitle: "Index of ftp passwords"` | Finds files containing passwords |
| `inurl: /ftp intitle:"office"` | Detects the web server |
| `inurl:/web-ftp.cgi` | Finds pages containing login portals |
| `site:sftp.*.*/ intext:"login" intitle:"server login"` | — |
| `intitle:"Index of" ws_ftp.ini` | Finds the "ws_ftp.ini" file containing usernames and passwords of FTP users |
| `inurl:ftp -inurl:(http|https) intext:"@gmail.com"` | Finds archived email conversations |
| `intext:subject fwd|confidential|important|CARD|cvv` | Finds credit-card numbers and customer information |
| `allintitle:"CrushFTP WebInterface"` | Detects CrushFTP WebInterface pages (login portals, password reset/recovery page) |
| `"ws_ftp.log" ext:log` | Finds sensitive directories |
| `intitle:"Monsta ftp" intext:"Lock session to IP"` | Shows websites using Monsta FTP service |
| `"index of" /ftp/logs` | Finds potential log files |
| `intitle:"index of" inurl:ftp intext:admin` | Lists admin folders on FTP servers |

#### 3.6.5 Gathering Information from IoT Search Engines
**IoT search engines:** Shodan, Censys, ZoomEye

IoT search engines crawl the Internet for publicly accessible IoT devices (SCADA systems, traffic control systems, household appliances, industrial appliances, CCTV cameras). Many use default credentials or no passwords.

**Information obtainable:** manufacturer details, geographical location, IP address, hostname, open ports

---

## 4. FOOTPRINTING THROUGH INTERNET RESEARCH SERVICES

### 4.1 Finding a Company's Top-Level Domains (TLDs) and Sub-domains

**Google dork for sub-domains:**
```bash
site:microsoft.com -inurl:www
```

#### 4.1.1 Tools to Search Company's Sub-domains

**Netcraft** (https://www.netcraft.com)
- Internet security services including anti-fraud and anti-phishing
- Analyzes market share of web servers, operating systems, hosting providers, SSL certificate authorities
- Obtains all sub-domains related to the target domain

**DNSdumpster** (https://dnsdumpster.com)
- Domain research tool to discover hosts related to a domain
- Obtains subdomains, IP addresses, DNS servers used

**Pentest-Tools Find Subdomains** (https://pentest-tools.com)
- Online tool for discovering subdomains and their IP addresses, network information, HTTP servers

#### 4.1.2 Finding Sub-domains with AI

**Example 1 — ChatGPT Prompt:** "Discover all the subdomains of 'google.com' using dig command."

**Command:**
```bash
dig +short google.com NS | xargs -I{} dig +nocmd +noall +answer @{} google.com | grep -E 'CNAME A|AAAA
```

**Example 2 — ChatGPT Prompt:** "Use Sublist3r to gather a list of subdomains of the target organization eccouncil"

**Command:**
```bash
sublist3r -d eccouncil.org -o eccouncil_subdomains.txt
```
- `-d eccouncil.org` — Specifies the target domain
- `-o eccouncil_subdomains.txt` — Specifies the output file

---

### 4.2 Extracting Website Information from https://archive.org
**Source:** https://archive.org

The Internet Archive Wayback Machine explores archived versions of websites. Attackers can retrieve information removed from the target website (web pages, audio files, video files, images, text, software programs).

**Tool:** Photon

**Command to retrieve archive.org links:**
```bash
photon.py -u [URL of the Target Website] -l 3 -t 200 --wayback
```

**Command to retrieve archived URLs:**
```bash
python photon.py -u [URL of the Target Website] -l 3 -t 200 –only-urls
```

---

### 4.3 Footprinting through People Search Services

**People search services:** Spokeo, Intelius, pipl, BeenVerified, Whitepages, Instant Checkmate, PeekYou

**Information obtainable:** names, addresses, contact details, date of birth, photographs, videos, profession, family and friends details, social networking profiles, property information, criminal background checks

**Spokeo** (https://www.spokeo.com): Phone numbers, email addresses, address history, age, date of birth, family members, social profiles, court records

---

### 4.4 Footprinting through Job Sites

**Job sites:** Dice, LinkedIn, Glassdoor, Simply Hired

**Information obtainable:**
- Operating system, software versions, company's infrastructure details, database schema
- Hardware and software information, network-related information, technologies used (firewall, internal server type, OS, network appliances, hypervisors, VMs)
- Key employee list with email addresses
- Employee resumes: expertise, educational qualifications, job history revealing technical information about the target organization

---

### 4.5 Dark Web Footprinting

**Layers:**
- **Surface web:** Accessible via regular browsers (Chrome, Firefox, Opera)
- **Deep web:** Hidden, unindexed web pages; official government/federal databases; accessible via Tor Browser and WWW Virtual Library
- **Dark web/Darknet:** Subset of deep web enabling anonymous navigation; accessible only through specialized tools/darknet browsers

**Dark web search tools:** Tor Browser, ExoneraTor, OnionLand Search engine

**Information gatherable:** credit card details, passports information, identification card details, medical records, social media accounts, Social Security Numbers (SSNs)

#### 4.5.1 Tor Browser
**Source:** https://www.torproject.org

Used to access the dark web, acts as a default VPN, bounces network IP address through several servers before interacting with the web. Accesses hidden content, unindexed websites, and encrypted databases.

#### 4.5.2 Searching the Dark Web with Advanced Search Parameters

| Type of Information | Search Query | Explanation |
|---------------------|--------------|-------------|
| Sensitive PDFs | `filetype:pdf site:onion confidential` | Finds PDF documents marked as confidential on .onion sites |
| Passwords in Config Files | `inurl:config filetype:txt password` | Searches for text files in configuration URLs containing passwords |
| Financial Documents | `filetype:xlsx site:onion financial` | Locates Excel files related to financial data on .onion sites |
| Database Dumps | `filetype:sql site:onion dump` | Finds SQL database dump files on .onion sites |
| Email Lists | `filetype:csv site:onion email` | Searches for CSV files containing email lists on .onion sites |
| Login Credentials | `intitle:"login credentials" filetype:docx` | Locates Word documents with login credentials in the title |
| Server Configurations | `filetype:xml inurl:config server` | Finds XML files related to server configurations |
| Private Keys | `filetype:key site:onion private` | Searches for private key files on .onion sites |
| Medical Records | `filetype:pdf site:onion "medical records"` | Finds PDF documents containing medical records on .onion sites |
| Business Plans | `filetype:ppt site:onion "business plan"` | Finds PowerPoint files with business plans on .onion sites |
| Source Code | `filetype:py site:onion "def "` | Searches for Python source code files on .onion sites |
| Legal Documents | `filetype:docx site:onion "legal document"` | Locates Word documents related to legal matters on .onion sites |
| Bank Statements | `filetype:pdf site:onion "bank statement"` | Finds PDF documents containing bank statements on .onion sites |
| Intellectual Property | `filetype:pdf inurl:patent confidential` | Finds patent documents marked as confidential in PDFs |
| Security Vulnerabilities | `filetype:txt inurl:exploit "security vulnerability"` | Searches for text files detailing security vulnerabilities and exploits |

**Advanced search parameter examples:**
- Personal profiles: `"John Doe" site:facebook.com OR site:linkedin.com`
- Scientific publications: `"John Doe" site:scholar.google.com`
- Court records: `"John Doe" court records`
- Member directories: `"John Doe" site:example.com "employee directory"`
- Medical records: `"John Doe" medical records`
- Location records: `"John Doe" location history`

---

### 4.6 Determining the Operating System

**Tools:** Netcraft, Shodan, Censys

**Netcraft** (https://www.netcraft.com/tools/)
- OS fingerprinting technique
- Open https://www.netcraft.com/tools/ in browser, type target URL in "What's that site running?" field
- Identifies all sites associated with the target domain along with the OS running at each site

**Shodan** (https://www.shodan.io)
- Computer search engine searching the Internet for connected devices (routers, servers, IoT)
- Discover which devices are connected to the Internet, where located, who is using them
- Find devices based on city, country, latitude/longitude, hostname, OS, IP address
- Search for known vulnerabilities and exploits across Exploit DB, Metasploit, CVE, OSVDB, Packetstorm

**Censys** (https://censys.io)
- Monitors infrastructure and discovers unknown assets on the Internet
- Full view of every server and device exposed to the Internet
- Discover devices with details: OS used, IP address, protocols used, geographical location

---

### 4.7 Competitive Intelligence Gathering

**Definition:** Process of identifying, gathering, analyzing, verifying, and using information about competitors from resources such as the Internet. Non-interfering and subtle compared to direct IP theft.

**Determines:**
- What the competitors are doing?
- How competitors are positioning their products and services?
- What customers are saying about competitors' strengths and weaknesses?

**Direct Approach techniques:** Trade shows, social engineering of employees and customers

**Indirect Approach techniques:**
- Company websites and employment ads
- Support threads and reviews
- Search engines, Internet, and online database
- Social media postings
- Press releases and annual reports
- Trade journals, conferences, and newspapers
- Patent and trademarks
- Product catalogs and retail outlets
- Analyst and regulatory reports
- Customer and vendor interviews
- Agents, distributors, and suppliers
- Industry-specific blogs and publications
- Legal databases (e.g., LexisNexis)
- Business information databases (e.g., D&B Hoovers)
- Online job postings
- Financial filings
- Technology solutions (e.g., Crunchbase)
- Intellectual property analysis

#### 4.7.1 Information Resource Sites

| Site | Source | Purpose |
|------|--------|---------|
| EDGAR Database | https://www.sec.gov/edgar | SEC filings — automated collection, validation, indexing of company submissions |
| D&B Hoovers | https://www.dnb.com | Commercial database of 120M business records; sales intelligence |
| LexisNexis | https://www.lexisnexis.com | Electronic database of legal and public records |
| Business Wire | https://www.businesswire.com | Press release distribution and regulatory disclosure |
| Factiva | https://www.dowjones.com | Global news database; 33,000+ sources in 28 languages |
| MarketWatch | https://www.marketwatch.com | Business news, market data |
| The Wall Street Transcript | https://www.twst.com | Industry reports, CEO interviews |
| Euromonitor | https://www.euromonitor.com | Strategy research for consumer markets |
| Experian | https://www.experian.com | Competitor search, affiliate, display, and social marketing insights |
| The Search Monitor | https://www.thesearchmonitor.com | Monitor brand/trademark use, paid/organic search |
| USPTO | https://www.uspto.gov | Patent and trademark registration search |
| SEMRush | https://www.semrush.com | Competitive keyword research; Google keywords and AdWords |
| ABI/INFORM Global | https://www.proquest.com | Business database; business conditions, management techniques, strategy |
| SimilarWeb | https://www.similarweb.com | Website traffic, geography, referral data estimation |
| SERanking | https://seranking.com | Competitor analysis; website traffic dynamics, PPC research |

---

### 4.8 Other Techniques for Footprinting through Internet Research Services

#### 4.8.1 Finding the Geographical Location of the Target

**Tools:** Google Earth, Google Maps, Wikimapia, Apple Maps, Waze

**Google Earth** (https://earth.google.com)
- Find exact location of a target
- Access 3D images of populated Earth's surface with high resolution
- Obtain street views, altitude information, coordinates
- Find entrances to buildings, security cameras, gates, places to hide, weak spots in perimeter fences, utility resources

#### 4.8.2 Gathering Information from Financial Services
**Services:** Google Finance, MSN Money, Yahoo Finance, Investing.com

**Google Finance** (https://www.google.com/finance)
- Business and enterprise headlines, stock price charts, corporate actions
- Google news and blog search articles about corporations

#### 4.8.3 Gathering Information from Business Profile Sites
**Sites:** opencorporates, Crunchbase, corporationwiki

**Information:** location, addresses, contact information (phone numbers, email addresses), employee database, department names, type of service provided, type of industry

#### 4.8.4 Monitoring Targets Using Alerts
**Tools:** Google Alerts, X Alerts, Giga Alerts

**Google Alerts** (https://www.google.com/alerts)
- Automatically notifies users when new content from news, websites, blogs, videos, discussion groups matches selected search terms

#### 4.8.5 Tracking the Online Reputation of the Target
**Tools:** Mention, ReviewPush, Reputology

**Mention** (https://mention.com)
- Monitor web, social media, forums, blogs to learn about target brand and industry
- Live, up-to-date reports delivered to email in real time

**Uses:**
- Track a company's online reputation
- Collect a company's search engine ranking information
- Obtain email notifications when a company is mentioned online
- Track conversations
- Obtain social news about the target organization

#### 4.8.6 Gathering Information from Groups, Forums, and Blogs
Attackers can register with fake profiles in Google Groups, LinkedIn Groups, join target organization's employee groups, obtain personal and company information. Search for information by FQDNs, IP addresses, and usernames.

**Employee information gatherable:**
- Full name of the employee
- Place of work and residence
- Home telephone, cell number, or office number
- Personal and organizational email address
- Pictures of employee residence or work location with identifiable information
- Pictures of employee awards and rewards or upcoming goals

#### 4.8.7 Gathering Information from Public Source-Code Repositories
**Repositories:** GitHub, GitLab, SourceForge, BitBucket

**Information:** configuration files, private SSH and SSL keys, source-code files, dynamic libraries, software tools

**Tool:** Recon-ng (https://github.com)
- Full-featured reconnaissance framework for web-based reconnaissance
- Discovers public source-code repositories

---

## 5. FOOTPRINTING THROUGH SOCIAL NETWORKING SITES

### 5.1 People Search on Social Networking Sites
**Sites:** Facebook, Twitter, LinkedIn, Instagram

**Search by:** name, email, address, keyword, company, school, friends, colleagues, people living nearby

**Information returned:** name, position, organization name, current location, educational qualifications, professional information (company/business, phone number, email ID, photos, videos)

### 5.2 Gathering Information from LinkedIn

**Tool:** theHarvester (https://github.com)

**Command:**
```bash
theHarvester -d microsoft -l 200 -b linkedin
```
- `-d` — Specifies the domain or company name to search
- `-l` — Specifies the number of results to retrieve
- `-b` — Specifies the data source as LinkedIn

theHarvester is used for OSINT gathering in early stages of penetration testing, determines a company's external threat landscape, performs enumeration on LinkedIn to find employees along with job titles.

### 5.3 Harvesting Email Lists

**Tools:** theHarvester, Email Spider

**theHarvester command (Baidu source):**
```bash
theharvester -d microsoft.com -l 200 -b baidu
```
- `-d` — Specifies the domain for harvesting emails
- `-l` — Limits results (200)
- `-b` — Specifies data source (baidu; alternatively Google, Bing)

**theHarvester command with output file:**
```bash
theHarvester -d microsoft.com -l 200 -b Baidu -f Microsoft_emails.xml
```
- `-f Microsoft_emails.xml` — Specifies output file name (XML format)

**Email harvesting with AI (ChatGPT):**
**Prompt:** "Use theHarvester to gather email accounts associated with 'microsoft.com', limiting results to 200, and leveraging 'baidu' as a data source"

### 5.4 Analyzing Target Social Media Presence

**Tools:** BuzzSumo, Google Trends, Hashatit, Ubersuggest

**BuzzSumo** (https://buzzsumo.com)
- Advanced social search engine finding most shared content for a topic, author, or domain
- Shows shared activity across Twitter, Facebook, LinkedIn, Google Plus, Pinterest
- Obtains social media account information, URLs, email addresses

### 5.5 Tools for Footprinting through Social Networking Sites

**Sherlock** (https://github.com)
- Searches a vast number of social networking sites for a target username
- Locates the target user on various social networking sites with complete URL

**Command (AI-assisted):**
```bash
sherlock SundarPichai --output recon2
```
- `sherlock` — Runs Sherlock (searches for online accounts across platforms)
- `SundarPichai` — Name to search for
- `--output recon2` — Specifies output file

**Social Searcher** (https://www.social-searcher.com)
- Searches for content on social networks in real time
- Provides deep analytics data
- Tracks target user on various social networking sites; obtains complete URLs to profiles, postings, personal information

---

## 6. WHOIS FOOTPRINTING

### 6.1 Whois Lookup
**Whois** is a query and response protocol used for querying databases that store registered users or assignees of an Internet resource (domain name, IP address block, autonomous system). Listens on port 43 (TCP).

**Regional Internet Registries (RIRs):**
- ARIN — https://www.arin.net (American Registry for Internet Numbers)
- AFRINIC — https://www.afrinic.net (African Network Information Center)
- APNIC — https://www.apnic.net (Asia Pacific Network Information Center)
- RIPE — https://www.ripe.net (Réseaux IP Européens Network Coordination Centre)
- LACNIC — https://www.lacnic.net (Latin American and Caribbean Network Information Center)

**Three Whois data models:**
1. **Thick Whois (Distributed Model)** — Stores complete Whois information from all registrars for a particular set of data
2. **Thin Whois (Centralized Model)** — Stores only the name of the Whois server of the registrar; the registrar holds complete details
3. **Decentralized Whois** — Stores complete WHOIS information with multiple independent entities managing the WHOIS database

**Whois query returns:**
- Domain name details
- Domain registrar
- Contact details of the domain owner
- Domain name servers
- NetRange
- When a domain has been created
- Expiry records
- Records last updated
- Domain status (available, registered, or suspended)
- IP address information

**Whois services:** https://whois.domaintools.com, https://www.tamos.com

**Batch IP Converter** (http://www.sabsoft.com): Information about IP address, hostname, or domain including country, state/province, city, phone number, fax number, network provider name, administrator, technical-support contact. Supports IDNs and IPv6.

**Other Whois tools:** WHOIS Domain Lookup, Active Whois

**Uses of Whois information:**
- Create a map of the organization's network
- Mislead domain owners with social engineering
- Obtain internal details of the network

### 6.2 Finding IP Geolocation Information
**Information obtainable:** country, region/state, city, latitude and longitude, ZIP/postal code, time zone, connection speed, ISP, domain name, IDD country code, area code, weather station code and name, mobile carrier, elevation

**Uses:**
- Gather more information via social engineering, surveillance, dumpster diving, hoaxing, acting as technical expert
- Set up a compromised web server near the victim's location
- Infect victim with malware designed for that specific area
- Gain unauthorized access to the target device

**IP Geolocation Lookup Tools:**
- IP2Location (https://www.ip2location.com)
- IP Location Finder
- IP Address Geographical Location Finder

---

## 7. DNS FOOTPRINTING

### 7.1 Extracting DNS Information
DNS footprinting reveals information about DNS zone data: DNS domain names, computer names, IP addresses, and more network information. Used to determine key hosts in the network and perform social engineering attacks.

**DNS Records:**

| Record Type | Description |
|-------------|-------------|
| A | Points to a host's IP address |
| AAAA | Points to a host's IPv6 address |
| MX | Points to domain's mail server |
| NS | Points to host's name server |
| CNAME | Canonical naming allows aliases to a host |
| SOA | Indicates authority for a domain |
| SRV | Service records |
| PTR | Maps IP address to a hostname |
| RP | Responsible person |
| HINFO | Host information record includes CPU type and OS |
| TXT | Unstructured text records |

### 7.2 DNS Interrogation Tools
**Tools:** SecurityTrails, Fierce, DNSChecker, zdns, DNSdumpster.com

**SecurityTrails** (https://securitytrails.com)
- Advanced DNS enumeration tool creating a DNS map of the target domain network
- Enumerates current and historical DNS records (A, AAAA, NS, MX, SOA, TXT)
- Enumerates all existing subdomains using brute-force techniques

**Fierce** (https://github.com)
- DNS reconnaissance tool for scanning and collecting crucial information about the target domain
- Enumerates subdomains related to the target domain
- Identifies non-contiguous IP spaces and hostnames linked with specified domains/subdomains

**Fierce commands:**
```bash
# Basic scan on target domain
fierce --domain certifiedhacker.com

# Scan for specific subdomains (write, admin, mail)
fierce –domain certifiedhacker.com –subdomains write admin mail

# Scan domains near discovered records (traverse 10 = contiguous IP blocks within range of 10)
fierce –domain certifiedhacker.com –subdomains mail –traverse 10

# Attempt HTTP connection on discovered domains
fierce --domain certifiedhacker.com --subdomains mail --connect

# Full detailed scan of all discovered records
fierce --domain certifiedhacker.com --wide
```

### 7.3 DNS Lookup with AI (DNSRecon)
**Prompt:** "Install and use DNSRecon to perform DNS enumeration on the target domain www.certifiedhacker.com"

**Command:**
```bash
sudo apt-get update && sudo apt-get install -y dnsrecon && dnsrecon -d certifiedhacker.com -t std
```
- `sudo apt-get update` — Updates package lists
- `sudo apt-get install -y dnsrecon` — Installs dnsrecon
- `dnsrecon -d certifiedhacker.com -t std` — Performs DNS enumeration using standard techniques

### 7.4 Reverse DNS Lookup
Reverse DNS lookup obtains the domain name of a given IP address. Attackers perform reverse DNS lookup on IP ranges to locate DNS PTR records.

**Tools:** DNSRecon, Reverse Lookup, puredns, Reverse IP Domain Check, Reverse IP Lookup

**DNSRecon command:**
```bash
dnsrecon -r 162.241.216.0-162.241.216.255
```
- `-r` — Specifies the range of IP addresses (first to last) for reverse lookup by brute force

**Reverse Lookup** (https://mxtoolbox.com)
- Performs reverse IP lookup by taking an IP address and locating a DNS PTR record

---

## 8. NETWORK AND EMAIL FOOTPRINTING

### 8.1 Locate the Network Range
To perform network footprinting, gather basic information about the target organization (what it does, who works there, what type of work). Determine the network range of the target system.

**Private IP address blocks (IANA reserved):**
- 10.0.0.0–10.255.255.255 (10/8 prefix)
- 172.16.0.0–172.31.255.255 (172.16/12 prefix)
- 192.168.0.0–192.168.255.255 (192.168/16 prefix)

**Methods:**
- Enter server IP address (from Whois footprinting) in ARIN Whois database search tool
- Visit ARIN website (https://www.arin.net/about/welcome/region) and enter server IP in SEARCH Site or Whois text box
- Improperly set-up DNS servers offer opportunity to obtain list of internal machines
- Tracing route to a machine may reveal internal IP address of the gateway

**Network range reveals:** network structure, which machines are alive, network topology, access control device, OS used

### 8.2 Traceroute
Traceroute finds the route of the target host on the network. Uses ICMP protocol and Time to Live (TTL) field of IP header.

**How traceroute works:**
- TTL field indicates maximum number of routers a packet may traverse
- Each router decrements TTL by one; when count reaches zero, router discards packet and sends ICMP error message to originator
- Traceroute records IP address and DNS name of each router, sends packets with increasing TTL values
- Records time taken for each round trip; reveals IP addresses of intermediate hops

#### 8.2.1 ICMP Traceroute (Windows)
```cmd
C:\>tracert 216.239.36.10
```

#### 8.2.2 TCP Traceroute (Linux)
```bash
sudo tcptraceroute www.google.com
```
Used when devices block ICMP traceroute messages (Layer 4 traceroute).

#### 8.2.3 UDP Traceroute (Linux)
```bash
traceroute www.google.com
```
Linux built-in traceroute utility using UDP protocol.

#### 8.2.4 Traceroute with AI
**Prompt:** "Perform network tracerouting to discover the routers on the path to a target host www.certifiedhacker.com"

**Command:**
```bash
traceroute www.certifiedhacker.com
```

### 8.3 Traceroute Analysis
By analyzing multiple traceroute results, an attacker can identify intermediate devices/hosts in the path to reach the target network. Example analysis pattern:
- traceroute to multiple IPs reveals second-to-last and third-to-last hops, identifying gateway/router positions

### 8.4 Traceroute Tools
**Tools:** NetScanTools Pro, PingPlotter, Traceroute NG, tracert

**Features:** hop-by-hop traceroutes, reverse tracing, historical analysis, packet loss reporting, reverse DNS, ping plotting, port probing, detect network problems, performance metrics analysis, network performance monitoring

**NetScanTools Pro** (https://www.netscantools.com)
- Trace route packets traverse from machine to target device on LAN or across Internet
- ICMP, UDP, or TCP traceroute methods
- Identify intermediate devices along the route
- Locate country assigned to each IPv4 address in each hop

**PingPlotter** (https://www.pingplotter.com)
- Collect traceroute data using ICMP, UDP, and TCP packets
- Automatically discover network hops, track latency and packet loss over time
- Visualize traceroute data in readable graphs
- Identify bandwidth bottlenecks, WiFi interference, hardware faults

### 8.5 Tracking Email Communications
Email tracking monitors email messages through digitally time-stamped records revealing time and date when target receives and opens a specific email.

**Information collected:**
- Recipient's System IP address
- Geolocation
- Email Received and Read notifications
- Read Duration
- Proxy Detection
- Links checking
- Operating System and Browser information
- Forward Email determination
- Device Type (desktop, mobile, laptop)
- Path Travelled (via email transfer agents)

**Email tracking tools:** IP2LOCATION's Email Header Tracer, MxToolbox, DNS Checker Email Header Analyzer, Social Catfish, eMailTrackerPro

### 8.6 Collecting Information from Email Header
**Email header contains:**
- Sender's mail server
- Date and time of receipt by originator's email servers
- Authentication system used by sender's mail server
- Date and time of sending the message
- Unique number assigned by mx.google.com to identify the message
- Sender's full name
- Sender's IP address and address from which the message was sent

**Common email programs:** eM Client, Mailbird, Hiri, Mozilla Thunderbird, Spike, Claws Mail, SmarterMail Webmail, Outlook, Apple Mail, ProtonMail, AOL Mail, Tuta

**Email Tracking Tools:**
- **eMailTrackerPro** (http://www.emailtrackerpro.com) — Analyze email headers, extract sender's geographical location, IP address; save past traces
- **IP2LOCATION's Email Header Tracer** (https://www.ip2location.com) — Open-source service to analyze and trace email paths; trace back target location and mail servers using IP addresses in email header

---

## 9. FOOTPRINTING THROUGH SOCIAL ENGINEERING

### 9.1 Definition
Social engineering is a non-technical process in which an attacker misleads a person into providing confidential information inadvertently. The target is unaware that someone is stealing confidential information. The attacker takes advantage of people's gullible nature and willingness to provide confidential information.

**Goal:** Obtain confidential information and use it for malicious purposes (unauthorized access, identity theft, industrial espionage, network intrusion, fraud).

**Information obtainable:** credit card details, social security numbers, usernames and passwords, personal information, security products in use, OS and software versions, IP addresses, names of servers, network layout information

### 9.2 Social Engineering Techniques
- Eavesdropping
- Shoulder surfing
- Dumpster diving
- Impersonation
- Tailgating
- Third-party authorization
- Piggybacking
- Reverse social engineering

### 9.3 Collecting Information through Social Engineering on Social Networking Sites
Attackers browse public profiles or create fake profiles to pose as genuine users. Send friend requests from fake accounts; if accepted, access restricted pages of the target.

**Information available on social networking sites:**
- Personal information: name, contact information (cell phone, email), friends' information, family members, interests, activities
- Photos and videos (if privacy settings not configured)
- Group memberships (reveals interests)
- Events (reveals activities)

| What Users Do | What Attacker Gets |
|---------------|-------------------|
| Maintain profile | Contact info, location, and related information |
| Connect to friends, chat | Friends list, friends' info, and related information |
| Share photos and videos | Identity of family members, interests, and related information |
| Play games, join groups | Interests |
| Create events | Activities |

| What Organizations Do | What Attacker Gets |
|----------------------|-------------------|
| User surveys | Business strategies |
| Promote products | Product profile |
| User support | Social engineering |
| Recruitment | Platform/technology information |
| Background check to hire employees | Type of business |

### 9.4 Collecting Information Using Eavesdropping, Shoulder Surfing, Dumpster Diving, and Impersonation

**Eavesdropping:** Intercepting communication (audio, video, text) without consent. Tapping phone conversations, intercepting audio/video/written communications, reading confidential messages from instant messaging or fax.

**Shoulder Surfing:** Secretly observing the target to gain critical information. Standing behind the victim observing keystrokes (usernames, passwords). Effective in crowded places. Gains passwords, PINs, security codes, account numbers, credit card information.

**Dumpster Diving (Trashing):** Rummaging for information in garbage bins. Phone bills, contact information, financial information, operations-related information, printouts of source codes, printouts of sensitive information, sticky notes at users' desks, ATM trash bins.

**Impersonation:** Pretending to be a legitimate or authorized person (courier/delivery person, janitor, businessman, client, technician, visitor). Scanning terminals for passwords, searching important documents on desks, rummaging bins, overhearing confidential conversations, shoulder surfing.

---

## 10. AUTOMATED FOOTPRINTING TOOLS AND AI

### 10.1 Maltego
**Source:** https://www.maltego.com

Automated tool to determine relationships and real-world links between people, groups, organizations, websites, Internet infrastructure, documents. Obtains email addresses, phone numbers, target's Internet infrastructure (domains, DNS names, Netblocks, IP addresses).

### 10.2 Recon-ng
**Source:** https://github.com

Web reconnaissance framework with independent modules for database interaction. Provides environment for open-source web-based reconnaissance.

**Module example:** `recon/domains-hosts/brute_hosts` — Extracts list of hosts associated with target URL

### 10.3 FOCA
**Source:** https://www.elevenpaths.com

Fingerprinting Organizations with Collected Archives. Finds metadata and hidden information in documents (Microsoft Office, Open Office, PDF).

**Features:**
- **Web Search** — Searches for hosts and domain names through URLs associated with the main domain
- **DNS Search** — Checks each domain for host names in NS, MX, and SPF servers
- **IP Resolution** — Resolves host names by comparison with DNS to obtain IP addresses
- **PTR Scanning** — Finds more servers in same segment; PTR log scan
- **Bing IP** — Searches for new domain names associated with each IP address discovered
- **Common Names** — Performs dictionary attacks against DNS

### 10.4 subfinder
**Source:** https://github.com

Subdomain discovery tool. Finds valid subdomains for websites using passive online sources. Supports multiple output formats (JSON, file, stdout).

### 10.5 OSINT Framework
**Source:** https://osintframework.com

Open source intelligence gathering framework for automated footprinting and reconnaissance. Web interface lists OSINT tools arranged by category in a tree structure.

**Indicators:**
- (T) — Link to a tool that must be installed and run locally
- (D) — Google dork
- (R) — Requires registration
- (M) — URL containing search term; URL must be edited manually

### 10.6 Recon-Dog
**Source:** https://www.github.com

All-in-one tool for basic information gathering needs. Uses APIs to collect information about target system.

**Features:**
- Censys — Information about an IP address
- NS lookup — Name server lookup
- Port scan — Scans most common TCP ports
- Detect CMS — Detects 400+ content management systems
- Whois lookup — Performs Whois lookup
- Detect honeypot — Uses shodan.io to check if target is a honeypot
- Find subdomains — Uses findsubdomains.com
- Reverse IP lookup — Finds domains associated with an IP address
- Detect technologies — Uses wappalyzer.com to detect 1000+ technologies
- All — Runs all utilities against the target

### 10.7 BillCipher
**Source:** https://www.github.com

Information gathering tool for website or IP address. Works on Python 2, Python 3, Ruby. Options: DNS lookup, Whois lookup, port scanning, zone transfer, host finder, reverse IP lookup.

### 10.8 Additional Footprinting Tools
- Sudomy (https://github.com)
- theHarvester (https://www.edge-security.com)
- whatweb (https://github.com)
- Raccoon (https://github.com)
- Orb (https://github.com)
- Web Check (https://web-check.xyz)
- OSINT.SH (https://osint.sh)

---

## 11. AI-POWERED OSINT TOOLS

| Tool | Source | Description |
|------|--------|-------------|
| Taranis AI | https://taranis.ai | Advanced OSINT tool using NLP and AI for information gathering and situational analysis; searches multiple data sources, creates structured reports and PDF files |
| OSS Insight | https://ossinsight.io | Analyzes 5+ billion GitHub events; GPT-powered data exploration, technical fields analytics, developer analytics, repository analytics, compare projects |
| DorkGPT | https://dorkgpt.com | AI-powered Google Dorking tool; generates and refines search queries |
| DorkGenius | https://dorkgenius.com | AI-powered tool automating Google Dorking; generates advanced search queries |
| Google Word Sniper | https://googlewordsniper.eu | Refines search queries for more effective Google results; identifies targeted keywords |
| Cylect.io | https://cylect.io | AI-powered OSINT tool integrating multiple databases into user-friendly interface |
| ChatPDF | https://chatpdf.com | AI tool to analyze and extract information from PDF documents through conversational interface |
| Bardeen.ai | https://www.bardeen.ai | Automation tool for OSINT; streamlines and automates data collection and analysis |
| DarkGPT | https://github.com/luijait/DarkGPT | AI assistant using GPT-4-200K to query leaked databases |
| PenLink Cobwebs | https://cobwebs.com | AI-powered OSINT tool for gathering, processing, and visualizing information |
| Explore AI | https://exploreai.vercel.app | AI-powered YouTube search engine to extract information from YouTube videos |
| AnyPicker | https://app.anypicker.com | Visual web scraper and AI OSINT tool; extracts data from websites without coding |

---

## 12. CREATE AND RUN CUSTOM PYTHON SCRIPT TO AUTOMATE FOOTPRINTING TASKS WITH AI

**Prompt:** "Develop a Python script which will accept the domain name www.microsoft.com as input and execute a series of website footprinting commands, including DNS lookups, WHOIS records retrieval, email enumeration, and more, to gather information about the target domain."

**Script:**
```python
cat <<< EOF > website_footprinting.py
import subprocess
def dns_lookup(domain):
      return subprocess.getoutput(f"dig {domain} ANY +noall +answer")
def whois_lookup(domain):
      return subprocess.getoutput(f"whois {domain}")
def email_enumeration(domain):
      return subprocess.getoutput(f"theHarvester -d {domain} -b all -l 100")
def run_footprinting(domain):
      print("Performing DNS Lookup...")
      dns_info = dns_lookup(domain)
      print(dns_info)
      print("\nPerforming Whois Lookup...")
      whois_info = whois_lookup(domain)
      print(whois_info)
      print("\nEnumerating Emails...")
      emails = email_enumeration(domain)
      print(emails)
domain = 'www.microsoft.com'
run_footprinting(domain)
EOF
python3 website_footprinting.py
```

**Functions:**
- `dns_lookup(domain)` — Performs DNS lookup using `dig` command
- `whois_lookup(domain)` — Retrieves WHOIS records using `whois` command
- `email_enumeration(domain)` — Enumerates emails using theHarvester tool
- `run_footprinting(domain)` — Executes DNS lookup, WHOIS lookup, email enumeration for the given domain

---

## 13. FOOTPRINTING COUNTERMEASURES

- Restrict employees' access to social networking sites from the organization's network
- Configure web servers to avoid information leakage
- Educate employees to use pseudonyms on blogs, groups, and forums
- Do not reveal critical information in press releases, annual reports, product catalogs, etc.
- Limit the amount of information published on a website or the Internet
- Use footprinting techniques to discover and remove any sensitive information that is publicly available
- Prevent search engines from caching a web page and use anonymous registration services
- Develop and enforce security policies (information security and password policies)
- Implement multi-factor authentication mechanisms
- Set apart internal and external DNS or use split DNS; restrict zone transfer to authorized servers
- Disable directory listings in web servers
- Conduct security awareness training periodically to educate employees about social engineering tricks and risks
- Opt for privacy services on a Whois lookup database
- Avoid domain-level cross-linking for critical assets
- Encrypt and password-protect sensitive information
- Implement captchas and rate limiting on public-facing services
- Do not enable protocols that are not required
- Use TCP/IP and IPsec filters for defense in depth
- Configure IIS to avoid information disclosure through banner grabbing
- Hide IP address and related information by implementing VPN or keeping server behind secure proxy
- Request archive.org to delete website history from archive database
- Keep domain name profile private
- Place critical documents (business plans, proprietary documents) offline
- Train employees to thwart social engineering techniques and attacks
- Sanitize details provided to Internet registrars to hide direct contact details
- Disable geo-tagging functionality on cameras
- Avoid revealing location or travel plans on social networking sites
- Turn off geolocation access on mobile devices when not required
- Ensure no critical information (strategic plans, product information, sales projections) is displayed on notice boards or walls
- Disable or delete accounts of employees who left the organization
- Configure mail servers to ignore mails from anonymous individuals
- Deploy honeypots or honeynets within the network

---

## 14. QUICK REFERENCE: KEY COMMANDS SUMMARY

### Search/Google Dorking
```bash
# PDF files on a domain
lynx --dump "http://www.google.com/search?q=site:example.com+filetype:pdf" | grep "http" | cut -d "=" -f2 | grep -o "http[^&]*" > recon1.txt

# Fortinet VPN login pages
lynx –dump http://www.google.com/search?q=inurl:%22remote+login%22+fortinet+OR+fortigate+OR+%22ssl+vpn%22 | grep "http | cut -d "" -f2 | grep -o "http[^&]*"
```

### Subdomain Enumeration
```bash
# Google dork
site:microsoft.com -inurl:www

# dig + AI approach
dig +short google.com NS | xargs -I{} dig +nocmd +noall +answer @{} google.com

# Sublist3r
sublist3r -d eccouncil.org -o eccouncil_subdomains.txt
```

### Archive.org / Wayback
```bash
photon.py -u [URL] -l 3 -t 200 --wayback
python photon.py -u [URL] -l 3 -t 200 –only-urls
```

### Email Harvesting (theHarvester)
```bash
theHarvester -d microsoft.com -l 200 -b baidu
theHarvester -d microsoft.com -l 200 -b Baidu -f Microsoft_emails.xml
```

### Social Media Username Search (Sherlock)
```bash
sherlock Username --output recon2
```

### DNS Enumeration
```bash
# Fierce
fierce --domain example.com
fierce –domain example.com –subdomains write admin mail
fierce --domain example.com --wide

# DNSRecon
sudo apt-get install -y dnsrecon && dnsrecon -d example.com -t std
dnsrecon -r 162.241.216.0-162.241.216.255   # reverse DNS
```

### Traceroute
```bash
# Windows (ICMP)
tracert 216.239.36.10

# Linux (TCP)
sudo tcptraceroute www.google.com

# Linux (UDP)
traceroute www.google.com
```

### Custom Python Footprinting Script
```bash
python3 website_footprinting.py
```

---

*End of Methodology — CEH Module 02: Footprinting and Reconnaissance*
