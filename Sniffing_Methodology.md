# CEH Module 08 — Sniffing: Detailed Methodology Cheat Sheet

Source: CEH_Module 08_Sniffing.pdf
Module: Sniffing (Module 8 of CEH v12/AI-enhanced edition)

---

## 1. SNIFFING CONCEPTS

### 1.1 Network Sniffing
Packet sniffing = monitoring and capturing all data packets passing through a given network using software or hardware.

**Hub vs Switch:**
- **Hub:** Transmits line data to each port; no line mapping; traffic on a segment passes through all hosts; sniffing is straightforward.
- **Switch:** Looks at MAC address of each frame; sends data only to the required port; maintains CAM table mapping MAC addresses to ports.

**Promiscuous Mode:** Sniffing programs turn off the Ethernet NIC filter that prevents the host from seeing other stations' traffic. The NIC accepts all packets, not just those addressed to the machine.

**Sniffable data:** passwords, account information, syslog traffic, router configuration, DNS traffic, email traffic, web traffic, chat sessions, FTP passwords, SMTP/POP/IMAP traffic, HTTP Basic auth, telnet authentication, SQL database, SMB, NFS, FTP traffic.

**Packet capture scope:** A sniffer can capture data packets only from within a given subnet (cannot sniff packets from another network).

### 1.2 How a Sniffer Works
- Computer on LAN has two addresses: MAC address (stored on NIC) and IP address.
- Ethernet protocol uses MAC addresses to transfer data while building data frames.
- Data link layer uses Ethernet header with destination MAC address (not IP).
- Network layer maps IP to MAC via ARP cache. If no entry, ARP broadcast request goes out; target responds with MAC address; source caches it.

**Shared Ethernet:** Single bus; all hosts receive all packets; machines discard frames not addressed to them; sniffer ignores this rule and accepts all frames. Passive and difficult to detect.

**Switched Ethernet:** Switch maintains MAC-to-port table; delivers packets only to destined machine; promiscuous mode does not work by default.

### 1.3 Types of Sniffing

| Type | Description |
|------|-------------|
| **Passive Sniffing** | Sends no packets; only captures/monitors packets flowing in the network. Works in common collision domain (hub environments). Stealthy; difficult to detect. |
| **Active Sniffing** | Actively injects traffic into a switched LAN to sniff around it. Also called sniffing through a switch. Easy to detect. |

**Passive sniffing methods:**
1. Compromising physical security — plug laptop into network, capture sensitive info.
2. Using a Trojan horse — install Trojan with in-built sniffing capability on victim machine.

**Active sniffing techniques:**
1. MAC flooding
2. DNS poisoning
3. ARP poisoning
4. DHCP attacks
5. Switch port stealing
6. Spoofing attack

### 1.4 How an Attacker Hacks a Network Using Sniffers (6 Steps)
1. **Discover switch** — Connect system/laptop to a port on the appropriate switch.
2. **Determine network information** — Use network discovery tools to learn topology.
3. **Identify victim machine** — Analyze topology to pick target.
4. **ARP spoofing** — Send fake/spoofed ARP messages.
5. **Divert traffic** — All traffic from victim's computer redirected to attacker's computer (MITM).
6. **Extract sensitive info** — Read passwords, usernames, credit card details, PINs from packets.

### 1.5 Protocols Vulnerable to Sniffing

| Protocol | Port | Vulnerability |
|----------|------|---------------|
| Telnet | 23 | No encryption; plaintext keystrokes, usernames, passwords |
| Rlogin | — | No encryption; plaintext remote login |
| HTTP | 80 | User data transferred in plaintext |
| SNMP | 161/162 | SNMPv1/v2 no strong security; cleartext |
| SMTP | 25 | Cleartext email transmission |
| NNTP | 119 | No encryption |
| POP | 110 | Cleartext |
| FTP | 20/21 | No encryption; credentials sniffable with hashcat |
| IMAP | 143 | Inadequate security; cleartext credentials |
| TFTP | 69 | No authentication or encryption; UDP/IP |

### 1.6 Sniffing in the Data Link Layer (OSI Layer 2)
- Data link layer = second OSI layer; encodes/decodes packets into bits.
- Sniffers operate at data link layer; capture packets from this layer.
- Upper OSI layers unaware of sniffing at layer 2.

### 1.7 Hardware Protocol Analyzers
Device that interprets traffic passing over a network; captures signals without altering traffic; captures packets, decodes, analyzes per predetermined rules; shows individual data bytes; more data without drops during overload; wide network connection options (LAN, WAN, wireless, telco); accurate timestamps; expensive.

