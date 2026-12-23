# CEH Module 10 — Denial of Service: Detailed Methodology Cheat Sheet

Source: Module_10_Denial-of-Service.pdf
Module: Denial of Service (Module 10 of CEH v12/AI-enhanced edition)

---

## 1. DOS/DDOS CONCEPTS

### 1.1 What Is a DoS Attack
A DoS attack is an attack on a computer or network that reduces, restricts, or prevents access to system resources for legitimate users. Attackers flood a victim's system with non-legitimate service requests or traffic to overload its resources and bring down the system, leading to unavailability of the victim's website or significantly reduced system/network performance.

**Goal:** Keep legitimate users from using the system (NOT to gain unauthorized access or corrupt data).

**Types of DoS attacks:**
- Flooding the victim's system with more traffic than it can handle
- Flooding a service (e.g., IRC) with more events than it can handle
- Crashing a TCP/IP stack by sending corrupt packets
- Crashing a service by interacting with it in an unexpected manner
- Hanging a system by causing it to go into an infinite loop

**DoS attack effects:**
- Consumption of resources (bandwidth, disk space, CPU time, data structures)
- Physical destruction or alteration of network components
- Destruction of programming and files

**Two target categories:**
- **Bandwidth attacks:** Overflow the network with high volume of traffic using existing network resources; deprive legitimate users.
- **Connectivity attacks:** Overflow a system with a large number of connection requests; consume all available OS resources to prevent processing of legitimate user requests.

### 1.2 What Is a DDoS Attack
A DDoS attack is a large-scale, coordinated attack on the availability of services on a victim's system or network resources, launched indirectly through many compromised computers (botnets) on the Internet.

**Primary victim:** The service under attack.
**Secondary victims:** The compromised systems used to launch the attack.

**Primary objective:** Gain administrative access on as many systems as possible. Attackers use a customized attack script to identify potentially vulnerable systems, then upload and run DDoS software on these systems at the chosen attack time.

**Why DDoS is popular:** Easy accessibility of exploit plans; negligible brainwork required; can quickly consume the largest hosts on the Internet.

### 1.3 How DDoS Attacks Work
1. Attacker initiates DDoS attack by sending a command to zombie agents (Internet-connected computers compromised through malware).
2. Zombie agents send connection requests to a large number of reflector systems with the **spoofed IP address of the victim**.
3. Reflector systems presume requests originate from the victim's machine.
4. Reflector systems send requested information (response to connection request) to the victim.
5. Victim's machine is flooded with unsolicited responses from several reflector computers simultaneously.
6. Result: reduced performance or complete shutdown of the victim's machine.

---

## 2. BOTNETS

### 2.1 Botnet Concepts
- **Bot:** Contraction of "robot"; software application that runs automated tasks over the Internet.
- **Botnet:** Contraction of "roBOT NETwork"; a group of computers infected by bots. As a hacking tool, composed of a huge network of compromised systems.
- A relatively small botnet of 1,000 bots has combined bandwidth larger than most corporate systems.

**Types of bots:** Internet bots, IRC bots (Cardinal, Sopel, Eggdrop, EnergyMech), chatter bots.

**Botnet uses:**
| Use | Description |
|-----|-------------|
| DDoS attacks | Generate DDoS attacks consuming victim's bandwidth; overload system resources; destroy network connectivity |
| Spamming | Use SOCKS proxy; harvest email addresses from web pages |
| Sniffing traffic | Observe data traffic entering compromised machine; collect credit card numbers, passwords; steal info from one botnet to use against another |
| Keylogging | Record keys typed; harvest account login info (e.g., PayPal) |
| Spreading new malware | Spread new bots |
| Installing advertisement add-ons | Perpetrate click fraud by automating clicks |
| Google AdSense abuse | Automate clicks on ads; increase click queue |
| Attacks on IRC chat networks (clone attacks) | Master agent instructs bots to link to thousands of clones within IRC network; flood the network |
| Manipulating online polls and games | Each botnet has unique address |
| Mass identity theft | Send large number of emails impersonating reputable organizations (e.g., eBay) |
| Credential stuffing | Automated login attempts using stolen credentials on wide variety of websites |
| Cryptocurrency mining | Install mining software on compromised machines; use processing power without owner knowledge |

