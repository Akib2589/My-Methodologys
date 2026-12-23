# CEH Module 13 — Hacking Web Servers: Detailed Methodology Cheat Sheet

Source: Module 13_ Hacking Web Servers.pdf
Module: Hacking Web Servers (Module 13 of CEH v12/AI-enhanced edition)

---

## 1. WEB SERVER CONCEPTS

### 1.1 Web Server Operations
A web server is a computer system that stores, processes, and delivers web pages to global clients via HTTP. A client initiates communication through HTTP requests; the server collects requested information from data storage/application servers and responds with an appropriate HTTP response. If the server cannot find the requested information, it generates an error message.

### 1.2 Components of a Web Server

| Component | Description |
|-----------|-------------|
| **Document Root** | Root file directory storing critical HTML files related to web pages of a domain name. Example: if URL is www.certifiedhacker.com/P-folio/index.html and document root is "certroot" in /admin/web, the server searches /admin/web/certroot/P-folio/index.html |
| **Server Root** | Top-level directory in directory tree where server configuration files, log files, and executable files are stored. Sub-directories: conf (configuration files), logs (access and error logs), cgi-bin (CGI scripts/server-side executables) |
| **Virtual Document Tree** | Storage on a different machine/disk after the original disk becomes full; case-sensitive; can provide object-level security |
| **Virtual Hosting** | Technique of hosting multiple domains/websites on the same server; resource sharing. Types: Name-based hosting, IP-based hosting, Port-based hosting |
| **Web Proxy** | Server located between web client and web server; all client requests pass through proxies to the web server; used to prevent IP blocking and maintain anonymity |

### 1.3 Widely Used Web Server Software
Apache, Microsoft IIS, Nginx, Google, Tomcat. Attackers usually target vulnerabilities in the software component and configuration errors to compromise web servers.

### 1.4 Common Goals Behind Web Server Hacking

| Goal Type | Examples |
|-----------|----------|
| **Financial/Technical** | Stealing credit-card details or other sensitive credentials via phishing; integrating server into botnet for DoS/DDoS; compromising a database; obtaining closed-source applications; hiding and redirecting traffic; escalating privileges |
| **Personal/Non-financial** | Pure curiosity; completing a self-set intellectual challenge; damaging the target organization's reputation |

### 1.5 Impact of Web Server Attacks
- Compromise of user accounts
- Website defacement
- Secondary attacks from the website (use compromised server to launch further attacks)
- Root access to other applications or server
- Data tampering (alter/delete data, replace with malware)
- Data theft (financial records, future plans, source code)
- Damage company reputation

### 1.6 Dangerous Security Flaws Affecting Web Server Security
- Failing to update the web server with latest patches
- Using the same system administrator credentials everywhere
- Allowing unrestricted internal and outbound traffic
- Running unhardened applications and servers
- Providing complete error messages with server version information
- Using outdated SSL/TLS encryption algorithms
- Using third-party plugins in the web application

### 1.7 Oversights That Can Compromise a Web Server
- Improper file and directory permissions
- Installing the server with default settings
- Unnecessary services enabled (content management, remote administration)
- Security conflicts with ease-of-use requirements
- Lack of proper security policy, procedures, maintenance
- Improper authentication with external systems
- Default accounts with default or no passwords
- Unnecessary default, backup, or sample files
- Misconfigurations in web server, OS, networks
- Bugs in server software, OS, web applications
- Misconfigured SSL certificates and encryption settings
- Administrative or debugging functions enabled/accessible on web servers
- Use of self-signed and default certificates
- Not using dedicated server for web services
- Granting excessive privileges to users/processes (failure of least privilege)

---

## 2. WEB SERVER SOFTWARE ARCHITECTURES AND VULNERABILITIES

### 2.1 Apache Web Server Architecture
Open-source HTTP server. Components:
- **HTTP Client**: Browser/software initiating requests to Apache
- **HTTP Server (Core)**: Core module handles HTTP(S) requests/responses; interfaces with mod_ssl, mod_rewrite, mod_proxy, mod_auth
  - mod_auth: Manages user authentication
  - mod_ssl: Provides SSL/TLS encryption
  - mod_rewrite: URL rewriting, customized URLs, redirection
  - mod_proxy: Proxy/gateway; forwards requests to other servers, load balancing
- **BMMTM Extensible Agent**: Intercepts HTTP(S) requests/responses; gathers transaction data for monitoring/performance analysis
- **Application Server**: Executes backend applications (PHP, Java, Python); generates dynamic content served by Apache

### 2.2 Apache Vulnerabilities

| Vulnerability | Description |
|---------------|-------------|
| HTTP response splitting | Improperly validated input allows injection of malicious headers into HTTP responses; can lead to XSS, cache poisoning, sensitive info disclosure |
| HTTP/2 DoS by memory exhaustion on endless continuation frames | Attackers send continuous HTTP/2 headers, causing excessive memory consumption and DoS |
| DoS in HTTP/2 with initial window size 0 | Attacker sets HTTP/2 initial window size to 0, blocking server from sending data; server waits indefinitely for window size updates |
| HTTP/2 stream memory not reclaimed right away on RST | Memory allocated for HTTP/2 stream not freed immediately upon stream reset (RST) frame; repeated create/reset causes memory exhaustion |
| Insecure default configuration | Insecure default admin credentials leading to remote code execution (RCE) |
| Improper authorization | Improper authorization mechanisms in server's core components; faulty authorization checks allow unauthorized access or privilege escalation |
| DNS rebinding in import functionality | Inadequate input validation in Apache Allura import functionality; allows manipulation of DNS responses to access internal services |
| Environment variable injection | Improper handling of environment variables (e.g., ZEPPELIN_INTP_CLASSPATH_OVERRIDES in Apache Zeppelin); injection of malicious code/commands leading to arbitrary code execution |
| Code injection | Improper certificate validation in FTP_TLS connections of Apache Airflow; injection of sensitive configuration/malicious code during database connection setup leading to RCE |
| Improper certificate validation | Improper certificate validation in FTP_TLS connections of Apache Airflow; MITM attacks via intercepted/manipulated FTP traffic |
| Cross-site scripting (XSS) | Improper input handling allowing XSS via malicious scripts injected into log entries (Apache Airflow task instance logs) |
| Path-traversal vulnerability | Improper limitation of pathname to restricted directory in Apache OFBiz; access to files/directories outside intended directory; arbitrary code execution or sensitive info access |
| SQL injection | Improper neutralization of special elements in SQL commands of Apache Submarine Server Core; arbitrary SQL queries leading to unauthorized access/data retrieval/modification |