| Analyzer | Source | Description |
|----------|--------|-------------|
| Xgig 1000 32/128 G FC & 25/50/100 GE Analyzer | https://www.viavisolutions.com | 8G/16G/32G/128G FC and 10/25/50/100 GE; inline capture/analysis; inline jamming (error injection); analog pass-through adapter |
| SierraNet M1288 | https://www.teledynelecroy.com | Ethernet/FC test platform; up to 256GB recording buffers; full wire transmission rates |

**Additional hardware protocol analyzers:** PTW60, P5551A PCIe 5.0 Protocol Exerciser, Voyager M4x, N2X N5540A Agilent Protocol Analyzer, Xgig 16-Lane PCI Express 4.0 Chassis.

### 1.8 SPAN Port
Switched Port Analyzer (SPAN) = Cisco switch feature, also known as "port mirroring." Monitors network traffic on one or more ports. SPAN port receives a copy of every packet passing through the switch. Source ports = monitored/mirrored ports; destination port = port where analyzer studies packets. Can monitor multiple ports or all ports of a VLAN simultaneously.

### 1.9 Wiretapping
Monitoring telephone/Internet conversations by a third party. Attacker connects listening device (hardware/software/both) to the circuit between two targets.

**Wiretapping methods:**
1. Official tapping of telephone lines
2. Unofficial tapping of telephone lines
3. Recording the conversation
4. Direct line wiretap
5. Radio wiretap

**Types:**
- **Active Wiretapping:** MITM attack; monitor, record, alter, or inject data into communication.
- **Passive Wiretapping:** Snooping/eavesdropping; monitor and record traffic.

### 1.10 Lawful Interception (LI)
Legally intercepting data communication between two endpoints for surveillance on traditional telecom, VoIP, data, multiservice networks. Carried out by law enforcement agencies (LEAs). Solution components: tap/access switch, E-Detective (ED) systems (decode/reconstruct intercepted traffic using POP3, IMAP, SMTP, P2P, FTP, telnet), Centralized Management Server (CMS).

---

## 2. MAC ATTACKS

### 2.1 MAC Address Structure
- 48 bits split into two 24-bit sections.
- First 24 bits = Organizationally Unique Identifier (OUI) — manufacturer ID.
- Next 24 bits = NIC specific — adapter serial number.
- 12-digit hexadecimal, divided into groups.
- Example: D4-BE-D9-14-C8-29 → D4BED9 = Dell Inc., 14C829 = adapter serial.

### 2.2 CAM Table
Content Addressable Memory table; dynamic fixed-size table storing MAC addresses on physical ports + VLAN parameters.

| VLAN | MAC Address | Type | Learn | Age | Ports |
|------|-------------|------|-------|-----|-------|
| 255 | 00:d3:ad:34:12:3g | Dynamic | Yes | 0 | Gi5/2 |
| 5 | as:23:df:45:45:t6 | Dynamic | Yes | 0 | Gi2/5 |
| 5 | er:23:23:er:t5:e3 | Dynamic | Yes | 0 | Gi1/6 |

### 2.3 How CAM Works
1. Switch maintains connections between ports; CAM table tracks MAC address locations on switch ports.
2. Table is limited in size.
3. Machine A sends ARP request to switch; switch broadcasts ARP request to all hosts.
4. Target Machine B replies with ARP reply + MAC address.
5. CAM table stores MAC address + port.
6. Machine A forwards traffic to Machine B; Machine C cannot see traffic.

### 2.4 MAC Flooding
**Technique:** Compromises network switches; forces switch to act as a hub so attacker can sniff traffic.
**Mechanism:**
1. Switch CAM table stores MAC addresses of connected devices (fixed size).
2. Attacker sends numerous fake MAC addresses to the switch.
3. Once CAM table is full, further requests force switch into **fail-open mode**.
4. In fail-open mode, switch behaves like a hub — broadcasts incoming traffic through all ports.
5. Attacker sets NIC to promiscuous mode; accepts all traffic; sniffs easily.