### 2.2 Organized Cyber Crime: Organizational Chart
Hierarchical setup of cybercrime organization:
1. **Boss** — Business entrepreneur; does not commit crimes directly.
2. **Underboss** — Sets up C&C server and crimeware toolkit database to manage attack implementation and provide Trojans.
3. **Campaign managers** — Have affiliation networks for implementing attacks and stealing data.
4. **Resellers** — Sell stolen data.

Organized groups create and rent botnets; offer services from malware development to bank account hacking to massive DoS attacks for a price.

### 2.3 Botnet Setup Flow
1. Attacker sets up a bot C&C center.
2. Attacker infects a machine (bot) and compromises it.
3. Uses this bot to infect and compromise other vulnerable systems in the network, resulting in a botnet.
4. Bots (zombies) connect to C&C center and await instructions.
5. Attacker sends malicious commands to bots through C&C center.
6. Bots launch a DoS attack on a target server per attacker's instructions.

### 2.4 Scanning Methods for Finding Vulnerable Machines

| Method | Description |
|--------|-------------|
| **Random Scanning** | Infected machine probes IP addresses randomly in target network's IP range and checks vulnerability. On finding a vulnerable machine, hacks and infects it. Generates significant traffic. Propagation fast initially, slows as new IPs decrease. |
| **Hit-list Scanning** | Attacker collects list of potentially vulnerable machines, creates zombie army, scans the list. On finding vulnerable machine, installs malicious code and divides list in half; attacker scans one half, newly compromised machine scans the other. Repeats → exponential increase in compromised machines. |
| **Topological Scanning** | Uses info from infected machine to find new vulnerable machines. Infected host checks URLs in hard drive, shortlists URLs/targets, checks vulnerability. Accurate results; performance similar to hit-list scanning. |
| **Local Subnet Scanning** | Infected machine searches for new vulnerable machines in its local network (behind firewall) using info hidden in local addresses. Used in combination with other scanning mechanisms. |
| **Permutation Scanning** | Attackers share common pseudorandom permutation list of IP addresses (created using 32-bit block cipher + preselected key). If compromised during hit-list/local subnet scanning, list scanned from after point of compromised host. If during permutation scanning, restarts from random point. If already infected machine encountered, restarts from new random point. Stops when compromised host consecutively encounters predefined number of already infected machines and fails to find new targets. New permutation key generated for new scanning phase. Advantages: avoids reinfection; new targets scanned at random ensuring high scanning speed. |

### 2.5 Malicious Code Propagation Methods

| Method | Description |
|--------|-------------|
| **Central Source Propagation** | Attacker places attack toolkit on central source; copy transferred to newly discovered vulnerable system. Attacker instructs central source to transfer copy to newly compromised machine; attack tools automatically installed under management by scripting mechanism. Initiates new attack cycle. Uses HTTP, FTP, RPC protocols. |
| **Back-chaining Propagation** | Attacker places attack toolkit on their own system; copy transferred to newly discovered vulnerable system. Attack tools on attacking machine accept connection from compromised system and transfer file containing attack tools. Simple port listeners or full intruder-installed web servers using TFTP support back-channel file copy. |
| **Autonomous Propagation** | Attacking host itself transfers attack toolkit to newly discovered vulnerable system exactly at the time it breaks into that system (no external file source). |

---

## 3. DDOS CASE STUDIES

### 3.1 HOIC DDoS Case Study
**Tool:** High Orbit Ion Cannon (HOIC)
**Source:** https://sourceforge.net

**Attack flow:**
1. Anonymous hacker hosts HOIC DDoS attack tool on a web server they own or a compromised web server.
2. Hacker advertises HOIC DDoS attack tool on social networking sites or search engines (Twitter, Facebook, Google) with a malicious download link.
3. Users who want to perform DDoS download the HOIC tool by clicking the malicious download link; these users are termed "volunteers."
4. Volunteers connect via an IRC channel to the anonymous hacker and await instructions.
5. Hacker instructs volunteers to flood the target web server (e.g., PayPal, MasterCard, PAYBACK) with multiple requests.
6. Volunteers act accordingly.
7. Target server becomes overwhelmed and stops responding to requests from legitimate users.

### 3.2 HTTP/2 'Rapid Reset' DDoS Attack on Google Cloud
**Source:** https://cloud.google.com
**Date:** Late August to end of September 2023
**Peak:** 398 million requests per second (rps) — 7.5x larger than previous attack
**CVE:** CVE-2023-44487 (CVSS 7.5, high severity)