### 2.3 IIS Web Server Architecture
IIS = Internet Information Services (Microsoft). Supports HTTP, HTTPS, FTP, FTPS, SMTP, NNTP. Uses HTML for UI and compiled Visual Basic code for request processing.

**Components:**
- Protocol listeners (HTTP.sys)
- World Wide Web Publishing Service (WWW service)
- Windows Process Activation Service (WAS)

**How IIS Components Function:**
1. Client HTTP request intercepted by HTTP.sys
2. HTTP.sys communicates with WAS to collect data from ApplicationHost.config (root IIS configuration file)
3. WAS raises request for configuration info (site, application pool) to ApplicationHost.config, sent to WWW Service
4. WWW Service uses config info to configure HTTP.sys
5. WAS initiates a worker process for the application pool
6. Worker processes the request; response returned to HTTP.sys
7. Client browser receives response

IIS depends on DLLs working with main server process (inetinfo.exe) for content indexing, server-side scripting, web-based printing.

### 2.4 IIS Vulnerabilities

| Vulnerability | Description |
|---------------|-------------|
| Trust boundary violation vulnerability | Inadequate separation of privilege boundaries; unauthenticated entity accesses restricted functionality in Telerik Report Server; unauthorized server operations manipulation |
| Authentication bypass vulnerability | Issues in authentication implementation; insecure endpoint allows unauthenticated access to restricted server functionality; circumvent authentication, execute arbitrary code |
| CRLF cross-site scripting vulnerability | Misconfigurations in SiteMinder Web Agent for IIS Web Server; execute arbitrary JavaScript in client's browser |
| CCURE passwords exposed to administrators | Improper handling/logging of sensitive info in Microsoft IIS hosting C•CURE 9000 Web Server; access logs to retrieve Windows credentials |
| Arbitrary file path access vulnerability | Default configuration of Aquaforest TIFF Server improperly restricts access to file paths; access, enumerate, traverse directories/files; bypass authentication |
| Windows IIS server elevation of privilege vulnerability | Improper handling of specific user requests in Windows IIS server; unauthorized access, take control of system |
| File and directory permissions vulnerability | Incorrect default permissions in Hitachi JP1/Performance Management software on Windows; manipulate files/directories unauthorizedly |
| TYPO3 XSS vulnerability | Unfiltered use of server environment variable PATH_INFO in GeneralUtility::getIndpEnv() of TYPO3 CMF; inject malicious HTML into uncached pages |
| MailEnable vulnerability | Improper handling of file paths; authenticated mail users add files with unsanitized content in public folders; arbitrary code execution |
| XSS in password manager vulnerability | Improper neutralization of user-controllable input within /isapi/PasswordManager.dll ResultURL parameter; inject malicious scripts, steal sensitive info |

### 2.5 Nginx Web Server Architecture
High-performance scalable web server, reverse proxy, load balancer. Master-worker architecture; single-threaded, event-driven, asynchronous, non-blocking model.

**Components:**
- **Master Process**: Reads/validates config files; creates/binds/closes sockets; manages worker processes; administrative tasks
- **Worker Processes**: Handle client requests (accept connections, read/write data, communicate with upstream servers); single-threaded, non-blocking I/O, handle 1000+ connections simultaneously
- **Proxy Cache**: Stores copies of requested content; reduces backend load; speeds responses
  - Cache Loader: Loads cache metadata into memory at startup
  - Cache Manager: Periodically checks cache for expired content; removes old/unused entries
- **Web Server**: Handles HTTP requests; serves static content; forwards dynamic content to application servers
- **Application Server**: Processes client requests via server-side scripts/applications; delivers dynamic content
- **Memcache**: Caching layer; stores data in memory for rapid retrieval; reduces database queries

### 2.6 Nginx Vulnerabilities

| Vulnerability | Description |
|---------------|-------------|
| NULL pointer dereference in HTTP/3 | NULL pointer dereference in Nginx's QUIC module handling HTTP/3 requests; worker processes terminate; crafted requests cause DoS or potential RCE |
| Server-side request forgery (SSRF) vulnerability | SSRF in upload link feature of mintplex-labs/anything-llm; host malicious website; internal port scanning, access non-public web apps, arbitrary file deletion, local file inclusion |
| Remote code execution vulnerability | Exposed configuration settings via Nginx-UI; RCE, privilege escalation, info disclosure |
| Improper certificate validation | Improper validation of user input in Import Certificate feature of Nginx-UI; arbitrary file writes |
| SQL injection vulnerability | Improper neutralization of special SQL elements; unsanitized user-controlled parameters appended to queries; arbitrary SQL queries, unauthorized access, data breaches |
| Unauthenticated private keys access | Reliance on .htaccess for security, which fails on Nginx servers not supporting .htaccess; read private keys by accessing site on server not supporting .htaccess |
| Excessive memory usage and CPU exhaustion in HTTP/2 | Improper memory handling and excessive CPU usage in HTTP/2 requests; flood server with HTTP/2 requests to consume memory/CPU |
| OS command injection in nginxWebUI | Improper handling of file arguments in upload feature; manipulate file arguments to inject and execute OS commands remotely |
| Default file permissions vulnerability | Nginx Management Suite sets default file permissions allowing authenticated modification of sensitive files; modify sensitive files on Nginx Instance Manager and Nginx API Connectivity Manager |