**macof** — Unix/Linux tool, part of dsniff collection (https://monkey.org). Floods local network with random MAC and IP addresses; causes switches to fail open; floods switch CAM tables (131,000 per min) with forged MAC entries.

**macof usage:**
```bash
macof -i [interface]
```

### 2.5 Switch Port Stealing
**Technique:** Uses MAC flooding to sniff packets.
**Steps:**
1. Attacker floods switch with forged gratuitous ARP packets with target MAC as source and attacker's MAC as destination.
2. Race condition between attacker's flooded packets and target host packets occurs.
3. Switch constantly changes MAC-to-port binding between two different ports.
4. If attacker is fast enough, directs packets intended for target host toward attacker's switch port.
5. Attacker steals target host's switch port; sends ARP request to discover target host's IP.
6. On ARP reply, target host's switch port binding is restored; attacker can now sniff packets to target host.

**Example scenario:**
| Machine | MAC Address | IP Address | Port |
|---------|-------------|------------|------|
| Host A | aa-bb-cc-dd-ee-ff | 10.0.0.1 | Port A |
| Host B | bb-cc-dd-ee-ff-gg | 10.0.0.2 | Port B |
| Host C | cc-dd-ee-ff-gg-hh | 10.0.0.3 | Port C |

**Spoofed state:** Host C (attacker) spoofs Host B's MAC (bb-cc-dd-ee-ff-gg) and IP (10.0.0.2); switch forwards all packets destined for Host B to Host C via Port C.

---

## 3. DHCP ATTACKS

### 3.1 How DHCP Works
1. Client broadcasts DHCPDISCOVER/SOLICIT request asking for DHCP configuration.
2. DHCP-relay agent captures client request and unicasts it to DHCP servers.
3. DHCP server unicasts DHCPOFFER/ADVERTISE (contains client's and server's MAC addresses).
4. Relay agent broadcasts DHCPOFFER/ADVERTISE in client's subnet.
5. Client broadcasts DHCPREQUEST/REQUEST asking server for configuration.
6. DHCP server sends unicast DHCPACK/REPLY with IP configuration and information.

### 3.2 DHCPv4/v6 Message Types

| DHCPv4 | DHCPv6 | Description |
|--------|--------|-------------|
| DHCPDiscover | Solicit | Client broadcast to locate DHCP servers |
| DHCPOffer | Advertise | Server to client with configuration parameters |
| DHCPRequest | Request/Confirm/Renew/Rebind | Client requesting offered parameters, confirming, or extending lease |
| DHCPAck | Reply | Server to client with committed network address |
| DHCPRelease | Release | Client to server relinquishing network address |
| DHCPDecline | Decline | Client indicating network address already in use |
| DHCPInform | Information Request | Client asking for local configuration parameters |
| N/A | Relay-Forward | Relay agent sending relay-forward to servers |
| N/A | Relay-Reply | Server sending relay-reply to relay agent |
| DHCPNAK | N/A | Server indicating client's network address notion is incorrect or lease expired |

### 3.3 IPv4 DHCP Packet Format Fields

| Field | Octets | Description |
|-------|--------|-------------|
| Opcode | 1 | Message type: "1" = client, "2" = server |
| Hardware Address Type | 1 | IANA hardware type (e.g., "1" = 10 Mb Ethernet) |
| Hardware Address Length | 1 | Hardware address length in octets |
| Hops | 1 | Count of relay agents forwarding message |
| Transaction ID (XID) | 4 | Random number to associate request/response |
| Seconds | 2 | Seconds since client began address acquisition |
| Flags | 2 | Broadcast flag if client cannot receive unicast |
| Client IP Address (CIADDR) | 4 | Client IP if it can respond to ARP requests |
| Your IP Address (YIADDR) | 4 | Address assigned by DHCP server |
| Server IP Address (SIADDR) | 4 | Server's IP address |
| Gateway IP Address (GIADDR) | 4 | DHCP relay agent IP address |
| Client Hardware Address (CHADDR) | 16 | Hardware address of client |
| Server Name (SNAME) | 64 | Optional server hostname |
| File Name | 128 | BOOTP client's boot image filename |
| DHCP Options | Variable | DHCP options |

### 3.4 DHCP Starvation Attack
**Attack:** Floods DHCP server with numerous DHCP requests; uses all available IP addresses; server cannot issue more IPs → DoS; valid users cannot obtain/renew IPs.
**Method:** Attacker broadcasts DHCP requests with spoofed MAC addresses using tools: Yersinia, Hyenae, Gobbler.

**DHCP Starvation Tools:**
| Tool | Source |
|------|--------|
| Yersinia | https://sourceforge.net — takes advantage of weaknesses in network protocols like DHCP; performs DHCP starvation attack |
| dhcpStarvation.py | https://github.com |
| Metasploit | https://www.metasploit.com |
| Hyenae | https://sourceforge.net |
| DHCPig | https://github.com |

### 3.5 Rogue DHCP Server Attack
**Attack:** Attacker introduces rogue DHCP server (not under admin control); impersonates legitimate server; offers IP addresses and network info to clients; acts as default gateway; clients become MITM victims.
**Steps:**
1. Attacker exhausts legitimate DHCP server's IP address space (DHCP starvation).
2. Rogue server responds to clients' DHCP discovery requests.
3. Client accepts first response (rogue if it responds faster).
4. Rogue server assigns client's default gateway as attacker's IP address.
5. All client traffic reaches attacker's IP first; attacker captures and forwards to real gateway.
6. Client thinks everything functions correctly; difficult to detect.

**DHCP Attack Tools:** mitm6, Ettercap, Gobbler.

---

## 4. ARP POISONING

### 4.1 What Is ARP
ARP = stateless TCP/IP protocol mapping IP network addresses to hardware (MAC) addresses used by data link protocol. Host machines use ARP to obtain MAC addresses. OS maintains ARP table (IP-to-MAC mappings) from ARP responses.

**ARP process:**
1. Source machine generates ARP request (source MAC, source IP, destination IP); sends to switch.
2. Switch reads source MAC, searches CAM table; updates/adds entries; broadcasts ARP request if not found.
3. Each device compares destination IP with its own.
4. Matching system replies with ARP reply packet.
5. Switch adds entry to MAC table, forwards reply to requester.
6. Requester updates ARP table with destination IP + MAC; communication begins.

### 4.2 ARP Spoofing Attack
**ARP spoofing:** Constructs forged ARP request/reply packets to overload a switch. ARP provides no means of verifying authenticity of responding device. Systems that haven't made ARP request can accept ARP replies. Attackers create malformed ARP replies with spoofed IP/MAC; victim blindly accepts into ARP table. Once ARP table flooded with spoofed replies, attacker intercepts all data from victim's machine. Also known as ARP poisoning. Intermediary for DoS, MITM, session hijacking.

**How ARP spoofing works:**
1. Legitimate user initiates session; switch broadcasts ARP request using recipient's IP; sender waits for MAC response.
2. Attacker eavesdropping on layer 2 broadcast domain responds to broadcast ARP request, spoofing intended recipient's IP address.
3. Attacker runs sniffer; turns NIC to promiscuous mode.
4. Attacker changes IP address to target computer's IP; forged ARP request/reply enters target ARP cache.
5. Target sends frames to attacker's computer; attacker modifies frames before forwarding to source (MITM).
6. Attacker can launch DoS by associating non-existent MAC to gateway IP; or sniff passively and forward to target.

**Threats of ARP poisoning:**
- Packet sniffing
- Session hijacking
- VoIP call tapping
- Manipulating data
- Man-in-the-Middle attack
- Data interception
- Connection hijacking
- Connection resetting
- Stealing passwords
- DoS attack

### 4.3 ARP Spoofing/Poisoning Tools

| Tool | Source | Description |
|------|--------|-------------|
| **arpspoof** | https://linux.die.net | Redirects packets from target host (or all hosts) on LAN intended for another host by forging ARP replies. Effective for sniffing on a switch. |

**arpspoof syntax:**
```bash
arpspoof -i [Interface] -t [Target Host]
```

**Usage:** Attacker issues arpspoof in both directions (being in the middle) to send ARP replies both ways.

**Additional ARP poisoning tools:** bettercap, Ettercap, RITM, ARP Spoofer, larp.

### 4.4 Habu
Source: https://github.com. Hacking toolkit providing commands for:
- ARP poisoning and sniffing
- DHCP discovery and starvation
- Subdomain identification
- Certificate cloning
- TCP analysis (ISN, flags)
- Username check on social networks
- Web technology identification

### 4.5 ARP Spoofing Detection Tools

| Tool | Source |
|------|--------|
| Capsa Portable Network Analyzer | https://www.colasoft.com — detects ARP poisoning and ARP flooding; locates attack source |
| Wireshark | https://www.wireshark.org |
| OpUtils | https://www.manageengine.com |
| netspionage | https://github.com |
| NetProbe | https://github.com |
| ARP-GUARD | https://arp-guard.com |

---

## 5. SPOOFING ATTACKS

### 5.1 MAC Spoofing/Duplicating
**MAC duplicating:** Spoofing a MAC address with a legitimate user's MAC address.
**Steps:**
1. Sniff network for MAC addresses of legitimate clients.
2. Retrieve MAC addresses of clients actively associated with switch port.
3. Spoof a MAC address with legitimate client's MAC address.
4. If successful, attacker receives all traffic destined for client.
5. Attacker gains network access and takes over identity of someone on the network.
**Note:** Can bypass wireless access points' MAC filtering.

**MAC Spoofing Technique — Windows 11:**

**Method 1 (NIC supports clone MAC address):**
1. Start → Control Panel → Network and Internet → Networking and Sharing Center.
2. Click Ethernet → Properties (Ethernet Status window).
3. Ethernet Properties → Configure → Advanced tab.
4. Under "Property," browse for "Network Address" and click it.
5. Under "Value," type new MAC address (without colons) and click OK.
6. Verify with `ipconfig/all` or `net config rdr` in command prompt.
7. Reboot or try Method 2.

**Method 2 (Registry):**
1. Win+R → `regedit`.
2. Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}`.
3. Four-digit sub keys (0000, 0001, 0002, etc.) represent network adapters.
4. Search for proper "DriverDesc" key to find desired interface.
5. Right-click sub key → add new string value "NetworkAddress" (REG_SZ) with new MAC.
6. Right-click "NetworkAddress" → Modify.
7. Enter new MAC in "Value data" → OK.
8. Disable/re-enable network interface or reboot.

**MAC Spoofing Tools:**
| Tool | Source |
|------|--------|
| MAC Address Changer | https://www.appsvoid.com — changes/spoofs MAC address; generates randomized MAC; restores original |
| SMAC | https://smac-tool.com |
| Technitium MAC Address Changer (TMAC) | https://technitium.com |
| Change MAC Address | https://lizardsystems.com |
| Mac Changer | https://github.com |
| AMC (Automatic MAC Address Spoofing Tool) | https://github.com |

### 5.2 IRDP Spoofing
**IRDP (ICMP Router Discovery Protocol):** Routing protocol allowing host to discover IP addresses of active routers on subnet by listening to router advertisement/solicitation messages.
**Attack:** Attacker adds default route entries on system remotely by spoofing router advertisement messages. IRDP requires no authentication; target host prefers attacker's default route over DHCP-provided route. Attacker sets preference level and lifetime high. Requires attacker on same network as victim.
**Windows behavior:** Checks router advertisements; if one entry and IP source within subnet, adds default route entry; otherwise ignores.

**IRDP Spoofing attacks:**
- **Passive Sniffing:** Spoof IRDP traffic to re-route outbound traffic of target hosts through attacker's machine.
- **MITM:** Attacker acts as proxy between victim and destination; modifies traffic.
- **DoS:** Adds wrong route entries to victim's routing table; wrong address causes DoS.

**Prevention:** Disable IRDP on hosts if OS permits.

### 5.3 VLAN Hopping
**VLAN Hopping:** Network attack to gain unauthorized access to resources on a VLAN; bypass network segmentation controls.
**Purpose:** Sniff traffic in other VLANs; steal passwords; modify/corrupt/delete data; install malicious code; spread viruses/Trojans/worms.

**Method 1: Switch Spoofing**
- Attacker connects rogue switch to network, tricks legitimate switch into creating trunk link.
- Traffic from multiple VLANs sent through rogue switch; attacker sniffs packet content.
- Successful only when legitimate switch configured to negotiate trunk, or interface in "dynamic auto," "dynamic desirable," or "trunk" mode.

**Method 2: Double Tagging**
- Attacker adds/modifies tags in Ethernet frame; frame contains two 802.1Q tags (inner + outer).
- Inner tag = VLAN tag of target switch; outer tag = native VLAN of attacker.
- Switch strips outer tag (same as native VLAN), forwards frame with inner tag on all trunk interfaces.
- Attacker jumps from native VLAN to victim's VLANs; sends traffic to other VLANs.
- Possible only if switch ports configured to use native VLANs.

### 5.4 STP Attack
**STP (Spanning Tree Protocol):** Used in LAN-switched networks to remove potential loops; ensures traffic follows optimized path. Switch appointed as root bridge; other switches connect via root port (closest to root bridge).
**BPDU:** Bridge Protocol Data Units; each has BID (Bridge Priority + MAC address). Default Bridge Priority = 32769.
**Attack:** Attacker introduces rogue switch with priority lower than any other switch → rogue switch becomes root bridge → attacker sniffs all network traffic.

---

## 6. DNS POISONING

### 6.1 DNS Poisoning Concepts
DNS = translates domain names to IP addresses using distributed DNS tables. DNS poisoning/spoofing = attacker tricks DNS server into believing it received authentic information when it hasn't. Attacker redirects victim to malicious server instead of legitimate server by manipulating DNS table entries; substitutes false IP address at DNS level. Victim connects to attacker's server without realizing; attacker compromises system and steals data.

### 6.2 DNS Poisoning Techniques

| Technique | Description |
|-----------|-------------|
| Intranet DNS Spoofing | On switched LAN with ARP poisoning; attacker sniffs DNS request ID; sends malicious reply before actual DNS server |
| Internet DNS Spoofing | Remote DNS poisoning; rogue DNS server with static IP; Trojans change victim's primary DNS entries; MITM |
| Proxy Server DNS Poisoning | Attacker sets up proxy server with fraudulent DNS as primary DNS entry; changes victim's proxy settings via Trojan; redirects traffic to fake website |
| DNS Cache Poisoning | Alters/adds forged DNS records in DNS resolver cache; redirects DNS queries to malicious site |

### 6.3 Intranet DNS Spoofing
Attacker connected to LAN, able to sniff traffic. Sniffs ID of DNS request; sends malicious reply to sender before actual DNS server responds.
**Steps:**
1. Attacker poisons router by running arpspoof/dnsspoof to redirect DNS requests of clients to attacker's machine.
2. Client sends DNS request to router.
3. Poisoned router sends DNS request to attacker's machine.
4. Attacker sends fake DNS response redirecting client to fake website.
5. Attacker sees all info submitted by client; retrieves info; redirects client to real website.

### 6.4 Internet DNS Spoofing
Also known as remote DNS poisoning. Can target single or multiple victims worldwide.
**Steps:**
1. Attacker sets up rogue DNS server with static IP.
2. Attacker uses Trojan when victim connects to Internet.
3. Attacker changes victim's primary DNS entries; replaces DNS IP with attacker's system IP.
4. Victim's traffic redirects to attacker's system.
5. Attacker sniffs victim's confidential information.

### 6.5 Proxy Server DNS Poisoning
**Steps:**
1. Attacker sets up proxy server on attacker's system.
2. Attacker configures fraudulent DNS as primary DNS entry in proxy server.
3. Attacker changes victim's proxy server settings via Trojan.
4. Proxy serves as primary DNS; redirects victim's traffic to fake website.
5. Attacker sniffs victim's confidential info; redirects request to real website.

### 6.6 DNS Cache Poisoning
**Concept:** Altering/adding forged DNS records in DNS resolver cache so DNS query redirected to malicious site.
**Process:**
1. DNS system uses cache memory for recently resolved domain names.
2. Attacker populates cache with recently used domain names + IP entries.
3. User request received; DNS resolver checks cache first.
4. If domain found in cache, resolver sends respective IP quickly (reduces traffic/time).
5. Attacker changes/adds entries to DNS cache.
6. If resolver cannot validate DNS responses from authoritative source, it caches incorrect entries locally.
7. Resolver serves poisoned entries to users making same request.
8. Attacker replaces requested IP with fake IP; user redirected to attacker's fake server.

### 6.7 SAD DNS Attack
New variant of DNS cache poisoning. Attacker injects harmful DNS records into DNS cache to divert traffic to attacker's servers. Misleads client browsers to fake websites with malicious files. Exploits side channels; flaws in dnsmasq, unbound, BIND in latest OSes; obsolete DNS software used to resolve queries.

### 6.8 DNS Poisoning Tools

| Tool | Source | Description |
|------|--------|-------------|
| DerpNSpoof | https://github.com | Spoofs DNS query packets of certain IP or group of hosts; create list of fake DNS records; load while running to redirect victim |
| deserter | https://github.com | DNS poisoning tool |
| PolarDNS | https://github.com | DNS poisoning tool |
| Ettercap | https://www.ettercap-project.org | DNS poisoning capability |
| Evilgrade | https://github.com | DNS poisoning tool |
| DNS Goisoner | https://github.com | DNS poisoning tool |

---

## 7. SNIFFING TOOLS

### 7.1 Wireshark
Source: https://www.wireshark.org. Captures and interactively browses traffic on computer network. Uses WinPcap to capture packets on supported networks. Captures live traffic from Ethernet, IEEE 802.11, PPP/HDLC, ATM, Bluetooth, USB, Token Ring, Frame Relay, FDDI. Captured files editable via command-line; display filters for customized data refinement.

**Follow TCP Stream in Wireshark:**
- Feature called "Follow TCP stream"; sees TCP data as application layer does.
- Use to find passwords in telnet session or interpret data stream.
- **Steps:** Select TCP packet in packet list of stream/connection → Analyze menu → Follow TCP Stream. Wireshark displays all TCP stream data with appropriate display filter. Displays in ASCII, EBCDIC, hex dump, C array, or raw formats.

**Display Filters in Wireshark:**
Filter traffic by protocol type, IP address, port. Type protocol name (arp, http, tcp, udp, dns, ip) in filter box. Multiple filters allowed.

| Filter | Description |
|--------|-------------|
| `arp`, `http`, `tcp`, `udp`, `dns`, `ip` | Display filtering by protocol |
| `tcp.port==23` | Monitor specific port |
| `ip.addr==192.168.1.100` | Filter by IP address |
| `ip.addr==192.168.1.100 && tcp.port==23` | Combined IP + port filter |
| `ip.addr == 10.0.0.4 or ip.addr == 10.0.0.5` | Filter by multiple IP addresses |
| `ip.addr == 10.0.0.4` | Filter by single IP |
| `ip.dst == 10.0.1.50 && frame.pkt_len > 400` | Other filters (destination IP + packet length) |
| `ip.addr == 10.0.1.12 && icmp && frame.number > 15 && frame.number < 30` | Complex filter |
| `ip.src==205.153.63.30 or ip.dst==205.153.63.30` | Source or destination IP |

**Additional Wireshark filters:**
| Filter | Description |
|--------|-------------|
| `tcp.flags.reset==1` | Displays all TCP resets |
| `udp contains 33:27:58` | Filter for hex values 0x33 0x27 0x58 at any offset |
| `http.request` | Displays all HTTP GET requests |
| `tcp.analysis.retransmission` | Displays all retransmissions in trace |
| `tcp contains traffic` | Displays TCP packets containing word "traffic" |
| `!(arp or icmp or dns)` | Masks out arp/icmp/dns; view traffic of interest |
| `tcp.port == 4000` | Filter for TCP port 4000 (src or dst) |
| `tcp.port eq 25 or icmp` | Displays SMTP (port 25) and ICMP traffic |
| `ip.src==192.168.0.0/16 and ip.dst==192.168.0.0/16` | LAN-only traffic (no Internet) |
| `ip.src != xxx.xxx.xxx.xxx && ip.dst != xxx.xxx.xxx.xxx && sip` | Filter SIP; filter out unwanted IPs |

### 7.2 Capsa Portable Network Analyzer
Source: https://www.colasoft.com. Portable network performance analysis/diagnostics tool; packet capture and analysis with easy-to-use interface; protects and monitors networks. Attacker can sniff packets from target network and detect network vulnerabilities.

### 7.3 OmniPeek
Source: https://www.liveaction.com. Real-time visibility and expert analysis of target network; analyzes/drills down/fixes performance bottlenecks across multiple segments; analytic plug-ins; Google Maps plug-in shows locations of public IPs of captured packets. Attacker monitors/analyzes traffic in real time, identifies traffic source location, obtains sensitive info, finds network loopholes.

### 7.4 Additional Sniffing Tools
| Tool | Source |
|------|--------|
| RITA (Real Intelligence Threat Analytics) | https://github.com |
| Observer Analyzer | https://www.viavisolutions.com |
| PRTG Network Monitor | https://www.paessler.com |
| Network Performance Monitor | https://www.solarwinds.com |
| Xplico | https://www.xplico.org |

---

## 8. SNIFFING DETECTION

### 8.1 Detection Concepts
Difficult to detect passive sniffers, especially on shared Ethernet. Sniffer captures data, runs in promiscuous mode, leaves no trace (does not transmit data). Standalone sniffers hard to detect. Reverse DNS lookup helps detect non-standalone sniffers. Check for systems running in promiscuous mode (NIC mode allowing all packets without validating destination). IDS can detect sniffing activities; notifies administrator on suspicious activity (sniffing, MAC spoofing). Capsa Portable Network Analyzer monitors network for strange packets (spoofed addresses).

### 8.2 Sniffer Detection Techniques

| Technique | Description |
|-----------|-------------|
| **Ping Method** | Send ping request to suspected machine with its IP address and incorrect MAC address. Ethernet adapter rejects it (MAC doesn't match). Suspect machine running sniffer responds (doesn't reject packets with different MAC). Response identifies the sniffer. |
| **DNS Method** | Reverse DNS lookup increases network traffic; indicates sniffer presence. Computers on network are in promiscuous mode. Perform reverse DNS lookup remotely or locally. Monitor organization's DNS server for incoming reverse DNS lookups. Send ICMP requests to non-existing IP; computer performing reverse DNS lookup responds to ping → identified as hosting sniffer. For local: configure detector in promiscuous mode; send ICMP request to non-existing IP; if response received, responding machine is performing reverse DNS lookups locally. |
| **ARP Method** | Send non-broadcast ARP to all nodes. Node in promiscuous mode caches local ARP address; broadcasts ping with local IP but different MAC. Only node with cached MAC can respond to broadcast ping. Machine in promiscuous mode replies (has correct info about host sending ping); others send ARP probe to identify ping source. Detects node running sniffer. |

### 8.3 Promiscuous Detection Tools

| Tool | Source | Command/Usage |
|------|--------|---------------|
| **Nmap** | https://nmap.org | NSE script checks if system on local Ethernet has NIC in promiscuous mode. |
| | | `nmap --script=sniffer-detect [Target IP Address/Range of IP addresses]` |
| **NetScanTools Pro** | https://www.netscantools.com | Promiscuous Mode Scanner; scans subnet for network interfaces listening to all Ethernet packets in promiscuous mode; scans with modified ARP packets; identifies devices responding to each ARP packet type. |

---

## 9. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### ARP Spoofing
```bash
arpspoof -i [Interface] -t [Target Host]
# Issue in both directions to maintain MITM position
```

### MAC Flooding
```bash
macof -i [interface]
# Floods switch CAM tables with 131,000 forged MAC entries per minute
```

### Cisco Switch Port Security (MAC attack defense context)
```bash
interface gigabitethernet 3/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation {restrict | shutdown}
switchport port-security mac-address [mac_address]
switchport port-security mac-address sticky
end
show port-security address
show port-security address interface [interface_id]
```

### Cisco DHCP Snooping
```bash
ip dhcp snooping
ip dhcp snooping vlan 10
ip dhcp snooping trust          # on trusted/uplink interface
ip dhcp snooping limit rate     # DHCP packets per second
end
show ip dhcp snooping
show ip dhcp snooping binding
```

### Cisco Dynamic ARP Inspection (DAI)
```bash
ip arp inspection vlan 10
ip arp inspection vlan 10, 11, 12, 13
ip arp inspection vlan 10-13
show ip arp inspection
```

### VLAN Hopping Defense (switch config)
```bash
# Prevent switch spoofing — access ports
switchport mode access
switchport mode nonegotiate