**Attack timeline:** Recorded late August, continued until end of September 2023. Peaked for 2-3 minutes with unexpected surge of TCP packets with RST (Reset) flags aiming to flood and reset the target server.

**Attack mechanism:**
- Novel "Rapid Reset" technique leveraging stream multiplexing (HTTP/2 feature).
- HTTP/2 multiplexing manages up to 100 live streams through a single TCP connection.
- Attackers initiated consecutive series of stream requests, all reset streams, causing significant disruption.

**Google's response:**
- Countered attack at perimeter of Google's network using edge capacity.
- Upgraded proxies and defense systems; provided same infrastructure to cloud customers via Application Load Balancer and Cloud Armor.
- Implemented additional mitigation strategies; collaborative response with other cloud providers and software maintainers using HTTP/2 protocol stack.
- Shared real-time threat intelligence and mitigation methods.
- Resulted in patches and mitigation techniques adopted by major infrastructure providers; coordinated responsible disclosure of new attack methodologies.

---

## 4. DOS/DDOS ATTACK CATEGORIES

### 4.1 Volumetric Attacks
Exhaust bandwidth within target network/service or between target network/service and rest of Internet to cause traffic blockage. Attack magnitude measured in **bits per second (bps)**.

**Target protocols:** NTP, DNS, SSDP (stateless, no built-in congestion avoidance).

**Two types of bandwidth depletion attacks:**
1. **Flood attack:** Zombies send large volumes of traffic to victim's systems to exhaust bandwidth.
2. **Amplification attack:** Attacker/zombies transfer messages to a broadcast IP address; amplifies malicious traffic consuming victim's bandwidth.

**Volumetric attack techniques:**
- UDP flood attack
- ICMP flood attack
- Ping of Death (PoD) attack
- Smurf attack
- Pulse wave attack
- Zero-day attack
- Malformed IP packet flood attack
- Spoofed IP packet flood attack
- NTP amplification attack

### 4.2 Protocol Attacks
Prevent access by consuming resources other than bandwidth, such as connection state tables. Exhaust resources on target or specific device between target and Internet (load balancers, firewalls, application servers). No new connections allowed because device waits for existing connections to close/expire. Magnitude measured in **packets per second (pps)** or **connections per second (cps)**.

**Protocol attack techniques:**
- SYN flood attack
- Fragmentation attack
- Spoofed session flood attack
- ACK flood attack
- SYN-ACK flood attack
- ACK and PUSH ACK flood attack
- TCP connection flood attack
- TCP state exhaustion attack
- RST attack
- TCP SACK panic attack

### 4.3 Application Layer Attacks
Exploit vulnerabilities in application layer protocol or application itself to prevent legitimate users from accessing application. Do not require as much bandwidth as protocol/volumetric DDoS. Application layer/resources consumed by opening connections and leaving them open. Difficult to detect and mitigate. Magnitude measured in **requests per second (rps)**.

**Application layer attack techniques:**
- HTTP flood attack
- Slowloris attack
- UDP application layer flood attack
- DDoS extortion attack

**Application layer flood attack goals:**
- Flood web applications with legitimate user traffic
- Disrupt service to specific system/person (e.g., blocking user access through repeated invalid login attempts)
- Jam application database connection by crafting malicious SQL queries

**Buffer overflow in application layer:** Sends excessive data to application that shuts it down or forces data to run on host system. Crashes vulnerable system remotely by sending excessive traffic. Can execute arbitrary code on remote system. Sending too much data overwrites data controlling the program, enabling hacker to run their code.

---

## 5. DETAILED ATTACK TECHNIQUES

### 5.1 UDP Flood Attack
Attacker sends spoofed UDP packets at very high packet rate to remote host on random ports of target server using a large source IP range. Flooding causes server to repeatedly check for nonexistent applications at ports. Legitimate applications become inaccessible; attempts return ICMP "Destination Unreachable" packet. Consumes network resources and bandwidth until network goes offline.

### 5.2 ICMP Flood Attack
Attackers send large volumes of ICMP echo request packets to victim's system directly or through reflection networks. Packets signal victim's system to reply; large traffic saturates bandwidth of victim's network connection; overwhelmed system stops responding to legitimate TCP/IP requests.

### 5.3 Ping of Death (PoD) Attack
Attacker attempts to crash, destabilize, or freeze target system/service by sending malformed or oversized packets using a simple ping command.
- Example: Packet of 65,538 bytes exceeds RFC 791 IP size limit of 65,535 bytes.
- Reassembly process on receiving system may cause crash.
- Attacker's identity easily spoofed; needs only target's IP address.