---

## 3. WEB SERVER ATTACK TECHNIQUES

### 3.1 DNS Server Hijacking
Attacker compromises a DNS server and changes its mapping settings to redirect toward a rogue DNS server that redirects user requests to attacker's fake site. When user enters legitimate URL, settings redirect to attacker's fake site.

### 3.2 DNS Amplification Attack
Attackers exploit recursive DNS queries for DDoS on victim's DNS server.

**Steps:**
1. Attacker instructs compromised hosts (bots) to make DNS queries in the network.
2. Compromised hosts spoof victim's IP address and send DNS query requests to primary DNS server in victim's TCP/IP settings.
3. If requested DNS mapping doesn't exist on victim's primary DNS server, server forwards requests to root server; root forwards to .com or TLD namespaces; repeats recursively until victim's primary DNS server resolves mapping.
4. Primary DNS server sends DNS mapping response to victim's IP address (bots use victim's IP). Replies to copious DNS mapping requests from bots result in DDoS on victim's DNS server.

### 3.3 Directory Traversal Attacks
Exploitation of HTTP through which attackers access restricted directories and execute commands outside web server's root directory by manipulating a URL. Attackers use dot-dot-slash (../) sequence to access restricted directories outside root directory. Trial-and-error method to navigate outside root directory. Web server vulnerable if it accepts browser input data without proper validation.

### 3.4 Website Defacement
Unauthorized changes to content of a single web page or entire website, changing visual appearance. Hackers break into web servers and alter hosted website by injecting code (images, popups, text). May replace entire website. Methods: MySQL injection. Defaced pages expose visitors to propaganda/misleading information; can infect visitors' computers by making website vulnerable to virus attacks.

### 3.5 Web Server Misconfiguration
Configuration weaknesses in web infrastructure exploitable for attacks (directory traversal, server intrusion, data theft).

**Misconfigurations:**
- Verbose debug/error messages
- Anonymous or default users/passwords
- Sample configuration and script files
- Remote administration functions
- Unnecessary services enabled
- Misconfigured/default SSL certificates

**Examples:** Viewable server status page (detailed info about current hosts/requests), verbose error messages (php.ini), directory browsing enabled (web.config), unrestricted file uploads (web shells → RCE), missing root location in Nginx (directory listings/default config exposure), direct use of user input in variables without sanitization (injection attacks).

### 3.6 HTTP Response-Splitting Attack
Web-based attack where attacker tricks server by injecting new lines into response headers with arbitrary code. Adds header response data into input field so server splits response into two responses. Exploits input validation vulnerabilities. XSS, CSRF, SQL injection are examples.

**Process:** Attacker sends clinically constructed request header altering single request to appear as two requests by adding header response data into input field. Web server responds to each request. Attacker passes malicious data to vulnerable application; application includes data in HTTP response header. Attacker controls first response to redirect user to malicious website; browser discards other responses.

### 3.7 Web Cache Poisoning Attack
Damages reliability of intermediate web cache source. Attacker swaps cached content for random URL with infected content. Users of web cache source unknowingly use poisoned content. Attacker forces web server's cache to flush actual content and sends specially crafted request to store in cache. All users of that web server cache receive malicious content until servers flush cache. Possible if web server/application have HTTP response-splitting flaws.

### 3.8 SSH Brute Force Attack
SSH runs on TCP port 22; creates encrypted SSH tunnel between two hosts to transfer unencrypted data over insecure network. Attacker scans entire SSH server using bots (port scan on TCP 22) to identify vulnerabilities. Brute-force attack obtains login credentials for unauthorized SSH tunnel access. Compromised SSH credentials used to transmit malware/exploitation to victims undetected. Tools: Nmap, Ncrack (Linux platform).

### 3.9 FTP Brute Force with AI
AI-powered technologies enhance/automate brute-force attempts. Example ChatGPT prompt: "Attempt FTP login on target IP 10.10.1.11 with hydra using usernames and passwords from wordlists"
Output: `hydra -L/usr/share/wordlists/ftp-usernames.txt -P /usr/share/wordlists/ftp-passwords.txt ftp://10.10.1.11`
- hydra: command to execute Hydra tool
- -L: file containing list of usernames
- -P: file containing list of passwords
- ftp://10.10.1.11: protocol and target IP

### 3.10 HTTP/2 Continuation Flood Attack
Exploits handling of HTTP/2 CONTINUATION frames to exhaust target Apache server. Headers too large for single HEADERS frame divided into multiple frames; initial portion in HEADERS frame, remaining in CONTINUATION frames.

**How it works:**
1. Attacker establishes TCP connection with target Apache server.
2. Attacker sends legitimate HEADERS frame (headers for request; more headers follow in CONTINUATION frames).
3. Apache server allocates memory/resources to process frame.
4. Instead of completing header sequence (END_HEADERS flag), attacker sends several CONTINUATION frames (additional header data yet to be obtained).
5. For each CONTINUATION frame, server allocates additional memory/processing resources; server waits for header sequence completion.
6. As CONTINUATION frames increase, server memory/CPU overwhelmed → resource exhaustion.
7. Apache server exhausts memory/processing capacity → slows down, crashes, or becomes unresponsive.