# Prevent switch spoofing — trunk ports
switchport mode trunk
switchport mode nonegotiate

# Prevent double tagging
switchport access vlan 2
switchport trunk native vlan 999
vlan dot1q tag native
```

### STP Attack Defense (Cisco)
```bash
configure terminal
interface gigabitethernet slot/port
spanning-tree portfast bpduguard     # BPDU Guard
spanning-tree guard root             # Root Guard
spanning-tree guard loop             # Loop Guard
udld { enable | disable | aggressive }  # UDLD
```

### Wireshark Display Filters
```
tcp.port==23
ip.addr==192.168.1.100
http.request
tcp.flags.reset==1
tcp.analysis.retransmission
!(arp or icmp or dns)
```

### Nmap Sniffer Detection
```bash
nmap --script=sniffer-detect [Target IP/Range]
```

---

## 10. COMPLETE ATTACK METHODOLOGY SUMMARY

| Phase | Technique | Tools | Key Commands/Steps |
|-------|-----------|-------|-------------------|
| **Recon** | Network discovery, topology mapping | Network discovery tools | Identify switch, connect to port |
| **Target ID** | Topology analysis | — | Identify victim machine |
| **Traffic Diversion** | ARP spoofing | arpspoof, bettercap, Ettercap, Habu | `arpspoof -i [iface] -t [target]` (both directions) |
| **Switch Compromise** | MAC flooding / CAM table overflow | macof (dsniff) | `macof -i [iface]` (131k MACs/min) → fail-open mode |
| **Port Theft** | Switch port stealing | Gratuitous ARP flooding | Spoof target MAC+IP; win race condition; capture traffic |
| **DHCP Exhaustion** | DHCP starvation | Yersinia, Hyenae, Gobbler, dhcpStarvation.py, Metasploit | Flood DHCP requests with spoofed MACs |
| **Rogue DHCP** | Rogue DHCP server | mitm6, Ettercap, Gobbler | Respond first to DHCP Discover; become default gateway |
| **MAC Spoofing** | MAC duplicating | SMAC, TMAC, MAC Address Changer, regedit | Spoof legitimate client MAC; receive their traffic |
| **IRDP Spoofing** | Router advertisement spoofing | — | Spoof router ads; become preferred default route |
| **VLAN Hopping** | Switch spoofing / Double tagging | — | Trunk negotiation or dual 802.1Q tags |
| **STP Attack** | Rogue root bridge | — | Lower bridge priority; become root bridge; sniff all traffic |
| **DNS Poisoning** | Intranet/Internet/Proxy/Cache poisoning | DerpNSpoof, deserter, PolarDNS, Ettercap, Evilgrade, DNS Goisoner | arpspoof/dnsspoof router; send fake DNS response before real server |
| **Packet Capture** | Live sniffing + analysis | Wireshark, Capsa, OmniPeek, RITA, Observer Analyzer, PRTG, Xplico | Follow TCP Stream; display filters (tcp.port==, http.request, etc.) |
| **Detection** | Promiscuous mode detection | Nmap, NetScanTools Pro | `nmap --script=sniffer-detect [target]` |

---

*End of Cheat Sheet — CEH Module 08: Sniffing*