### 5.4 Smurf Attack
Attacker spoofs source IP address with victim's IP address and sends large number of ICMP ECHO request packets to an IP broadcast network. All hosts on broadcast network respond to received ICMP ECHO requests. Responses sent to victim's machine (spoofed IP), causing significant traffic and ultimately crashing victim's machine.

### 5.5 Pulse Wave DDoS Attack
Latest type of DDoS attack. Attack pattern is periodic (not continuous). Attack is huge, consuming entire bandwidth of target networks. Attackers send highly repetitive strain of packets as pulses every 10 min; attack session lasts approximately an hour or several days. A single pulse (300 Gbps or more) is enough to crowd a network pipe. Recovery difficult or impossible.

### 5.6 Zero-Day DDoS Attack
DDoS vulnerabilities without patches or effective defensive mechanisms. Until victim identifies threat actor's attack strategy and deploys patch, attacker blocks all victim's resources and may steal data. No versatile approach to protect networks from this attack.

### 5.7 NTP Amplification Attack
NTP synchronizes time across networks. Attacker uses botnet to send large UDP packets through spoofed IP (mimicking victim's real IP) to NTP server. Often initiated through NTP server with monlist command enabled. Each UDP packet triggers request to NTP server via monlist, producing large response packets. Server responds to spoofed IP immediately. Victim's IP flooded with large responses → network congestion, service disruption, exhaustion of bandwidth/memory/power.

**Steps to retrieve monlist from an NTP server:**
```bash
nmap -sU -pU:123 -Pn -n --script=ntp-monlist [target]
```
Nmap provides a list of public and private clients that have communicated with the NTP server.

### 5.8 SYN Flood Attack
Attacker sends large number of SYN requests to target server with fake source IP addresses. Creates incomplete TCP connections using up network resources.

**Normal TCP three-way handshake:**
1. Client sends TCP SYN request packet to server.
2. Server sends SYN/ACK in response.
3. Client sends ACK to complete session setup.

**SYN flood mechanics:**
1. Attacker sends fake TCP SYN request to target server.
2. Server sends SYN/ACK in response.
3. Client never sends ACK response → server waits to complete connection.
4. Host tracks partially open connections in "listen queue" for at least 75 s.
5. When queue is full, system cannot open new connections until entries dropped via handshake timeouts.
6. Attacker can fill connection table even without spoofing source IP.

**SYN-ACK Flood Attack:** Similar to SYN flood, but attacker exploits second stage of three-way handshake by sending large number of SYN-ACK packets to target machine.

**ACK and PUSH ACK Flood Attack:** During active TCP session, attackers send large amount of spoofed ACK and PUSH ACK packets to target machine, making it non-functional.

### 5.9 Fragmentation Attack
Destroys victim's ability to reassemble fragmented packets by flooding with TCP or UDP fragments, resulting in reduced performance.
- Attacker sends large number of fragmented (1500+ byte) packets to target web server with relatively small packet rate.
- Packets usually uninspected as they pass through routers, firewalls, IDS/IPS (protocol allows fragmentation).
- Reassembly and inspection consume excessive resources.
- Content in packet fragments randomized by attacker → reassembly/inspection consume more resources → system crashes.

### 5.10 Spoofed Session Flood Attack
Attackers create fake/spoofed TCP sessions carrying multiple SYN, ACK, RST or FIN packets. Used to bypass firewalls and perform DDoS attacks against target networks, exhausting network resources.

**Types:**
- **Multiple SYN-ACK Spoofed Session Flood Attack:** Fake session with multiple SYN and multiple ACK packets, along with one or more RST or FIN packets.
- **Multiple ACK Spoofed Session Flood Attack:** Fake session skipping SYN packets; uses only multiple ACK packets along with one or more RST or FIN packets. Firewalls mostly use SYN packet filters, so DDoS detection rate is very low.

### 5.11 HTTP GET/POST Attack
HTTP clients (web browsers) connect to web server through HTTP to send HTTP requests (GET or POST). Attackers exploit these requests.

**HTTP GET attack:** Attacker uses time-delayed HTTP header to hold HTTP connection and exhaust web-server resources. Never sends full request to target server. Server retains connection and waits → inaccessible to legitimate users. Network parameters appear healthy while service unavailable.

**HTTP POST attack:** Attacker sends HTTP requests with complete headers but incomplete message body to target web server/application. Server waits for rest of body → web server/application unavailable to legitimate users.

**Sophisticated layer-7 attack:** Does not use malformed packets, spoofing, or reflection. Requires less bandwidth than other attacks. Compels server to allocate maximum resources to serve attack, denying legitimate users.

**HTTP flood attack subtypes:**
- **Single-Session HTTP Flood Attack:** Exploits HTTP 1.1 vulnerabilities to bombard target with multiple requests in a single HTTP session.
- **Single-Request HTTP Flood Attack:** Multiple HTTP requests from a single HTTP session concealed within a single HTTP packet. Allows anonymity and invisibility.
- **Recursive HTTP GET Flood Attack:** Attacker poses as legitimate user performing legitimate actions; collects list of pages/images and appears to go through them while stealthily flooding. Recursive GET + HTTP flood = extreme damage.
- **Random Recursive GET Flood Attack:** Tweaked version for forums, blogs, sequential pages. Uses random numbers from valid page range to pose as legitimate user; sends new GET request each time. Target bombarded with large number of GET requests.

### 5.12 Slowloris Attack
Layer-7 DDoS attack tool to take down web infrastructure. Uses perfectly legitimate HTTP traffic.
- Attacker sends **partial HTTP requests** to target web server/application.
- Target server opens multiple connections and waits for requests to complete.
- Requests remain incomplete → maximum concurrent connection pool filled → additional connection attempts denied.

### 5.13 UDP Application Layer Flood Attack
UDP-based application layer protocols used for flooding target networks:
- Character Generator Protocol (CHARGEN)
- Simple Network Management Protocol Version 2 (SNMPv2)
- Quote of the Day (QOTD)
- Remote procedure call (RPC)
- SSDP
- Connection-less Lightweight Directory Access Protocol (CLDAP)
- Trivial File Transfer Protocol (TFTP)
- Network Basic Input/Output System (NetBIOS)
- NTP
- Quake Network Protocol
- Steam Protocol
- Voice over Internet Protocol (VoIP)

### 5.14 Multi-Vector Attack
Attacker uses combinations of volumetric, protocol, and application layer attacks to take down target system/service. Quickly changes from one form (e.g., SYN packets) to another (layer 7). Launched through one vector at a time or multiple vectors in parallel to confuse IT department, diverting resources and focus.

### 5.15 Peer-to-Peer Attack
Exploits bugs in peer-to-peer servers to initiate DDoS. Exploits flaws in networks using Direct Connect (DC++) protocol for file exchange between IM clients. Does not use botnets. Attacker instructs clients of large P2P file sharing hubs to disconnect from P2P network and connect to victim's website. Several thousand computers aggressively attempt to connect to target website → performance drop. Easy to identify based on signatures.

### 5.16 Permanent DoS (PDoS) Attack
Also known as phlashing. Purely targets hardware, causes irreversible damage; victim must replace/reinstall hardware. Exploits security flaws in device to allow remote administration on management interfaces (printers, routers, networking devices). Quicker and more destructive than conventional DoS; works with limited resources (unlike DDoS with zombies).

**PDoS via "bricking":** Attacker sends emails, IRC chats, tweets, or videos with fraudulent content for hardware updates. Hardware updates modified/corrupted with vulnerabilities or defective firmware. Victim clicks link/pop-up referring to fraudulent hardware update; installs it; attacker attains complete control over victim's system.

### 5.17 TCP SACK Panic Attack
Remote attack vector crashing target Linux machine by sending SACK packets with malformed maximum segment size (MSS). Exploits integer overflow vulnerability in Linux Socket Buffer (SKB) leading to kernel panic.

**Mechanics:**
- Linux uses TCP SACK; sender informed about packets successfully acknowledged by receiver; sender retransmits only unacknowledged packets.
- Socket buffer (linked-list) stores data until acknowledged/received; max 17 segments.
- Acknowledged packets instantly deleted from linked data structure.
- Attacker sends specially designed SACK packets in sequence with MSS set to lowest value (48 bytes).
- Lowest MSS increases number of TCP segments needing retransmission.
- Socket buffer exceeds 17-segment limit → integer overflow → kernel panic → DoS.
- Works against containers and VMs (vulnerability in kernel stack).

### 5.18 Distributed Reflection DoS (DRDoS) Attack
Also known as "spoofed" attack. Uses multiple intermediary and secondary machines contributing to DDoS against target. Exploits TCP three-way handshake vulnerability.

**Participants:** Attacker machine, intermediary victims (zombies), secondary victims (reflectors), target machine.

**Process:**
1. Attacker commands intermediary victims (zombies) to send stream of packets (TCP SYN) with primary target's IP as source IP to non-compromised machines (secondary victims/reflectors).
2. Reflectors establish connection with primary target.
3. Reflectors send huge volume of traffic (SYN/ACK) to primary target.
4. Primary target discards SYN/ACK packets (did not send SYN).
5. Reflectors wait for ACK from primary target; assuming packet lost, resend SYN/ACK until timeout.
6. Target machine flooded with heavy traffic from reflector machines.
7. Combined bandwidth of reflector machines overwhelms target machine.
8. Difficult/impossible to trace attacker; secondary victims appear to attack target directly.

---

## 6. DDOS ATTACK TOOLS

| Tool | Source | Description |
|------|--------|-------------|
| **ISB (I'm so bored)** | https://sourceforge.net | Software utility for launching DDoS on target network. Performs HTTP, UDP, TCP, ICMP flood attacks. Provides one-click access to network commands (WHOIS, netstat, traceroute, ping) to discover target. |
| **UltraDDOS-v2** | https://sourceforge.net | DDoS tool with simple GUI; enter target IP, port number, number of packets to transmit. |
| **High Orbit Ion Cannon (HOIC)** | https://sourceforge.net | DDoS attack tool (used in case study). |
| **Low Orbit Ion Cannon (LOIC)** | https://sourceforge.net | DDoS attack tool. |
| **HULK** | https://github.com | DDoS attack tool. |
| **Slowloris** | https://github.com | Layer-7 DDoS tool using partial HTTP requests. |
| **UFONet** | https://ufonet.03c8.net | DDoS attack tool. |
| **Packet Flooder Tool** | https://www.netscantools.com | Packet flooding tool. |

---

## 7. DDOS DETECTION TECHNIQUES

| Technique | Description |
|-----------|-------------|
| **Activity Profiling** | Based on average packet rate for network flow (consecutive packets with similar header info: IP addresses, ports, transport protocols). Attack indicated by: increase in activity levels among network flow clusters; increase in overall number of distinct clusters (DDoS). Entropy calculation measures randomness in activity levels; entropy increases under attack. Clustering packet flows with similar characteristics overcomes huge traffic volume problem. |
| **Sequential Change-Point Detection** | Network traffic filtered by IP addresses, port numbers, protocols; traffic flow data stored in graph (traffic flow rate vs time). Change-point detection algorithms isolate changes in traffic statistics/flow rate caused by attacks. Uses cumulative sum (CUSUM) algorithm to identify/locate DoS attacks; calculates deviations in actual vs expected local average in traffic time series. Identifies typical scanning activities of network worms. |
| **Wavelet-Based Signal Analysis** | Analyzes network traffic in terms of spectral components; divides incoming signals into various frequencies; analyzes each frequency component separately. Analyzing each spectral window's energy reveals anomalies. Normal traffic is low-frequency; during attack, high-frequency components increase. Filters anomalous traffic flow from background noise. |

---

## 8. COMPLETE DOS/DDOS ATTACK METHODOLOGY SUMMARY

| Phase | Technique/Category | Tools | Key Steps/Commands |
|-------|-------------------|-------|-------------------|
| **Recon** | Botnet recruitment & scanning | Customized attack scripts | Identify vulnerable systems; random/hit-list/topological/local subnet/permutation scanning |
| **Propagation** | Malicious code propagation | Central source, back-chaining, autonomous | HTTP/FTP/RPC (central source); TFTP (back-chaining); direct transfer (autonomous) |
| **C&C Setup** | Botnet command & control | C&C server, crimeware toolkit | Underboss sets up C&C server; zombies await instructions |
| **Volumetric** | UDP flood | ISB, UltraDDOS-v2, HOIC, LOIC | Spoofed UDP packets at high rate to random ports; large source IP range |
| **Volumetric** | ICMP flood | ISB, HOIC, LOIC | Large volumes of ICMP echo requests directly or via reflection |
| **Volumetric** | Ping of Death | ping command | Send malformed/oversized packet (65,538 bytes > 65,535 RFC limit) |
| **Volumetric** | Smurf | — | Spoof source IP = victim IP; ICMP ECHO to broadcast network |
| **Volumetric** | Pulse wave | — | Repetitive packet pulses every 10 min; 300 Gbps+ per pulse |
| **Volumetric** | NTP amplification | Nmap, botnet | `nmap -sU -pU:123 -Pn -n --script=ntp-monlist [target]` |
| **Protocol** | SYN flood | ISB, HOIC, LOIC | Fake SYN requests with fake source IP; fill listen queue (75s timeout) |
| **Protocol** | SYN-ACK flood | — | Large number of SYN-ACK packets to exhaust resources |
| **Protocol** | ACK/PUSH ACK flood | — | Spoofed ACK and PUSH ACK packets during active TCP session |
| **Protocol** | Fragmentation | — | Fragmented 1500+ byte packets; randomized content; exhaust reassembly |
| **Protocol** | Spoofed session flood | — | Multiple SYN-ACK or multiple ACK + RST/FIN packets; bypass firewalls |
| **Application** | HTTP GET/POST flood | HULK, HOIC, LOIC | Time-delayed HTTP headers; incomplete message body; hold connections |
| **Application** | HTTP flood subtypes | HULK | Single-session, single-request, recursive GET, random recursive GET |
| **Application** | Slowloris | Slowloris | Partial HTTP requests; fill concurrent connection pool |
| **Application** | UDP app layer flood | — | CHARGEN, SNMPv2, QOTD, RPC, SSDP, CLDAP, TFTP, NetBIOS, NTP, Quake, Steam, VoIP |
| **Multi-vector** | Multi-vector | — | Combine volumetric + protocol + layer 7; switch vectors rapidly |
| **P2P** | Peer-to-peer | — | DC++ exploits; instruct P2P clients to connect to victim site |
| **PDoS** | Permanent DoS | — | Bricking via fraudulent hardware updates; corrupted firmware |
| **Kernel** | TCP SACK panic | — | SACK packets with MSS=48 bytes; exceed 17-segment socket buffer; kernel panic |
| **Reflection** | DRDoS | — | Zombies send SYN with target IP as source to reflectors; reflectors flood target |
| **Extortion** | RDDoS | — | Ransom note; sample DDoS; demand payment in digital currency |
| **Case Study** | HOIC DDoS | HOIC | Host tool on web server; advertise via social media; volunteers via IRC; flood target |
| **Case Study** | HTTP/2 Rapid Reset | — | Stream multiplexing exploit; consecutive reset streams; CVE-2023-44487 |

---

## 9. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### NTP Amplification Recon
```bash
nmap -sU -pU:123 -Pn -n --script=ntp-monlist [target]
```

### Ping of Death
```bash
# Send oversized packet (>65,535 bytes) to crash target
ping -l 65538 [target]     # Windows
ping -s 65538 [target]     # Linux
```

### TCP Three-Way Handshake (for SYN flood understanding)
```
Client → Server: SYN
Server → Client: SYN/ACK
Client → Server: ACK   (never sent in SYN flood)
```

### Botnet Scanning Methods
- Random scanning: probe IPs randomly in target range
- Hit-list scanning: collect list, divide in half, scan recursively
- Topological scanning: use URLs from infected host's hard drive
- Local subnet scanning: search behind firewall using local address info
- Permutation scanning: pseudorandom IP list via 32-bit block cipher

### Malicious Code Propagation
- Central source: HTTP/FTP/RPC toolkit distribution
- Back-chaining: TFTP-based back-channel file copy
- Autonomous: direct toolkit transfer at time of compromise

### DDoS Attack Tools (sources)
- ISB — https://sourceforge.net (HTTP, UDP, TCP, ICMP floods; WHOIS/netstat/traceroute/ping)
- UltraDDOS-v2 — https://sourceforge.net (GUI: target IP, port, packet count)
- HOIC — https://sourceforge.net
- LOIC — https://sourceforge.net
- HULK — https://github.com
- Slowloris — https://github.com
- UFONet — https://ufonet.03c8.net
- Packet Flooder Tool — https://www.netscantools.com

### Attack Magnitude Measurements
- Volumetric: bits per second (bps)
- Protocol: packets per second (pps) or connections per second (cps)
- Application layer: requests per second (rps)

---

*End of Cheat Sheet — CEH Module 10: Denial of Service*