### 3.11 Frontjacking Attack
Web server attack where attacker injects/manipulates front-end components (scripts, HTML elements) to hijack user interface/interactions. Targets poorly configured Nginx reverse proxy servers in shared hosting; combines CRLF injection, HTTP request header injection, XSS. Exploits flaws in reverse proxy config (improper sanitization of $uri and $document_uri variables) to inject new host header; hijacks execution flow of front-end reverse proxy; replaces accessed backend server with attacker-controlled server. Allows displaying malicious content, redirecting users to fake websites, executing reflected XSS and phishing payloads, injecting harmful scripts.

**How it works:**
1. Attacker creates HTTP request containing CRLF characters in URI to inject malicious host header; sends to vulnerable reverse proxy server.
2. Vulnerable reverse proxy accepts request containing malicious host header injected via CRLF injection.
3. Reverse proxy processes injected host header; routes request to attacker-controlled server instead of legitimate backend server.
4. Attacker-controlled server responds with malicious content (phishing pages, malware, harmful scripts).

### 3.12 Web Server Password Cracking
Targets: SMTP and FTP servers, web shares, SSH tunnels, web form authentication. Methods: social engineering, spoofing, phishing, Trojan horse/virus, wiretapping, keystroke logging.

**Password Cracking Techniques:**
| Technique | Description |
|-----------|-------------|
| **Guessing** | Most common; attacker guesses possible passwords manually or with automated tools/dictionaries. People use pets' names, loved ones' names, license plate numbers, DOB, weak passwords ("QWERTY", "password", "admin") |
| **Dictionary attack** | Predefined file with word combinations; automated program enters words one at a time. Less effective if password includes special characters/symbols. Less time-consuming than brute-force |
| **Brute-force attack** | Tests all possible character combinations (A-Z, 0-9, a-z). Useful for one-word/two-word passwords. Complex passwords may take months/years |
| **Hybrid attack** | Combines dictionary + brute-force; uses symbols and numbers; more powerful than above |

### 3.13 DoS/DDoS Attacks on Web Servers
Floods targets with copious fake requests so target stops functioning, unavailable to legitimate users. Targets high-profile web servers (bank servers, credit-card payment gateways, root name servers).

**Services targeted to consume web server resources:**
- Network bandwidth
- Server memory
- Application exception handling mechanism
- CPU usage
- Hard-disk space
- Database space

### 3.14 Man-in-the-Middle (MITM) Attack
Attacker accesses sensitive info by intercepting/altering communications between end user and web server. Intruder intercepts/modifies messages exchanged between user and web server by eavesdropping or intruding into connection. Steals sensitive user info (online banking details, usernames, passwords). Attacker lures victim to connect to web server by pretending to be a proxy; if victim accepts, all communication passes through attacker.

### 3.15 Phishing Attacks
Attacker sends email containing malicious link; tricks user into clicking. Clicking redirects user to fake website appearing similar to legitimate website. Attacker hosts address on web servers. Victim enters sensitive info (usernames, passwords, bank account details, SSN); data divulged to attacker. Attacker may establish session with legitimate website using stolen credentials to perform malicious operations.

### 3.16 Web Application Attacks
Poorly coded web application deployed on web server may provide path to compromise web server security.

| Attack | Description |
|--------|-------------|
| SSRF | Exploits unsafe use of functions; sends crafted requests to internal/backend servers; backend believes request made by web server (same network); responds with stored data |
| Parameter/Form Tampering | Manipulates parameters exchanged between client and server to modify application data (user credentials, permissions, price, quantity) |
| Cookie Tampering | Cookie sent from client to server modified; tools help modify persistent and non-persistent cookies |
| Unvalidated Input and File Injection | Supplying unvalidated input or injecting files into web application |
| Session Hijacking | Exploits, steals, predicts, negotiates real valid web session's control mechanism to access authenticated parts |
| SQL Injection | Injects malicious code into strings passed to SQL server for execution |
| Directory Traversal | Exploits HTTP to access restricted directories and execute commands outside web server's root directory via URL manipulation |
| DoS | Terminates operations of website/server; makes unavailable to intended users |
| XSS | Injects HTML tags or scripts into target website |
| Buffer Overflow | Floods application with excess data beyond storage space; application crashes or exhibits vulnerable behavior |
| CSRF | Exploits trust of authenticated user to pass malicious code/commands to web server |
| Command Injection | Alters web page content using HTML code; identifies form fields lacking valid constraints |
| Source Code Disclosure | Typographical errors in scripts or misconfiguration (failure to grant executable permissions); access to database credentials and secret keys |

---

## 4. WEB SERVER ATTACK METHODOLOGY

### 4.1 Methodology Stages

| Stage | Description |
|-------|-------------|
| **1. Information Gathering** | Collect as much information as possible about target web server; analyze to find lapses in security mechanisms |
| **2. Web Server Footprinting** | Gather info about security aspects using tools/techniques; determine remote access capabilities, ports, services, security aspects |
| **3. Website Mirroring** | Copy website and content onto another server for offline browsing; view detailed structure of website |
| **4. Vulnerability Scanning** | Find vulnerabilities and misconfigurations using automated vulnerability scanners |
| **5. Session Hijacking** | Identify current session of client; take complete control over user session |
| **6. Web Server Passwords Hacking** | Use password-cracking methods (brute-force, hybrid, dictionary) to crack web server's password |

### 4.2 Information Gathering
Collect as much info as possible about target server using tools/techniques. Search Internet, newsgroups, bulletin boards. Tools:

| Tool | Source | Description |
|------|--------|-------------|
| **who.is** | https://who.is | Performs whois lookup functions; domain whois search, whois IP lookup, whois database search for domain registration/availability info |
| **Whois Lookup** | https://whois.domaintools.com | Whois lookup |
| **Whois** | https://www.whois.com | Whois lookup |
| **Domain Dossier** | https://centralops.net | Domain info gathering |
| **Subdomain Finder** | https://pentest-tools.com | Find subdomains |

Extract: domain name, IP address, autonomous system number.

### 4.3 Information Gathering from Robots.txt File
Website owner creates robots.txt to list files/directories web crawler should index. Poorly written robots.txt can cause complete indexing of website files/directories. If confidential files/directories indexed, attacker easily obtains passwords, email addresses, hidden links, membership areas. Attacker types URL/robots.txt in browser to view file; can download robots.txt using Wget tool.

### 4.4 Web Server Footprinting / Banner Gathering
Gather system-level data: account details, OSs, software versions, server names, database schema details. Telnet utility can footprint web server (server name, type, OS, running applications). Tools: httprecon, Uniscan, Netcraft.

**Footprinting Tools:**

| Tool | Source | Description |
|------|--------|-------------|
| **Netcat** | https://netcat.sourceforge.net | Networking utility reading/writing data across TCP/IP connections; back-end tool; network debugging/exploration |
| **Telnet** | https://learn.microsoft.com | Client-server protocol; probes HTTP servers to determine server field in HTTP response header; lacks encryption/authentication |
| **httprecon** | https://www.computec.ch | Advanced web server fingerprinting; banner-grabbing, status code enumeration, header ordering analysis |
| **Uniscan** | https://sourceforge.net | Versatile server fingerprinting; ping, traceroute, nslookup; static, dynamic, stress checks; automated Bing/Google searches |
| **Netcraft** | https://www.netcraft.com | Web server footprinting |
| **ID Serve** | https://www.grc.com | Web server fingerprinting |
| **Nmap** | https://nmap.org | Network scanning |
| **Ghost Eye** | https://github.com | Web server footprinting |
| **Skipfish** | https://code.google.com | Web application security scanner |

**Netcat banner grabbing commands (example www.moviescope.com):**
```
nc –vv www.moviescope.com 80          # press Enter
GET / HTTP/1.0                         # press Enter twice
```

**Telnet banner grabbing (host on HTTP TCP 80):**
```
telnet www.moviescope.com 80           # press Enter; blank screen appears
GET / HTTP/1.0                         # press Enter twice
```

**httprecon header analysis test cases:**
- Legitimate GET request for existing resource
- Exceedingly long GET request (URI >1024 bytes)
- Common GET request for non-existing resource
- Common HEAD request for existing resource
- Enumeration with OPTIONS (allowed)
- HTTP method DELETE (usually not permitted)
- HTTP method TEST (not defined)
- Protocol version HTTP/9.8 (does not exist)
- GET request including attack patterns (e.g., : ../ and %%)
Note: For complete coverage of information gathering, refer to Module 02: Footprinting and Reconnaissance.

### 4.5 Web Server Footprinting with AI
Example ChatGPT prompt: "Perform webserver footprinting on target IP 10.10.1.22"
Output command:
```
nmap -SV 10.10.1.22 && whatweb 10.10.1.22 && nikto -h 10.10.1.22
```
- Nmap -sV: version detection of services on open ports
- WhatWeb: identifies websites/technologies used
- Nikto -h: web server scanner for dangerous files/CGIs, outdated server software, security issues

**Web Server Footprinting using Netcat with AI:**
Prompt: "Perform webserver footprinting on target IP 10.10.1.22 with netcat"
```
nc -v 10.10.1.22 80
HEAD / HTTP/1.1
Host: 10.10.1.22
```

### 4.6 IIS Information Gathering Using Shodan
Shodan search filters for IIS servers:
```
http.title:"IIS"                              # Any IIS server
Ssl:"Company Inc." http.title:"IIS"           # IIS servers with SSL certs issued to company
Ssl.cert.subject.CN:"company.in" http.title:"IIS"  # IIS servers with CN company.in
http.title:"IIS Windows Server" country:"US" # IIS servers in US
http.title:"IIS7" port:80                     # IIS7 servers on port 80
http.title:"IIS7" net:"[IP_address]/24"       # IIS7 servers in IP range
```
Additional filters:
- http.title:"IIS7" — identifies IIS v7 servers
- http.title:"IIS Windows Server" — targets IIS on Windows
- http.title:"Internet Information Services" — broad search for any IIS servers

Attackers review results for IP addresses, open ports, running services, version details; click individual results for HTTP headers, SSL certificates, metadata; use Shodan export (CSV/JSON).

### 4.7 Abusing Apache mod_userdir to Enumerate User Accounts
Apache mod_userdir module allows access to user directories using URIs formatted as /~username/. Use Nmap to identify valid usernames for brute-forcing/targeted phishing.

**Enumerating User Accounts from Apache Server:**
1. Initial Scan: `nmap -p80 --script http-userdir-enum [target]` — uses default wordlist usernames.lst at /nselib/data/
2. Customized Scan: `nmap -p80 --script http-userdir-enum --script-args userdir.users=[Wordlist].txt [target]`
3. Bypass Detection: `nmap -p80 --script http-brute --script-args http.useragent="[User_Agent]" [target]`

### 4.8 Enumerating Web Server Information Using Nmap
Nmap + NSE scripts extract info from target web server.

| Purpose | Command |
|---------|---------|
| Discover virtual domains with hostmap | `nmap --script hostmap-bfk [host]` |
| Detect vulnerable server using TRACE method | `nmap --script http-trace -p80 localhost` |
| Harvest email accounts | `nmap --script http-google-email [host]` |
| Enumerate users | `nmap -p80 --script http-userdir-enum localhost` |
| Detect HTTP TRACE | `nmap -p80 --script http-trace [host]` |
| Check WAF/IPS protection | `nmap -p80 --script http-waf-detect --script-args="http-waf-detect.uri=/testphp.vulnweb.com/artists.php,http-waf-detect.detectBodyChanges" www.modsecurity.org` |
| Fingerprint a WAF | `nmap --script=http-waf-fingerprint -p80,443 [host]` |
| Enumerate common web applications | `nmap --script http-enum -p80 [host]` |
| Obtain robots.txt | `nmap -p80 --script http-robots.txt [host]` |

**Additional Nmap commands:**
- `nmap -sV -O -p [target IP address]`
- `nmap -sV --script http-enum [target IP address]`
- `nmap [target IP address] -p 80 --script=http-frontpage-login`
- `nmap --script http-passwd --script-args http-passwd.root=/ [target IP address]`

### 4.9 Finding Default Credentials of Web Server
Administrative interfaces publicly accessible; credentials often default. Techniques:
1. Consult administrative interface documentation for default passwords
2. Use Metasploit's built-in database to scan server
3. Use online resources: cirt.net, FortyPoundHead.com
4. Attempt password-guessing and brute-forcing attacks

**Default password resources:**
| Resource | Source |
|----------|--------|
| cirt.net | https://cirt.net/passwords — lookup database for default passwords, credentials, ports |
| FortyPoundHead | https://www.fortypoundhead.com |
| Default Password | https://www.defaultpassword.com |
| Default Password Info | https://default-password.info |
| Router Passwords | https://www.routerpasswords.com |

Default credentials grant access to administrative interface, compromising web server and allowing exploitation of main web application.

### 4.10 Finding Default Content of Web Server
Common default contents/functionalities attackers identify:
- Administrators debug and test functionality (configuration info, runtime state)
- Sample functionality to demonstrate common tasks (sample scripts/pages with vulnerabilities)
- Publicly accessible powerful functions (web archives deployed over same HTTP port; Metasploit for scanning default passwords, uploading backdoors, command-shell access)
- Server installation manuals (configuration and installation info)

**Tool:** Nikto2 (https://cirt.net) — vulnerability scanner to identify potential vulnerabilities in web applications and web servers; identifies default contents.

### 4.11 Directory Brute Forcing
When web server receives request for directory: returns default resource (index.html), returns error (403), or returns directory listing. Directory listings may have: improper access controls, unintentional access to web root.

**Tools:** Dirhunt, Sitechecker Website Directory Scanner.

| Tool | Source | Description |
|------|--------|-------------|
| **Dirhunt** | https://github.com | Web crawler optimized for searching/analyzing directories; finds results if server has "index of" mode; detects directories with false 404 errors, directories with empty index file |

**Directory Brute Forcing with AI:**
Prompt: "Perform a directory traversal on target url https://certifiedhacker.com"
Output:
```
gobuster dir -u https://certifiedhacker.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```
- gobuster dir: directory/file brute-forcing command
- -u: target URL
- -w: wordlist for directory/file brute-forcing

### 4.12 Vulnerability Scanning
Identify vulnerabilities and misconfigurations in target web server/network. Use sniffing techniques to obtain network traffic data (active systems, services, applications). Automated tools: Acunetix Web Vulnerability Scanner.

| Tool | Source | Description |
|------|--------|-------------|
| **Acunetix WVS** | https://www.acunetix.com | Scans websites, detects vulnerabilities; checks SQL injections, XSS; advanced pen testing tools; security audit/compliance reports (AcuSensor Technology); tests web forms, password-protected areas, CAPTCHA, SSO, 2FA; detects application languages, web server types, smartphone-optimized sites; crawls HTML5, SOAP, AJAX; scans network services and port scanning |
| OpenText Fortify WebInspect | https://www.opentext.com | Vulnerability scanning |
| Tenable.io | https://www.tenable.com | Vulnerability scanning |
| ImmuniWeb | https://www.immuniweb.com | Vulnerability scanning |
| Invicti | https://www.invicti.com | Vulnerability scanning |

**Nginx Vulnerability Scanning using Nginxpwner** (https://github.com):
Python-based tool identifying common misconfigurations/vulnerabilities on Nginx web servers (misconfigured HTTP methods, improper file permissions, outdated software versions, insecure default settings).

**Steps:**
1. `nano /tmp/pathlist` — create temp file with potential URL paths (from crawling); save (CTRL+X)
2. `python3 nginxpwner.py [target_URL] /tmp/[pathlist]` — execute script with target URL and path file
3. Analyze output for potential vulnerabilities/misconfigurations

### 4.13 Finding Exploitable Vulnerabilities
Public vulnerability repositories: Packet Storm (https://packetstormsecurity.com), Exploit Database (https://www.exploit-db.com).

**Finding Exploitable Web Server Vulnerabilities Using Exploit Database:**
1. Visit Exploit Database website
2. Use search bar with keywords (e.g., "Apache", "IIS", "nginx")
3. Filter results: Type: Webapps; Platform: Windows/Linux; Date: date range
4. Analyze results (vulnerability description, affected version, exploit type)
5. Review exploit details (exploit code, description, references)
6. Verify vulnerability against target versions/configurations
7. Download and test exploits in target environment

**Finding Exploitable Vulnerabilities with AI:**
Prompt: "Identify OS and services running on the target 10.10.1.19 and then install and launch the searchsploit to find out the possible exploits associated with OS and services identified"
Output:
```
sudo apt-get update && sudo apt-get install nmap -y && nmap -SV-0 10.10.1.19 -oX nmap_scan.xml && sudo apt-get install exploitdb -y && searchsploit-nmap nmap_scan.xml
```
- Updates package repo, installs nmap
- nmap -SV-0: service-version detection without OS detection; saves XML
- Installs exploitdb (searchsploit utility)
- searchsploit-nmap nmap_scan.xml: searches exploits for identified OS/services

### 4.14 Session Hijacking
Valid session IDs can be sniffed to gain unauthorized access to web server and snoop data. Techniques: session token prediction, session replay, session fixation, sidejacking, XSS. Capture valid session cookies and IDs in established sessions.

**Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| **Burp Suite** | https://portswigger.net | Web security testing tool; hijacks session IDs in established sessions; Sequencer tool tests randomness of session tokens; predict next possible session ID token |
| JHijack | https://sourceforge.net | Session hijacking tool |
| Ettercap | https://www.ettercap-project.org | Session hijacking tool |
Note: For complete coverage, refer to Module 11: Session Hijacking.

### 4.15 Web Server Password Hacking
Techniques: password guessing, dictionary attacks, brute-force attacks, hybrid attacks, precomputed hashes, rule-based attacks, distributed network attacks, rainbow attacks. Automated tools: Hashcat, THC Hydra, Ncrack.

| Tool | Source | Description |
|------|--------|-------------|
| **Hashcat** | https://hashcat.net | Multi-OS/platform cracker; multi-hash (MD4, 5; SHA-224, 256, 384, 512; RIPEMD-160; etc.); multi-device cracking. Attack modes: straight, combination, brute force, hybrid dict+mask, hybrid mask+dict |
| **THC Hydra** | https://github.com | Parallelized login cracker; numerous protocols: Asterisk, AFP, Cisco AAA, Cisco auth, Cisco enable, CVS, Firebird, FTP, HTTP-FORM-GET/POST, HTTP-GET, HTTP-HEAD, HTTP-POST, HTTP-PROXY, HTTPS-FORM-GET/POST, HTTPS-GET, HTTPS-HEAD, HTTPS-POST, HTTP-Proxy, ICQ, IMAP, IRC, LDAP, Memcached, MongoDB, MSSQL, MySQL, NCP, NNTP, Oracle Listener, Oracle SID, Oracle, PC-Anywhere, PC-NFS, POP3, Postgres, Radmin, RDP, Rexec, Rlogin, Rsh, RTSP, SAP R/3, SIP, SMB, SMTP, SMTP Enum, SNMP v1+v2+v3, SOCKS5, SSH v1+v2, SSH key, Subversion, TeamSpeak, Telnet, VMware-Auth, VNC, XMPP |
| Ncrack | https://nmap.org | Password cracking |
| Rainbow crack | https://project-rainbowcrack.com | Rainbow table cracking |
| Wfuzz | http://www.edge-security.com | Web application password cracking |
| Wireshark | https://www.wireshark.org | Packet analysis |

### 4.16 Using Application Server as a Proxy
Web servers configured for forwarding/reverse HTTP proxy used by attackers to:
- Attack third-party systems on Internet
- Connect to arbitrary hosts on organization's internal network
- Connect back to other services running on proxy host itself

Attackers use GET and CONNECT requests to use vulnerable web servers as proxies to connect to/obtain info from target systems.

### 4.17 Path Traversal via Misconfigured NGINX Alias
Exploit misconfiguration in nginx.conf involving improper alias directive usage. Vulnerability when alias directive used without trailing slash:
```
location /i {
    alias /data/w3/images/;
}
```
Lack of trailing slash allows URL manipulation to access directories/files outside designated Webroot; appending "../" traverses filesystem to restricted areas, exposing sensitive data/system files.

**Exploiting with Kyubi** (https://github.com):
Python-based tool identifying/exploiting path-traversal vulnerabilities in Nginx from misconfigured alias directives; automates testing URL paths.

```
kyubi -v [target_URL]
```
Kyubi recursively brute forces URL path to detect/list potentially exposed files/directories. Exploitation leads to data theft, website defacement, total web server compromise.

### 4.17 Web Server Attack Tools

| Tool | Source | Description |
|------|--------|-------------|
| **Immunity's CANVAS** | https://www.immunityinc.com | Hundreds of exploits, automated exploitation system, exploit development framework; client-side exploitation, privilege escalation, HTTP tunneled privilege escalation, remote kernel exploitation, backdoor technology, advanced web attack technology |
| OpenVAS | https://www.openvas.org | Vulnerability scanning |
| THC Hydra | https://github.com | Password cracking |
| HULK DoS | https://github.com | DoS attack tool |
| MPack | https://sourceforge.net | Web server attack tool |

---

## 5. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### Information Gathering
```
who.is lookup: https://who.is
whois.domaintools.com lookup
centralops.net Domain Dossier
```

### Robots.txt
```
View: http://[target]/robots.txt
Download: wget [target]/robots.txt
```

### Banner Grabbing
```
nc –vv [target] 80
GET / HTTP/1.0   (press Enter twice)

telnet [target] 80
GET / HTTP/1.0   (press Enter twice)
```

### Shodan IIS Filters
```
http.title:"IIS"
http.title:"IIS7" port:80
http.title:"IIS7" net:"[IP]/24"
Ssl.cert.subject.CN:"company.in" http.title:"IIS"
```

### Nmap Web Server Enumeration
```
nmap -sV -O -p [target]
nmap -sV --script http-enum [target]
nmap --script hostmap-bfk [host]
nmap -p80 --script http-userdir-enum [target]
nmap -p80 --script http-waf-detect [target]
nmap --script=http-waf-fingerprint -p80,443 [host]
nmap -p80 --script http-robots.txt [host]
```

### Apache mod_userdir Enumeration
```
nmap -p80 --script http-userdir-enum [target]
nmap -p80 --script http-userdir-enum --script-args userdir.users=[wordlist].txt [target]
nmap -p80 --script http-brute --script-args http.useragent="[UA]" [target]
```

### Directory Brute Forcing
```
gobuster dir -u [target_URL] -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

### FTP Brute Force (Hydra)
```
hydra -L [userlist.txt] -P [passlist.txt] ftp://[target_IP]
```

### SSH Brute Force
Tools: Nmap, Ncrack

### Nikto Web Server Scan
```
nikto -h [target]
```

### Nginxpwner Scan
```
nano /tmp/pathlist          # add URL paths
python3 nginxpwner.py [target_URL] /tmp/pathlist
```

### Path Traversal (Kyubi)
```
kyubi -v [target_URL]
```

### Searchsploit via Nmap (AI-generated)
```
sudo apt-get update && sudo apt-get install nmap -y && nmap -SV-0 [target] -oX nmap_scan.xml && sudo apt-get install exploitdb -y && searchsploit-nmap nmap_scan.xml
```

### Password Cracking (Hashcat)
Hashcat attack modes: straight, combination, brute force, hybrid dict+mask, hybrid mask+dict

---

## 6. COMPLETE WEB SERVER ATTACK METHODOLOGY SUMMARY

| Phase | Technique | Tools | Key Steps/Commands |
|-------|-----------|-------|-------------------|
| **Information Gathering** | whois lookup, domain/IP/ASN info | who.is, Whois Lookup, Whois, Domain Dossier, Subdomain Finder | Query domain registration, IP, ASN |
| **Robots.txt Recon** | View/download robots.txt | Browser, Wget | `wget [target]/robots.txt`; discover restricted files/directories |
| **Footprinting / Banner Grabbing** | Banner grabbing, header analysis | Netcat, Telnet, httprecon, Uniscan, Netcraft, ID Serve | `nc -vv [target] 80` + `GET / HTTP/1.0`; httprecon header test cases |
| **AI-Assisted Footprinting** | Nmap + WhatWeb + Nikto | ChatGPT, Nmap, WhatWeb, Nikto | `nmap -SV [target] && whatweb [target] && nikto -h [target]` |
| **IIS Recon** | Shodan search filters | Shodan | `http.title:"IIS"`, `http.title:"IIS7" port:80`, etc. |
| **User Enumeration** | Apache mod_userdir | Nmap (http-userdir-enum) | `nmap -p80 --script http-userdir-enum [target]` |
| **Web Server Enumeration** | NSE scripts | Nmap | hostmap-bfk, http-enum, http-waf-detect, http-robots.txt, etc. |
| **Default Credentials** | Documentation, Metasploit, online DBs, guessing | cirt.net, fortypoundhead.com, Metasploit | Check default password DBs |
| **Default Content** | Debug/test functionality, sample scripts, manuals | Nikto2 | Identify default contents |
| **Directory Brute Forcing** | Directory listing discovery | Dirhunt, gobuster | `gobuster dir -u [URL] -w [wordlist]` |
| **Vulnerability Scanning** | Misconfigurations, outdated software | Acunetix, Nginxpwner, OpenVAS | `python3 nginxpwner.py [URL] /tmp/pathlist` |
| **Finding Exploits** | Exploit DB search | Exploit-DB, searchsploit | Filter by type Webapps, platform, date; verify against target |
| **AI Exploit Search** | Nmap scan + searchsploit | nmap, exploitdb/searchsploit | `nmap -SV-0 [target] -oX scan.xml && searchsploit-nmap scan.xml` |
| **Session Hijacking** | Session token prediction, replay, fixation, sidejacking, XSS | Burp Suite (Sequencer), JHijack, Ettercap | Predict session ID; hijack established session |
| **Password Cracking** | Guessing, dictionary, brute-force, hybrid | Hashcat, THC Hydra, Ncrack, Rainbow crack, Wfuzz | `hydra -L users -P passes ftp://[target]` |
| **Proxy Abuse** | Forward/reverse HTTP proxy | Vulnerable web server | GET/CONNECT requests to pivot |
| **Path Traversal** | Nginx alias misconfiguration | Kyubi | `kyubi -v [target_URL]`; traverse with ../ |
| **DoS/DDoS** | Resource exhaustion | HULK DoS, botnets | Target bandwidth, memory, CPU, disk |
| **HTTP/2 Continuation Flood** | CONTINUATION frame exhaustion | Custom HTTP/2 client | Send HEADERS + multiple CONTINUATION frames without END_HEADERS |
| **DNS Hijacking/Amplification** | DNS compromise, spoofed queries | Botnets, DNS servers | Spoof victim IP; recursive DNS queries → DDoS |
| **Directory Traversal** | ../ URL manipulation | Browser, Dirhunt | Navigate outside web root |
| **Website Defacement** | MySQL injection, code injection | Web shells, injection tools | Replace website content |
| **HTTP Response Splitting** | CRLF injection in headers | Custom requests | Inject newlines into response headers |
| **Web Cache Poisoning** | Cache flush + crafted request | Custom requests | Poison cached content |
| **SSH Brute Force** | Port 22 scan + brute force | Nmap, Ncrack | Scan TCP 22; brute force credentials |

---

*End of Cheat Sheet — CEH Module 13: Hacking Web Servers*
