# CEH Module 03 — Scanning Networks: Detailed Methodology

Source: CEH_Module_03_Scanning_Networks.pdf
Module: Scanning Networks (Module 3 of CEH v12/AI-enhanced edition)

---

## 1. NETWORK SCANNING CONCEPTS

### 1.1 Definition
Network scanning is the process of gathering additional detailed information about the target using highly complex and aggressive reconnaissance techniques. It refers to a set of procedures used for identifying hosts, ports, and services in a network. It is used for discovering active machines in a network and identifying the OS running on the target machine. It is one of the most important phases of information gathering for an attacker, which enables him/her to create a profile of the target organization.

In the process of scanning, the attacker tries to gather information, including:
- Specific IP addresses that can be accessed over the network
- The target's OS and system architecture
- The ports along with their respective services running on each computer

### 1.2 Purpose of Scanning
- Discover exploitable communications channels
- Probe as many listeners as possible
- Track listeners that are responsive or useful to an attacker's particular needs
- Find various ways to intrude into a target system
- Discover more information about the target system to determine the presence of any configuration lapses
- Develop an attack strategy based on the information obtained

### 1.3 Types of Scanning

| Type | Description |
|------|-------------|
| **Port Scanning** | Lists the open ports and services. Port scanning is the process of checking the services running on the target computer by sending a sequence of messages in an attempt to break in. Port scanning involves connecting to or probing TCP and UDP ports of the target system to determine whether the services are running or are in a listening state. The listening state provides information about the OS and the application currently in use. |
| **Network Scanning** | Lists the active hosts and IP addresses. Network scanning is a procedure for identifying active hosts on a network, either to attack them or assess the security of the network. |
| **Vulnerability Scanning** | Shows the presence of known weaknesses. A vulnerability scanner consists of a scanning engine and a catalog. The catalog includes a list of common files with known vulnerabilities and common exploits for a range of servers. |

### 1.4 Objectives of Network Scanning
- Discover the network's live hosts, IP addresses, and open ports of the live hosts. Using the open ports, the attacker will determine the best means of entering into the system.
- Discover the OS and system architecture of the target. This is also known as fingerprinting. An attacker can formulate an attack strategy based on the OS's vulnerabilities.
- Discover the services running/listening on the target system. Doing so gives the attacker an indication of the vulnerabilities (based on the service) that can be exploited for gaining access to the target system.
- Identify specific applications or versions of a particular service.
- Identify vulnerabilities in any of the network systems. This helps an attacker to compromise the target system or network through various exploits.
- Map out the topology of the network, including devices, routers, switches, and their interconnections.

### 1.5 TCP Communication Flags
The TCP header contains various flags that control the transmission of data across a TCP connection. Six TCP control flags manage the connection between hosts. Four of these flags (SYN, ACK, FIN, and RST) govern the establishment, maintenance, and termination of a connection. The other two flags (PSH and URG) provide instructions to the system. The size of each flag is 1 bit; the TCP Flags section is 6 bits total. When a flag value is set to "1," that flag is automatically turned on.

| Flag | Description |
|------|-------------|
| **SYN** (Synchronize) | Notifies the transmission of a new sequence number. Generally represents the establishment of a connection (three-way handshake) between two hosts. |
| **ACK** (Acknowledgement) | Confirms the receipt of the transmission and identifies the next expected sequence number. |
| **PSH** (Push) | When set to "1," indicates that the sender has raised the push operation to the receiver; implies that the remote system should inform the receiving application about the buffered data coming from the sender. |
| **URG** (Urgent) | Instructs the system to process the data contained in packets as soon as possible. Priority is given to processing the urgent data first and all other data processing is stopped. |
| **FIN** (Finish) | Set to "1" to announce that no more transmissions will be sent to the remote system and the connection established by the SYN flag is terminated. |
| **RST** (Reset) | When there is an error in the current connection, this flag is set to "1" and the connection is aborted in response to the error. Attackers use this flag to scan hosts and identify open ports. |

SYN scanning mainly deals with three flags: SYN, ACK, and RST. These three flags can be used for gathering illegitimate information from servers during enumeration.

### 1.6 TCP/IP Communication (Three-Way Handshake)
A TCP session initiates using a three-way handshake mechanism:
1. The source (10.0.0.2:21) sends a SYN packet to the destination (10.0.0.3:21).
2. On receiving the SYN packet, the destination responds by sending a SYN/ACK packet back to the source.
3. The ACK packet confirms the arrival of the first SYN packet to the source.
4. Finally, the source sends an ACK packet for the ACK/SYN packet transmitted by the destination.
5. This triggers an "OPEN" connection, thereby allowing communication between the source and destination, which continues until one of them issues a "FIN" or "RST" packet to close the connection.

TCP session termination: After completing all data transfers, the sender sends the connection termination request to the receiver through a FIN or RST packet. Upon receiving the connection termination request, the receiver acknowledges the termination request by sending an ACK packet to the sender and finally sends its own FIN packet. Then, the system terminates the established connection.

---

## 2. SCANNING TOOLS

### 2.1 Nmap
**Source:** https://nmap.org

Nmap ("Network Mapper") is a security scanner for network exploration and hacking. It allows you to discover hosts, ports, and services on a computer network, thus creating a "map" of the network. It sends specially crafted packets to the target host and then analyzes the responses to accomplish its goal. It scans vast networks of literally hundreds of thousands of machines. Nmap includes many mechanisms for port scanning (TCP and UDP), OS detection, version detection, ping sweeps, and so on.

**Information extractable with Nmap:** live hosts on the network, open ports, services (application name and version), type of packet filters/firewalls, MAC details, and OSs along with their versions.

**Syntax:**
```
# nmap [options] [Target IP address]
```

### 2.2 Hping3
**Source:** https://salsa.debian.org

Hping3 is a command-line-oriented network scanning and packet crafting tool for the TCP/IP protocol that sends ICMP echo requests and supports TCP, UDP, ICMP, and raw-IP protocols. It performs network security auditing, firewall testing, manual path MTU discovery, advanced traceroute, remote OS fingerprinting, remote uptime guessing, TCP/IP stacks auditing, and other functions. It can send custom TCP/IP packets and display target replies similarly to a ping program with ICMP replies. It handles fragmentation as well as arbitrary packet body and size, and it can be used to transfer encapsulated files under the supported protocols. It also supports idle host scanning. IP spoofing and network/host scanning can be used to perform an anonymous probe for services. Hping3 also has a Traceroute mode, which enables attackers to send files between covert channels. It also determines whether the host is up even when the host blocks ICMP packets. Its firewalk-like usage allows the discovery of open ports behind firewalls. It performs manual path MTU discovery and enables attackers to perform remote OS fingerprinting.

Using Hping, an attacker can study the behavior of an idle host and gain information about the target, such as the services that the host offers, the ports supporting the services, and the OS of the target. This type of scan is a predecessor to either heavier probing or outright attacks.

**Syntax:**
```
# hping3 [options] [Target IP address]
```

#### 2.2.1 Hping3 Commands

| Command | Description |
|---------|-------------|
| `hping3 -1 10.0.0.25` | **ICMP ping** — Performs an ICMP ping scan by specifying the argument -1. Sends an ICMP echo request to 10.0.0.25 and receives an ICMP reply similarly to a ping utility. Use `--ICMP` or `-1` as the argument. |
| `hping3 –A 10.0.0.25 –p 80` | **ACK scan on port 80** — Probes the existence of a firewall and its rule sets. Sets the ACK flag in the probe packets. If a live host and an open port are found, it returns an RST response. Used when a host does not respond to a ping request. |
| `hping3 -2 10.0.0.25 –p 80` | **UDP scan on port 80** — Specifies that Hping operates in UDP mode (`--udp` or `-2`). Sends UDP packets to port 80 on the host. Returns an ICMP port unreachable message if it finds the port closed; does not return a message if the port is open. |
| `hping3 192.168.1.103 -Q -p 139` | **Collecting Initial Sequence Number** — Using argument -Q, Hping collects all the TCP sequence numbers generated by the target host. |
| `hping3 -S 72.14.207.99 -p 80 --tcp-timestamp` | **Firewalls and Timestamps** — Enables the TCP timestamp option in Hping to try to guess the timestamp update frequency and uptime of the target host. Many firewalls drop TCP packets that do not have the TCP Timestamp option set. |
| `hping3 -8 50-60 –S 10.0.0.25 –V` | **SYN scan on port 50-60** — Using argument -8 or --scan, Hping operates in scan mode to scan a range of ports. Adding -S performs a SYN scan. Performs a SYN scan on ports 50–60 on the target host. |
| `hping3 –F –P –U 10.0.0.25 –p 80` | **FIN, PUSH and URG scan on port 80** — Adds arguments –F, –P, and –U to set FIN, PUSH, and URG packets in the probe packets. If port 80 is open, no response is received. If the port is closed, Hping returns an RST response. |
| `hping3 -1 10.0.1.x --rand-dest –I eth0` | **Scan entire subnet for live host** — Performs an ICMP ping scan on the entire subnet 10.0.1.x; sends an ICMP echo request randomly (`--rand-dest`) to all hosts from 10.0.1.0 to 10.0.1.255 connected to interface eth0. Sends packets to port 0 by default. |
| `hping3 -9 HTTP –I eth0` | **Intercept all traffic containing HTTP signature** — Argument -9 sets Hping to listen mode. By issuing -9 HTTP, Hping starts listening on port 0 of all devices connected to interface eth0, intercepts all packets containing the HTTP signature, and dumps from the signature end to the packet's end. |
| `hping3 -S 192.168.1.1 -a 192.168.1.254 -p 22 --flood` | **SYN flooding a victim** — Employs TCP SYN flooding techniques using spoofed IP addresses to perform a DoS attack. |

#### 2.2.2 Hping3 with AI

**Example 1 — Prompt:** "Use Hping3 to perform ICMP scanning on the target IP address 10.10.1.11 and stop after 10 iterations"

**Command:**
```bash
hping3 --icmp --count 10 10.10.1.11
```
- `hping3` — Invokes the Hping3 tool.
- `--icmp` — Specifies the type of packet to send (ICMP packets).
- `--count 10` — Specifies the number of ICMP packets to send (10).
- `10.10.1.11` — Target IP address.

**Example 2 — Prompt:** "Run an hping3 ACK scan on port 80 of target IP 10.10.1.11"

**Command:**
```bash
sudo hping3 --ack -p 80 10.10.1.11
```
- `sudo` — Runs the command with administrative privileges.
- `--ack` — Specifies the TCP ACK scan mode.
- `-p 80` — Specifies the destination port (port 80, commonly used for HTTP).
- `10.10.1.11` — Target IP address.

### 2.3 Metasploit
**Source:** https://www.metasploit.com

Metasploit is an open-source project that provides the infrastructure, content, and tools to perform penetration tests and extensive security auditing. It provides information about security vulnerabilities and aids in penetration testing and IDS signature development. It facilitates the tasks of attackers, exploits writers, and payload writers. A major advantage of the framework is the modular approach, i.e., allowing the combination of any exploit with any payload. It enables you to automate the process of discovery and exploitation and provides you with the necessary tools to perform the manual testing phase of a penetration test. You can use Metasploit Pro to scan for open ports and services, exploit vulnerabilities, pivot further into a network, collect evidence, and create a report of the test results.

**Metasploit port scan command:**
```bash
msfconsole -q -x "use auxiliary/scanner/portscan/tcp; set RHOSTS 10.10.1.22; run; exit"
```
- `msfconsole` — Initiates the Metasploit console.
- `-q` — Runs Metasploit in quiet mode, suppressing banners and other non-essential output.
- `-x "..."` — Executes the specified Metasploit commands in sequence.
  - `use auxiliary/scanner/portscan/tcp` — Selects the TCP port scanning module in Metasploit.
  - `set RHOSTS 10.10.1.22` — Sets the target IP address to 10.10.1.22.
  - `run` — Executes the port scan.
  - `exit` — Exits the Metasploit console after the scan is completed.

### 2.4 NetScanTools Pro
**Source:** https://www.netscantools.com

NetScanTools Pro is an investigation tool that allows you to troubleshoot, monitor, discover, and detect devices on your network. Using this tool, you can easily gather information about the local LAN as well as Internet users, IP addresses, ports, and so on. Attackers can find vulnerabilities and exposed ports in the target system. It helps the attackers to list IPv4/IPv6 addresses, hostnames, domain names, email addresses, and URLs automatically or manually (using manual tools). NetScanTools Pro combines many network tools and utilities categorized by their functions, such as active, passive, DNS, and local computer.

### 2.5 Additional Scanning Tools
- **sx** (https://github.com)
- **RustScan** (https://github.com)
- **MegaPing** (http://magnetosoft.com)
- **SolarWinds® Engineer's Toolset** (https://www.solarwinds.com)
- **PRTG Network Monitor** (https://www.paessler.com)

---

## 3. HOST DISCOVERY

Host discovery is the first step in network scanning. Host discovery is considered as the primary task in the network scanning process. To perform a complete scan and identify open ports and services, it is necessary to check for live systems. Host discovery provides an accurate status of the systems in the network, which enables an attacker to avoid scanning every port on every system in a list of IP addresses to identify whether the target host is up.

### 3.1 Host Discovery Techniques

| Technique | Description |
|-----------|-------------|
| **ARP Ping Scan** | ARP packets are sent for discovering all active devices in the IPv4 range even though the presence of such devices is hidden by restrictive firewalls. |
| **UDP Ping Scan** | Nmap sends UDP packets to the target host. Default port is 40,125. |
| **ICMP Ping Scan** | Sends ICMP packets to the destination system. Includes ICMP ECHO Ping, ICMP Timestamp Ping, ICMP Address Mask Ping. |
| **TCP Ping Scan** | Probes different ports. Includes TCP SYN Ping, TCP ACK Ping. |
| **IP Protocol Scan** | Sends IP ping packets with the IP header of any specified protocol number. |

### 3.2 ARP Ping Scan
In the ARP ping scan, the ARP packets are sent for discovering all active devices in the IPv4 range even though the presence of such devices is hidden by restrictive firewalls. In most networks, many IP addresses are unused at any given time, specifically in the private address ranges of the LAN. Hence, when the attackers try to send IP packets such as ICMP echo request to the target host, the OS must determine the hardware destination address (ARP) corresponding to the target IP for addressing the ethernet frame correctly. For this purpose, a series of ARP requests are issued. ARP scan is used to show the MAC address of the network interface on the device, and it can also show the MAC addresses of all devices sharing the same IPv4 address on the LAN. If the host IP with the respective hardware destination address is active, then the ARP response will be generated by the host; otherwise, after a certain number of ping attempts, the original OS gives up on the host. In other words, when attackers send ARP request probes to the target host, if they receive any ARP response, then the host is active. In case the destination host is found to be unresponsive, the source host adds an incomplete entry to the destination IP in its kernel ARP table.

**Tool:** Nmap (Zenmap `-PR` option)

**Note:** `-sn` is the Nmap command to disable the port scan. Since Nmap uses ARP ping scan as the default ping scan, to disable it and perform other desired ping scans, you can use `--disable-arp-ping`.

**Advantages:**
- ARP ping scan is considered to be more efficient and accurate than other host discovery techniques
- ARP ping scan automatically handles ARP requests, retransmission, and timeout at its own discretion
- ARP ping scan is useful for system discovery, where you may need to scan large address spaces
- ARP ping scan can display the response time or latency of a device to an ARP packet

### 3.3 UDP Ping Scan
UDP ping scan is similar to TCP ping scan; however, in the UDP ping scan, Nmap sends UDP packets to the target host. The default port number used by Nmap for the UDP ping scan is 40,125. This highly uncommon port is used as the default for sending UDP packets to the target. This default port number can be configured using DEFAULT_UDP_PROBE_PORT_SPEC during compile time in Nmap.

Attackers send UDP packets to the target host, and a UDP response means that the target host is active. If the target host is offline or unreachable, various error messages such as host/network unreachable or TTL exceeded could be returned.

**Tool:** Nmap (Zenmap `-PU` option)

**Advantages:**
- UDP ping scans have the advantage of detecting systems behind firewalls with strict TCP filtering, leaving the UDP traffic forgotten.

### 3.4 ICMP ECHO Ping Scan
Attackers use the ICMP ping scan to send ICMP packets to the destination system to gather all necessary information about it. This is because ICMP does not include port abstraction, and it is different from port scanning. However, it is useful to determine what hosts in a network are running by pinging them all.

ICMP ECHO ping scan involves sending ICMP ECHO requests to a host. If the host is alive, it will return an ICMP ECHO reply. This scan is useful for locating active devices or determining if ICMP is passing through a firewall.

UNIX/Linux and BSD-based machines use ICMP echo scanning; the TCP/IP stack implementations in these OSs respond to the ICMP echo requests to the broadcast addresses. This technique does not work on Windows-based networks, as their TCP/IP stack implementation does not reply to ICMP probes directed at the broadcast address.

**Tool:** Nmap (uses `-P` option to ICMP scan the target; `-L` option to increase number of pings in parallel; `-T` option to tweak ping timeout value). Zenmap `-PE` option.

### 3.5 ICMP ECHO Ping Sweep
A ping sweep (also known as an ICMP sweep) is a basic network scanning technique adopted to determine the range of IP addresses that map to live hosts (computers). Although a single ping will tell the user whether a specified host computer exists on the network, a ping sweep consists of ICMP ECHO requests sent to multiple hosts. If a specified host is active, it will return an ICMP ECHO reply.

Ping sweeps are among the oldest and slowest methods used to scan a network. This utility is distributed across nearly all platforms, and it acts as a roll call for systems; a system that is active on the network answers the ping query that another system sends out.

Attackers send ICMP probes to the broadcast or network address, which relays to all the host addresses in the subnet. The live systems will send the ICMP echo reply message to the source of the ICMP echo probe.

**Understanding pings:** When a system pings, it sends a single packet across the network to a specific IP address. This packet contains 64 bytes (56 data bytes and 8 bytes of protocol header information). The sender then waits or listens for a return packet from the target system. If the connections are good and the target computer is "alive," a good return packet is expected. Pings also detail the time taken for a packet to make a complete trip, called the "round-trip time." They also help in resolving hostnames.

Attackers calculate subnet masks using subnet mask calculators to identify the number of hosts present in the subnet. They subsequently use ping sweep to create an inventory of live systems in the subnet.

**ICMP ECHO Ping Sweep Using Nmap:** In Zenmap, the `-PE` option with a list of IP addresses is used to perform ICMP ECHO ping sweep.

### 3.6 ICMP Timestamp Ping Scan
Besides the traditional ICMP ECHO ping, there are some other types of ICMP pinging techniques such as ICMP timestamp ping scan and ICMP address mask ping scan, which an attacker can adopt in specific conditions.

ICMP timestamp ping is an optional and additional type of ICMP ping whereby the attackers query a timestamp message to acquire the information related to the current time from the target host machine. The target machine responds with a timestamp reply to each timestamp query that is received. However, the response from the destination host is conditional, and it may or may not respond with the time value depending on its configuration by the administrator at the target's end. This ICMP timestamp pinging is generally used for time synchronization. Such a ping method is effective in identifying whether the destination host machine is active, specifically in the condition where the administrator blocks the traditional ICMP ECHO ping requests.

**Tool:** Nmap (Zenmap `-PP` option)

### 3.7 ICMP Address Mask Ping Scan
ICMP address mask ping is another alternative to the traditional ICMP ECHO ping, where the attackers send an ICMP address mask query to the target host to acquire information related to the subnet mask. However, the address mask response from the destination host is conditional, and it may or may not respond with the appropriate subnet value depending on its configuration by the administrator at the target's end. This type of ping method is also effective in identifying the active hosts similarly to the ICMP timestamp ping, specifically when the administrator blocks the traditional ICMP Echo ping.

**Tool:** Nmap (Zenmap `-PM` option)

### 3.8 TCP SYN Ping Scan
TCP SYN ping is a host discovery technique for probing different ports to determine if the port is online and to check if it encounters any firewall rule sets. In this type of host discovery technique, an attacker uses the Nmap tool to initiate the three-way handshake by sending the empty TCP SYN flag to the target host. After receiving SYN, the target host acknowledges the receipt with an ACK flag. After reception of the ACK flag, the attacker confirms that the target host is active and terminates the connection by sending an RST flag to the target host machine (since his/her objective of host discovery is accomplished). Port 80 is used as the default destination port. A range of ports can also be specified in this type of pinging format without inserting a space between -PS and the port number (e.g., PS22-25,80,113,1050,35000), where the probe will be performed against each port parallelly.

**Tool:** Nmap (Zenmap `-PS` option)

**Advantages:**
- As the machines can be scanned parallelly, the scan never gets the time-out error while waiting for the response.
- TCP SYN ping can be used to determine if the host is active without creating any connection. Hence, the logs are not recorded at the system or network level, enabling the attacker to leave no traces for detection.

### 3.9 TCP ACK Ping Scan
TCP ACK ping is similar to TCP SYN ping, albeit with minor variations. TCP ACK ping also uses the default port 80. In the TCP ACK ping technique, the attackers send an empty TCP ACK packet to the target host directly. Since there is no prior connection between the attacker and the target host, after receiving the ACK packet, the target host responds with an RST flag to terminate the request. The reception of this RST packet at the attacker's end indicates that the host is active.

**Tool:** Nmap (Zenmap `-PA` option)

**Advantages:**
- Both the SYN and the ACK packet can be used to maximize the chances of bypassing the firewall. However, firewalls are mostly configured to block the SYN ping packets, as they are the most common pinging technique. In such cases, the ACK probe can be effectively used to bypass these firewall rule sets easily.

### 3.10 IP Protocol Ping Scan
IP protocol ping is the latest host discovery option that sends IP ping packets with the IP header of any specified protocol number. It has the same format as the TCP and UDP ping. This technique tries to send different packets using different IP protocols, hoping to get a response indicating that a host is online.

Multiple IP packets for ICMP (protocol 1), IGMP (protocol 2), and IP-in-IP (protocol 4) are sent by default when no protocols are specified. For configuring the default protocols, change DEFAULT_PROTO_PROBE_PORT_SPEC in nmap.h during compile time. For specific protocols such as ICMP, IGMP, TCP (protocol 6), and UDP (protocol 17), the packets are to be sent with proper protocol headers, and for the remaining protocols, only the IP header data is to be sent with the packets.

In a nutshell, attackers send different probe packets of different IP protocols to the target host; any response from any probe indicates that a host is online.

**Tool:** Nmap (Zenmap `-PO` option)

### 3.11 Host Discovery with AI

**Example 1 — Prompt:** "Scan the target network 10.10.1.0/24 for active hosts and place only the IP addresses into a file scan1.txt"

**Command:**
```bash
nmap -sn 10.10.1.0/24 -OG- | awk '/Up$/{print $2}' > scan1.txt
```
- `nmap` — Invokes Nmap, a powerful network scanning tool.
- `-sn` — Specifies a ping scan (ping sweep), where Nmap sends ICMP echo requests to discover live hosts without further probing ports.
- `10.10.1.0/24` — Specifies the target IP range to scan using CIDR notation (/24).
- `-OG-` — Outputs the scan results in a grepable format, which can be processed by the subsequent `awk` command.
- `awk '/Up$/{print $2}'` — Filters lines containing "Up" and prints the second field (IP address).
- `> scan1.txt` — Redirects output to scan1.txt.

**Example 2 — Prompt:** "Run a fast but comprehensive Nmap scan against scan1.txt with low verbosity and write the results to scan2.txt"

**Command:**
```bash
nmap -T4 -iL scan.txt -oN scan2.txt -v0
```
- `-T4` — Sets the timing template to "aggressive," instructing Nmap to execute the scan with faster timing and performance.
- `-iL scan.txt` — Specifies the input file containing a list of target IP addresses or hostnames to scan.
- `-oN scan2.txt` — Specifies the file where the scan results will be saved.
- `-v0` — Sets the verbosity level to 0 (no output except errors).

**Example 3 — Prompt:** "Use Nmap to perform ICMP ECHO ping sweep on the target network 10.10.1.0/24"

**Command:**
```bash
nmap -sn -PE 10.10.1.0/24
```
- `-sn` — Specifies a ping scan.
- `-PE` — Specifies that ICMP echo requests should be used for host discovery during the ping scan.

### 3.12 Ping Sweep Tools

**Angry IP Scanner** (https://angryip.org)
- IP address and port scanner. Can scan IP addresses in any range as well as any of their ports. Pings each IP address to check if it is alive; then, optionally resolves its hostname, determines the MAC address, scans ports, and so on. The amount of data gathered about each host increases with plugins. Additional features: NetBIOS information (computer name, workgroup name, and currently logged in Windows user), favorite IP address ranges, web server detection, customizable openers. Allows saving scanning results to CSV, TXT, XML, or IP-Port list files. Uses a multithreaded approach: a separate scanning thread is created for each scanned IP address.

**Additional ping sweep tools:**
- SolarWinds Engineer's Toolset (https://www.solarwinds.com)
- NetScanTools Pro (https://www.netscantools.com)
- Colasoft Ping Tool (https://www.colasoft.com)
- Advanced IP Scanner (https://www.advanced-ip-scanner.com)
- OpUtils (https://www.manageengine.com)

---

## 4. PORT AND SERVICE DISCOVERY

The next step in the network scanning process involves checking the open ports and services in live systems. This discovery of open ports and services can be performed via various port scanning techniques.

### 4.1 List of Common Ports and Services

| Name | Port/Protocol | Description |
|------|--------------|-------------|
| echo | 7/tcp, udp | — |
| discard | 9/tcp, udp | sink null |
| systat | 11/tcp | Users |
| daytime | 13/tcp, udp | — |
| netstat | 15/tcp, udp | — |
| qotd | 17/tcp, udp | Quote |
| chargen | 19/tcp, udp | ttytst source |
| ftp-data | 20/tcp | ftp data transfer |
| ftp | 21/tcp | ftp command |
| ssh | 22/tcp | Secure Shell |
| telnet | 23/tcp | — |
| SMTP | 25/tcp | Email server |
| time | 37/tcp, udp | Timeserver |
| rlp | 39/tcp, udp | resource location |
| domain | 53/tcp, udp | domain name server |
| sql*net | 66/tcp, udp | Oracle SQL*net |
| bootps | 67/udp | bootp server |
| bootpc | 68/udp | bootp client |
| tftp | 69/udp | Trivial File Transfer |
| gopher | 70/tcp | gopher server |
| finger | 79/tcp | Finger |
| www-http | 80/tcp, udp | WWW |
| www-https | 80/tcp | WWW |
| kerberos | 88/tcp, udp | Kerberos |
| pop2 | 109/tcp | PostOffice V.2 |
| Pop3 | 110/tcp | PostOffice V.3 |
| sunrpc | 111/tcp, udp | RPC 4.0 portmapper |
| auth/ident | 113/tcp, udp | Authentication Service |
| audionews | 114/tcp, udp | Audio News Multicast |
| nntp | 119/tcp | Usenet Network News Transfer |
| ntp | 123/udp | Network Time Protocol |
| netbios-ns | 137/tcp, udp | NETBIOS Name Service |
| netbios-dgm | 138/tcp, udp | NETBIOS Datagram Service |
| netbios-ssn | 139/tcp, udp | NETBIOS Session Service |
| imap | 143/tcp, udp | Internet Message Access Protocol |
| sql-net | 150/tcp, udp | SQL-NET |
| sqlsrv | 156/tcp, udp | SQL Service |
| snmp | 161/tcp, udp | SNMP |
| snmp-trap | 162/tcp, udp | — |
| cmip-man | 163/tcp, udp | CMIP/TCP Manager |
| cmip-agent | 164/tcp, udp | CMIP/TCP Agent |
| irc | 194/tcp, udp | Internet Relay Chat |
| at-rtmp | 201/tcp, udp | AppleTalk Routing Maintenance |
| at-nbp | 202/tcp, udp | AppleTalk Name Binding |
| at-3 | 203/tcp, udp | AppleTalk |
| at-echo | 204/tcp, udp | AppleTalk Echo |
| at-5 | 205/tcp, udp | AppleTalk |
| at-zis | 206/tcp, udp | AppleTalk Zone Information |
| at-7 | 207/tcp, udp | AppleTalk |
| at-8 | 208/tcp, udp | AppleTalk |
| ipx | 213/tcp, udp | Novell |
| imap3 | 220/tcp, udp | Interactive Mail Access Protocol v3 |
| aurp | 387/tcp, udp | AppleTalk Update-Based Routing |
| netware-ip | 396/tcp, udp | Novell Netware over IP |
| rmt | 411/tcp, udp | Remote mt |
| kerberos-ds | 445/tcp, udp | Microsoft DS |
| isakmp | 500/udp | ISAKMP/IKE |
| fcp | 510/tcp | First Class Server |
| exec | 512/tcp | BSD rexecd(8) |
| comsat/biff | 512/udp | Used by mail system to notify users |
| login | 513/tcp | BSD rlogind(8) |
| who | 513/udp | whod BSD rwhod(8) |
| shell | 514/tcp | cmd BSD rshd(8) |
| syslog | 514/udp | BSD syslogd(8) |
| printer | 515/tcp, udp | spooler BSD lpd(8) |
| talk | 517/tcp, udp | BSD talkd(8) |
| ntalk | 518/udp | SunOS talkd(8) |
| netnews | 532/tcp, udp | Readnews |
| uucp | 540/tcp, udp | uucpd BSD uucpd(8) |
| klogin | 543/tcp, udp | Kerberos Login |
| kshell | 544/tcp, udp | Kerberos Shell |
| krcmd | Kerberos encrypted remote shell | — |
| ekshell | 545/tcp | —kfall |
| pcserver | 600/tcp | ECD Integrated PC board srvr |
| mount | 635/udp | NFS Mount Service |
| pcnfs | 640/udp | PC-NFS DOS Authentication |
| bwnfs | 650/udp | BW-NFS DOS Authentication |
| flexlm | 744/tcp, udp | Flexible License Manager |
| kerberos-adm | 749/tcp, udp | Kerberos Administration |
| kerberos | 750/tcp, udp | kdc Kerberos authentication |
| kerberos_master | 751/tcp, udp | Kerberos authentication |
| krb_prop | 754/tcp | Kerberos slave propagation |
| applix | 999/udp | Applixware |
| socks | 1080/tcp, udp | Socks Proxy |
| kpop | 1109/tcp | Pop with Kerberos |
| ms-sql-s | 1433/tcp, udp | Microsoft SQL Server |
| ms-sql-m | 1434/tcp, udp | Microsoft SQL Monitor |
| pptp | 1723/tcp, udp | Pptp |
| nfs | 2049/tcp, udp | Network File System |
| eklogin | 2105/tcp | Kerberos encrypted rlogin |
| rkinit | 2108/tcp | Kerberos remote kinit |
| kx | 2111/tcp | X over Kerberos |
| kauth | 2120/tcp | Remote kauth |
| lyskom | 4894/tcp | LysKOM (conference system) |
| sip | 5060/tcp | Session Initiation Protocol |
| sip | 5060/udp | Session Initiation Protocol |
| x11 | 6000-6063/tcp, udp | X Window System |
| irc | 6667/tcp | Internet Relay Chat |

### 4.2 Port Scanning Techniques

Port scanning techniques are categorized based on the type of protocol used for communication in the network.

**TCP Scanning:**
- Open TCP Scanning Methods: TCP Connect/Full-open Scan
- Stealth TCP Scanning Methods: Half-open Scan, Inverse TCP Flag Scan (Xmas Scan, FIN Scan, NULL Scan, Maimon Scan), ACK Flag Probe Scan (TTL-Based Scan, Window-Based Scan)
- Third Party and Spoofed TCP Scanning Methods: IDLE/IP ID Header Scan

**UDP Scanning:**
- UDP Scanning

**SCTP Scanning:**
- SCTP INIT Scanning
- SCTP COOKIE/ECHO Scanning

**SSDP Scanning:**
- SSDP and List Scanning

**IPv6 Scanning:**
- IPv6 Scanning

### 4.3 TCP Connect/Full-Open Scan
TCP Connect/Full Open Scan is one of the most reliable forms of TCP scanning. In TCP Connect scanning, the OS's TCP connect() system call tries to open a connection to every port of interest on the target machine. If the port is listening, the connect() call will result in a successful connection with the host on that particular port; otherwise, it will return an error message stating that the port is not reachable.

TCP Connect scan completes a three-way handshake with the target machine:
1. Client sends a SYN packet.
2. Recipient acknowledges with a SYN+ACK packet.
3. Client acknowledges the SYN+ACK packet with an ACK packet to complete the connection.
4. Once the handshake is completed, the scanner sends an RST packet to end the connection.

Making a separate connect() call for every targeted port in a linear manner would take a long time over a slow connection. The attacker can accelerate the scan using many sockets in parallel. Using non-blocking I/O allows the attacker to set a short time-out period and watch all the sockets simultaneously.

**Tool:** Nmap (Zenmap `-sT` option)

**Drawback:** Easily detectable and filterable. The logs in the target system will disclose the connection. Such scanning does not require superuser privileges.

### 4.4 Stealth Scan (Half-Open Scan / SYN Scan)
The stealth scan involves resetting the TCP connection between the client and the server abruptly before completion of the three-way handshake signals, hence making the connection half-open. A stealth scan sends a single frame to a TCP port without any TCP handshaking or additional packet transfers. This type of scan sends a single frame with the expectation of a single response. The half-open scan partially opens a connection but stops halfway through. The stealth scan is also called a "SYN scan," because it only sends the SYN packet. This prevents the service from notifying the incoming connection. TCP SYN or half-open scanning is a stealth method of port scanning.

**Stealth scan process:**
1. The client sends a single SYN packet to the server on the appropriate port.
2. If the port is open, the server subsequently responds with a SYN/ACK packet.
3. If the server responds with an RST packet, then the remote port is in the "closed" state.
4. The client sends the RST packet to close the initiation before a connection can be established.

Attackers use stealth scanning techniques to bypass firewall rules and logging mechanisms, and they hide themselves as usual under network traffic.

**Tool:** Nmap (Zenmap `-sS` option)

### 4.5 Inverse TCP Flag Scan
Attackers send TCP probe packets with a TCP flag (FIN, URG, PSH) set or with no flags. When the port is open, the attacker does not get any response from the host, whereas when the port is closed, he or she receives the RST from the target host.

Security mechanisms such as firewalls and IDS detect the SYN packets sent to the sensitive ports of the targeted hosts. Programs such as Syslog are available to log half-open SYN flag scan attempts. At times, the probe packets enabled with TCP flags can pass through filters undetected, depending on the security mechanisms installed.

An inverted technique involves probing a target using a half-open SYN flag because the closed ports can only send the response back. According to RFC 793, an RST/ACK packet is sent for connection reset when the host closes a port. Attackers take advantage of this feature to send TCP probe packets to each port of the target host with various TCP flags set.

**Common flag configurations used for a probe packet:**
- A FIN probe with the FIN TCP flag set
- An Xmas probe with the FIN, URG, and PUSH TCP flags set
- A NULL probe with no TCP flags set
- A SYN/ACK probe

All closed ports on the targeted host will send an RST/ACK response. Since OSs such as Windows completely ignore the RFC 793 standard, you cannot see the RST/ACK response when connected to a closed port on the target host. However, this technique is effective when used with UNIX-based OSs.

**Advantages:**
- Avoids many IDS and logging systems; highly stealthy

**Disadvantages:**
- Requires raw access to network sockets and super-user privileges
- Mostly effective against hosts using a BSD-derived TCP/IP stack (not effective against Microsoft Windows hosts, in particular)

**Note:** Inverse TCP flag scanning is known as FIN, URG, and PSH scanning based on the flag set in the probe packet. If there is no flag set, it is known as NULL scanning. If only the FIN flag is set, it is known as FIN scanning, and if all of FIN, URG, and PSH are set, it is known as Xmas scanning.

### 4.6 Xmas Scan
Xmas scan is a type of inverse TCP scanning technique with the FIN, URG, and PUSH flags set to send a TCP frame to a remote device. If the target has opened the port, then you will receive no response from the remote system. If the target has closed the port, then you will receive a remote system reply with an RST. You can use this port scanning technique to scan large networks and find which host is up and what services it is offering.

This technique describes all TCP flag sets. When all flags are set, some systems hang; hence, the flags are often set in the nonsense pattern URG-PSH-FIN. Attackers use the TCP Xmas scan to determine if ports are closed on the target machine via the RST packet. This scan only works when systems are compliant with RFC 793-based TCP/IP implementation. It will not work against any current version of Microsoft Windows.

**BSD Networking Code:** This method relies on the BSD networking code. Thus, you can use this only for UNIX hosts; it does not support Windows NT. If the user scans any Microsoft system, it will show that all the ports on the host are open.

**Transmitting Packets:** You can initialize all the flags when transmitting the packet to a remote host. If the target system accepts the packet and does not send any response, it means that the port is open. If the target system sends an RST flag, then it implies that the port is closed.

**Advantages:**
- It avoids IDS and TCP three-way handshake.

**Disadvantages:**
- It works on the UNIX platform only.

**Tool:** Nmap (Zenmap `-sX` for Xmas scan, `-sF` for FIN scan, `-sN` for NULL scan)

### 4.7 TCP Maimon Scan
This scan technique is very similar to NULL, FIN, and Xmas scan, but the probe used here is FIN/ACK. In most cases, to determine if the port is open or closed, the RST packet should be generated as a response to a probe request. However, in many BSD systems, the port is open if the packet gets dropped in response to a probe.

Nmap interprets a port as open|filtered when there is no response from the Maimon scan probe even after many retransmissions. The port is closed if the probe gets a response as an RST packet. The port is filtered when the ICMP unreachable error (type 3, code 1, 2, 3, 9, 10, or 13) is returned from the target host.

**Tool:** Nmap (Zenmap `-sM` option)

### 4.8 ACK Flag Probe Scan
Attackers send TCP probe packets with the ACK flag set to a remote device and then analyze the header information (TTL and WINDOW field) of the received RST packets to find out if the port is open or closed. The ACK flag probe scan exploits the vulnerabilities within the BSD-derived TCP/IP stack. Thus, such scanning is effective only on those OSs and platforms on which the BSD derives TCP/IP stacks.

**Categories of ACK flag probe scanning:**

#### 4.8.1 TTL-Based ACK Flag Probe Scanning
In this scanning technique, you will first need to send ACK probe packets (several thousands) to different TCP ports and then analyze the TTL field value of the RST packets received.

**Tool:** Nmap (syntax `nmap –ttl [time] [target]`)

If the TTL value of the RST packet on a particular port is less than the boundary value of 64, then that port is open. Example: port 22 returned a TTL value of 50 (less than 64); all other ports returned a TTL value of 80 (greater than 64). Therefore, port 22 is open.

#### 4.8.2 Window-Based ACK Flag Probe Scanning
In this scanning technique, you will first need to send ACK probe packets (several thousands) to different TCP ports and then analyze the window field value of the received RST packets. The user can use this scanning technique when all the ports return the same TTL value.

**Tool:** Nmap (Zenmap `-sW` option)

If the window value of the RST packet on a particular port is non-zero, then that port is open. When the returned RST value is zero, then the port is closed. If there is no response even after many retransmissions and an ICMP unreachable error (type 3, code 1, 2, 3, 9, 10, or 13) is returned, then the port is inferred to be a filtered port.

**Advantages:**
- This type of scan can evade IDS in most cases.

**Disadvantages:**
- It is extremely slow and can exploit only older OSs with vulnerable BSD-derived TCP/IP stacks.

### 4.9 Checking the Filtering Systems of Target Networks
The ACK flag probe scanning technique also helps in checking the filtering systems of target networks. The attacker sends an ACK probe packet to check the filtering mechanism (firewalls) of packets employed by the target network.

Sending an ACK probe packet with a random sequence number and getting no response from the target means that the port is filtered (stateful firewall is present); an RST response from the target means that the port is not filtered (no firewall is present).

**Tool:** Nmap (Zenmap `-sA` option)

### 4.10 IDLE/IP ID Header Scan
The IDLE/IPID header scan is a TCP port scan method that can be used to send a spoofed source address to a computer to determine what services are available. It offers the complete blind scanning of a remote host. Most network servers listen on TCP ports; for example, web servers listen on port 80, and mail servers listen on port 25. A port is considered "open" if an application is listening on the port. One way to determine whether a port is open is to send a "SYN" (session establishment) packet to the port. The target machine returns a "SYN|ACK" (session request acknowledgement) packet if the port is open or an "RST" (reset) packet if the port is closed. A machine that receives an unsolicited SYN|ACK packet responds with an RST. An unsolicited RST is ignored.

Every IP packet on the Internet has an "IP identifier" (IPID) that uniquely identifies fragments of an original IP datagram. The OS increases the IPID for each packet sent. Thus, probing an IPID reveals to an attacker the number of packets sent since the last probe.

**Tool:** Nmap (Zenmap `-sI` option)

The attacker performs this scan by impersonating another computer via spoofing. The attacker does not send a packet from their IP address; instead, they use another host, often called a "zombie," to scan the remote host and identify open ports. In this attack, the attacker expects the sequence numbers of the zombie host, and if the remote host checks the IP of the scanning party, the IP of the zombie machine is displayed.

**IDLE Scan Steps:**

**Step 1 — Choose a "Zombie" and Probe Its Current IP Identification (IPID) Number:**
In the first step, the SYN+ACK packet is sent to the zombie machine to probe its IPID number. Here, the SYN+ACK packet is sent to probe the IPID number and not to establish a TCP connection (three-way handshake). As the zombie does not expect a SYN+ACK packet, it denies the connection by returning an RST packet. The RST packet sent by the zombie machine is analyzed to extract the IPID. Assume the zombie responds with IPID=31337. Furthermore, assume that the IPID is X.

**Step 2 — The attacker sends a SYN packet to the target machine on port 80, spoofing the IP address of the zombie:**
- **Step 2.1 (Open Port):** If the port is open, the target sends the SYN+ACK packet to the zombie (as the IP address was spoofed) to proceed with the three-way handshake. Because the zombie did not expect a SYN+ACK packet from the target machine, it responds with an RST packet. Because every IP packet has an IPID, which increases by one for every packet transmission, the zombie now uses the next available IPID, i.e., 31338 (X + 1).
- **Step 2.2 (Closed Port):** Assume that the port on the target is closed. Subsequently, upon receiving the SYN packet from the attacker, the target responds with an RST packet, and the zombie remains idle thereafter.

**Step 3 — Now, follow step 1 again to probe the IPID number:**
Send a SYN+ACK packet to the zombie, and it responds with an RST packet containing the IPID. Assuming that the port on the target was open and that the zombie has already sent an RST packet to the target, the IPID number is increased by 1. Now, the zombie responds with an RST packet to the attacker using its next IPID, i.e., 31339 (X + 2). Consequently, the IPID is increased by 2, which implies that the port on the target machine was open. Thus, using an idle scan, an attacker can identify the open ports and services on the target machine by spoofing their IP address with a zombie's IP address.

### 4.11 UDP Scan

#### 4.11.1 UDP Raw ICMP Port Unreachable Scanning
UDP port scanners use the UDP protocol instead of TCP. There is no three-way handshake for the UDP scan. The UDP protocol can be more challenging to use than TCP scanning because you can send a packet but you cannot determine whether the host is alive, dead, or filtered. However, you can use one ICMP that checks for open or closed ports. If you send a UDP packet to a port without an application bound to it, the IP stack will return an ICMP port unreachable packet. If any port returns an ICMP error, it will be closed, leaving the ports that did not answer if they are open or filtered through the firewall.

This happens because open ports do not have to send an acknowledgement in response to a probe, and closed ports are not even required to send an error packet.

**UDP Packets:** When you send a packet to a closed UDP port, most of the hosts send an ICMP_PORT_UNREACH error. Thus, you can determine whether a port is open if UDP packets or ICMP errors are not guaranteed to arrive. Thus, UDP scanners of this type must implement retransmission of packets that appear lost. UDP scanners interpret lost traffic as open ports.

**Tool:** Nmap (Zenmap `-sU` option)

In addition, this scanning technique is slow because it limits the ICMP error message rate as a form of compensation to machines that apply RFC 1812 section 4.3.2.8. A remote host will require access to the raw ICMP socket to distinguish closed ports from unreachable ports.

**Advantage:** The UDP scan is less informal with regard to an open port because there is no overhead of a TCP handshake. However, if ICMP is responding to each unavailable port, the total number of frames can exceed that from a TCP scan. Microsoft-based OSs do not usually implement any ICMP rate limiting; hence, this scan operates very efficiently on Windows-based devices.

**Disadvantages:**
- The UDP scan provides port information only. If additional information of the version is needed, the scan must be supplemented with a version detection scan (-sV) or the OS fingerprinting option (-O).
- The UDP scan requires privileged access; hence, this scan option is only available on systems with the appropriate user permissions.
- Most networks have massive amounts of TCP traffic; as a result, the efficiency of the UDP scan is low. The UDP scan will locate open ports and provide the security manager with valuable information for identifying successful attacker invasions on open UDP ports owing to spyware applications, Trojan horses, and other malicious software.

#### 4.11.2 UDP RECVFROM() and WRITE() Scanning
Although non-root users cannot read unreachable port errors directly, Linux informs you indirectly when it receives messages.

**Example:** For example, a second write() call to a closed port will usually fail. Various scanners, such as Netcat and Pluvial pscan.c, perform recvfrom() on non-blocking UDP sockets, and they usually return EAGAIN ("Try Again," errno 13) if the ICMP error has not been received or ECONNREFUSED ("Connection refused," errno 111) otherwise. This technique is used for determining open ports when non-root users use -u (UDP). Root users can also use the -l (lamer UDP scan) option to force this process.

### 4.12 SCTP INIT Scan
Stream Control Transport Protocol (SCTP) is a reliable message-oriented transport layer protocol. It is used as an alternative to the TCP and UDP protocols, as its characteristics are similar to those of TCP and UDP. SCTP is specifically used to perform multi-homing and multi-streaming activities. Some SCTP applications include discovering VoIP, IP telephony, and Signaling System 7/SIGnaling TRANsport (SS7/SIGTRAN)-related services. SCTP association comprises a four-way handshake method.

In SCTP, the INIT scan is performed quickly by scanning thousands of ports per second on a fast network not obstructed by a firewall offering a stronger sense of security. The SCTP INIT scan is very similar to the TCP SYN scan; comparatively, it is also stealthy and unobtrusive, as it cannot complete SCTP associations, hence making the connection half-open.

Attackers send INIT chunk to the target host. If the port is listening or open, it sends an acknowledgement as an INIT+ACK chunk. If the target is inactive and it is not listening, then it sends an acknowledgement as an ABORT chunk. After several retransmissions, if there is no response, then the port is indicated as a filtered port. The port is also indicated as a filtered port if the target server responds with an ICMP unreachable exception (type 3, code 0, 1, 2, 3, 9, 10, or 13).

**Tool:** Nmap (Zenmap `-sY` option)

**Advantages:**
- INIT scan can clearly differentiate between various ports such as open, closed, and filtered states.

### 4.13 SCTP COOKIE ECHO Scan
SCTP COOKIE ECHO scan is a more advanced type of scan. In this type of scan, attackers send the COOKIE ECHO chunk to the target, and if the target port is open, it will silently drop the packets onto the port and you will not receive any response from the target. If the target sends back the ABORT chunk response, then the port is considered as a closed port. The COOKIE ECHO chunk is not blocked by non-stateful firewall rule sets as in the INIT scan. Only an advanced IDS can detect the SCTP COOKIE ECHO scan.

**Tool:** Nmap (Zenmap `-sZ` option)

**Advantages:**
- The port scan is not as conspicuous as the INIT scan.

**Disadvantages:**
- SCTP COOKIE ECHO scan cannot differentiate clearly between open and filtered ports, and it shows the output as open|filtered in both cases.

### 4.14 SSDP and List Scan

#### 4.14.1 SSDP Scan
Simple Service Discovery Protocol (SSDP) is a network protocol that generally communicates with machines when querying them with routable IPv4 or IPv6 multicast addresses. The SSDP service controls communication for the Universal Plug and Play (UPnP) feature. It generally works when the machine is not firewalled; however, it can sometimes work through a firewall. The SSDP service will respond to a query sent over IPv4 or IPv6 broadcast addresses. This response includes information about the UPnP feature associated with it. The attacker uses SSDP scanning to detect UPnP vulnerabilities that may allow him/her to launch buffer overflow or DoS attacks.

The attacker may use the UPnP SSDP M-SEARCH information discovery tool to check whether the machine is vulnerable to UPnP exploits. The UPnP SSDP M-SEARCH information discovery tool gleans information from UPnP-enabled systems.

#### 4.14.2 List Scan
In a list scan, the discovery of the active network host is indirect. A list scan simply generates and prints a list of IPs/Names without actually pinging or scanning the hosts. As a result, the list scan shows all IP addresses as "not scanned" (0 hosts up). By default, a reverse DNS resolution is still carried out on each host by Nmap to learn their names.

**Tool:** Nmap (Zenmap `-sL` option)

**Advantages:**
- A list scan can perform a good sanity check.
- The list scan detects incorrectly defined IP addresses in the command line or in an option file. It primarily repairs the detected errors to run any "active" scan.

### 4.15 IPv6 Scan
IPv6 increases the size of the IP address space from 32 bits to 128 bits to support higher levels of the addressing hierarchy. Traditional network scanning techniques are computationally less feasible because of the larger search space (64 bits of host address space, or 2^64 addresses) provided by IPv6 in a subnet. Scanning the IPv6 network is more difficult and complex compared to IPv4. Additionally, a number of scanning tools do not support ping sweeps on IPv6 networks. Attackers need to harvest IPv6 addresses from network traffic, recorded logs, or "Received from" and other header lines in archived email or Usenet news messages to identify IPv6 addresses for subsequent port scanning. However, scanning an IPv6 network provides a large number of hosts in a subnet; if an attacker can compromise one subnet host, he/she can probe the "all hosts" link local multicast address if the hosts numbers are sequential or use any regular scheme. An attacker needs to analyze 2^64 addresses to verify if a particular open service is running on a host in that subnet. At a conservative rate of one probe per second, such a scan would take about 5 billion years to complete.

Attackers can use Nmap to perform IPv6 scanning.

**Tool:** Nmap (Zenmap `-6` option)

### 4.16 Port Scanning with AI

**Example 1 — Prompt:** "Use Nmap to find open ports on target IP 10.10.1.11"

**Example 2 — Prompt:** "Perform stealth scan on target IP 10.10.1.11 and display the results"

**Example 3 — Prompt:** "Perform an XMAS scan on target IP 10.10.1.11"

**Command:**
```bash
nmap -sX 10.10.1.11
```
- `-sX` — Specifies an XMAS scan, which sends packets with the FIN, URG, and PSH flags set.

**Example 4 — Prompt:** "Use Nmap to scan for open ports and services against a list of IP addresses in scan1.txt and copy only the port, service and version information with the respective IP address to a new file called scan3.txt"

**Command:**
```bash
nmap -sV -iL scan1.txt --open | awk '/Nmap scan report for/{ip=$NF}/^[0-9]+\/tcp/{print ip " : " $0}' > scan3.txt
```
- `-sV` — Enables version detection during the scan, attempting to determine the version of services running on the target ports.
- `-iL scan1.txt` — Specifies the input file containing a list of target IP addresses or hostnames to scan.
- `--open` — Tells Nmap to only display open ports and hosts.
- `awk '...'` — Pipes the output of Nmap to `awk` to extract the IP addresses and relevant port information.
- `> scan3.txt` — Redirects the final processed output to scan3.txt.

**Example 5 — Prompt:** "Use Metasploit to discover open ports on the IP address 10.10.1.22"

**Command:**
```bash
msfconsole -q -x "use auxiliary/scanner/portscan/tcp; set RHOSTS 10.10.1.22; run; exit"
```

### 4.17 Service Version Discovery
Every port is assigned a specific service, and every service has its own version. Some versions of the protocols are insecure, and they can allow attackers to compromise the machine by exploiting this vulnerability. Service version detection helps attackers to obtain information about the running services and their versions on a target system. By obtaining accurate service version numbers, an attacker can determine which exploits the target system is vulnerable to.

The version detection technique is nothing but examination of the TCP and UDP ports. The probes from the Nmap service-probes database are used for querying various services and matching expressions for recognizing and parsing responses.

**Tool:** Nmap (Zenmap `-sV` option)

#### 4.17.1 Service Version Discovery with AI

**Prompt:** "Use Nmap to scan open ports, MAC details, services running on open ports with their versions on target IP 10.10.1.11"

**Command:**
```bash
nmap -sV --reason -v -sT 10.10.1.11
```
- `-sV` — Enables service version detection to determine service and application versions.
- `--reason` — Displays the reason for the port state (open, closed, filtered, etc.).
- `-v` — Increases verbosity level to provide more detailed output.
- `-sT` — Performs TCP connect scanning, which involves establishing a full TCP connection to each port being scanned.

### 4.18 Nmap Scan Time Reduction Techniques
In Nmap, performance and accuracy take high priority, and this can be achieved only by reducing the long scan time. The important techniques for reducing the scan time are as follows:

**Omit Non-critical Tests:**
- Avoiding an intense scan if only a minimal amount of information is required.
- The number of ports scanned can be limited using specific commands.
- The port scan (-sn) can be skipped if and only if one has to check whether the hosts are online or not.
- Advanced scan types (-sC, -sV, -O, --traceroute, and -A) can be avoided.
- The DNS resolution should be turned on only when it is necessary.

**Optimize Timing Parameters:** To control the scan activity, Nmap provides the -T option for scanning ranging from high-level to low-level timing aggressiveness. This can be extremely useful for scanning highly filtered networks.

**Separate and Optimize UDP Scans:** As many vulnerable services use the UDP protocol, scanning the UDP protocol is vital, and it should be scanned separately, as TCP scans have different performance requirements and timing characteristics. Moreover, the UDP scan is more affected by the ICMP error rate-limiting compared to the TCP scan.

**Upgrade Nmap:** It is always advisable to use the upgraded version of Nmap as it contains many bug fixes, important algorithmic enhancements, and high-performance features such as local network ARP scanning.

**Execute Concurrent Nmap Instances:** Running Nmap against the whole network usually makes the system slower and less efficient. Nmap supports parallelization and it can also be customized according to specific needs. It becomes very efficient by getting an idea of the network reliability while scanning a larger group. The overall speed of the scan can be improved by dividing it into many groups and running them simultaneously.

**Scan from a Favorable Network Location:** It is always advisable to run Nmap from the host's local network to the target while in the internal network. External scanning is obligatory when performing firewall testing or when the network should be monitored from the external attacker's viewpoint.

**Increase Available Bandwidth and CPU Time:** By increasing the available bandwidth or CPU power, the Nmap scan time can be reduced. This can be done by installing a new data line or stopping any running applications. Nmap is controlled by its own congestion control algorithms, so that network flooding can be prevented. This improves its accuracy. The Nmap bandwidth usage can be tested by running it in the verbose mode -v.

---

## 5. OS DISCOVERY (BANNER GRABBING / OS FINGERPRINTING)

An attacker uses OS discovery or banner grabbing techniques to identify network hosts running applications and OS versions with known exploits. This section introduces you to banner grabbing, its types, and banner grabbing tools.

### 5.1 OS Discovery / Banner Grabbing
Banner grabbing, or "OS fingerprinting," is a method used to determine the OS that is running on a remote target system. It is an important scanning method, as the attacker will have a higher probability of success if the OS of the target system is known (many vulnerabilities are OS-specific). The attacker can then formulate an attack strategy based on the OS of the target system.

There are two methods for banner grabbing: spotting the banner while trying to connect to a service, such as an FTP site, and downloading the binary file/bin/ls to check the system architecture.

A more advanced fingerprinting technique depends on stack querying, which transfers the packets to the network host and evaluates them by the reply. The first stack-querying method designed with regard to the TCP mode of communication evaluates the response to connection requests. The next method, known as initial sequence number (ISN) analysis, identifies the differences in random number generators found in the TCP stack. ICMP response analysis is another method used to fingerprint an OS. It consists of sending ICMP messages to a remote host and evaluating the reply.

### 5.2 Active Banner Grabbing
Active banner grabbing applies the principle that an OS's IP stack has a unique way of responding to specially crafted TCP packets. This happens because of different interpretations that vendors apply while implementing the TCP/IP stack on a particular OS. In active banner grabbing, the attacker sends a variety of malformed packets to the remote host, and the responses are compared with a database. Responses from different OS vary because of differences in TCP/IP stack implementation.

For instance, the scanning utility Nmap uses a series of nine tests to determine an OS fingerprint or banner grabbing:

| Test | Description |
|------|-------------|
| Test 1 | A TCP packet with the SYN and ECN-Echo flags enabled is sent to an open TCP port. |
| Test 2 | A TCP packet with no flags enabled is sent to an open TCP port. This type of packet is a NULL packet. |
| Test 3 | A TCP packet with the URG, PSH, SYN, and FIN flags enabled is sent to an open TCP port. |
| Test 4 | A TCP packet with the ACK flag enabled is sent to an open TCP port. |
| Test 5 | A TCP packet with the SYN flag enabled is sent to a closed TCP port. |
| Test 6 | A TCP packet with the ACK flag enabled is sent to a closed TCP port. |
| Test 7 | A TCP packet with the URG, PSH, and FIN flags enabled is sent to a closed TCP port. |
| Test 8 PU (Port Unreachable) | A UDP packet is sent to a closed UDP port. The objective is to extract an "ICMP port unreachable" message from the target machine. |
| Test 9 TSeq (TCP Sequence ability test) | This test tries to determine the sequence generation patterns of the TCP initial sequence numbers (also known as TCP ISN sampling), the IP identification numbers (also known as IPID sampling), and the TCP timestamp numbers. It sends six TCP packets with the SYN flag enabled to an open TCP port. |

The objective of these tests is to find patterns in the initial sequence of numbers that the TCP implementations chose while responding to a connection request. They can be categorized into groups, such as traditional 64K (many old UNIX boxes), random increments (newer versions of Solaris, IRIX, FreeBSD, Digital UNIX, Cray, and many others), or true random (Linux 2.0.*, OpenVMS, newer AIX, etc.). Windows boxes use a "time-dependent" model in which the ISN is incremented by a fixed amount for each occurrence.

### 5.3 Passive Banner Grabbing
Passive banner grabbing also depends on the differential implementation of the stack and the various ways in which an OS responds to packets. However, instead of relying on scanning the target host, passive fingerprinting captures packets from the target host via sniffing to study telltale signs that can reveal an OS.

**Passive banner grabbing includes:**
- **Banner grabbing from error messages:** Error messages provide information, such as type of server, type of OS, and SSL tools used by the target remote system.
- **Sniffing the network traffic:** Capturing and analyzing packets from the target enables an attacker to determine the OS used by the remote system.
- **Banner grabbing from page extensions:** Looking for an extension in the URL may help in determining the application version. For example, .aspx => IIS server and Windows platform.

**The four areas that typically determine the OS:**
| Parameter | Description |
|-----------|-------------|
| TTL (time to live) | What does the OS set as the Time To Live on the outbound packet? |
| Window Size | What is the Window size set by the OS? |
| DF (Don't Fragment) bit | Does the OS set the DF bit? |
| TOS (Type of Service) | Does the OS set the TOS, and if so, what setting is it? |

Passive fingerprinting is neither fully accurate nor limited to these four signatures. However, one can improve its accuracy by looking at several signatures and combining the information.

**Analysis of a sniffed packet for passive fingerprinting:**
```
2024-03-15 11:5.330465 10.10.1.11 -> 10.10.1.22
Time To Live:128
Protocol: ICMP(1)
Fragment Offset: 0
Differentiated Service Field: 0x00 (DSC, CSO, ECN, NOT-ECT
Ack: 0xE3C65D7 Win: 0x7D78
```

According to the four criteria:
- **TTL:** 45 (original TTL set to 64 after 19 hops — indicates Linux or FreeBSD)
- **Window Size:** 0x7D78 (or 32120 in decimal — default window size used by Linux)
- **DF:** The DF bit is set
- **TOS:** 0x0

Compare this information with a database of signatures. Using the information obtained from the packet, specifically the TTL and the window size, one can compare the results with the database of signatures and determine the OS with some degree of confidence (in this case, Linux kernel 2.2.x).

Passive fingerprinting limitations:
- Applications that build their own packets (e.g., Nmap, Hunt, Nemesis) will not use the same signatures as the OS.
- It is relatively simple for a remote host to adjust the TTL, window size, DF, or TOS setting on the packets.

Passive fingerprinting uses:
- Stealthy fingerprinting to determine the OS of a potential target such as a web server (request a web page and then analyze the sniffer traces).
- Identifying remote proxy firewalls.
- Identifying rogue systems.

### 5.4 Why Banner Grabbing?
An attacker uses banner grabbing to identify the OS used on the target host and thus determine the system vulnerabilities and exploits that might work on that system to carry out further attacks.

### 5.5 How to Identify Target System OS
By analyzing certain parameters/fields in these protocols, one can reveal the details of the OS. Parameters such as Time to Live (TTL) and TCP window size in the IP header of the first packet in a TCP session help identify the OS running on the target machine.

**TTL and TCP Window size values for OS:**

| Operating System | Time To Live | TCP Window Size |
|------------------|--------------|-----------------|
| Linux | 64 | 5840 |
| FreeBSD | 64 | 65535 |
| OpenBSD | 255 | 16384 |
| Windows | 128 | 65,535 bytes to 1 Gigabyte |
| Cisco Routers | 255 | 4128 |
| Solaris | 255 | 8760 |
| AIX | 255 | 16384 |

Attackers can use various tools to perform OS discovery on the target machine, including Wireshark, Nmap, Unicornscan, and Nmap Script Engine. Attackers can also adopt the IPv6 fingerprinting method to grab the target OS details.

### 5.6 OS Discovery using Wireshark
**Source:** https://www.wireshark.org

To identify the target OS, sniff/capture the response generated from the target machine to the request-originated machine using packet-sniffing tools such as Wireshark, etc., and observe the TTL and TCP window size fields in the first captured TCP packet. By comparing these values with those in the above table, you can determine the target OS that has generated the response.

### 5.7 OS Discovery using Nmap and Unicornscan

#### 5.7.1 OS Discovery using Nmap
**Source:** https://nmap.org

To exploit the target, it is highly essential to identify the OS running on the target machine. Attackers can employ various tools to acquire the OS details of the target. Nmap is one of the effective tools for performing OS discovery activities. In Zenmap, the `-O` option is used to perform OS discovery, which displays the OS details of the target machine.

#### 5.7.2 OS Discovery using Unicornscan
**Source:** https://sourceforge.net

In Unicornscan, the OS of the target machine can be identified by observing the TTL values in the acquired scan result. To perform Unicornscan, the syntax `#unicornscan [target IP address]` is used. As shown in the screenshot, the ttl value acquired after the scan is 128; hence, the OS is possibly Microsoft Windows.

### 5.8 OS Discovery using Nmap Script Engine
**Source:** https://nmap.org

Nmap Scripting Engine (NSE) in Nmap can be used to automate a wide variety of networking tasks by allowing users to write and share scripts. These scripts can be executed parallelly with the same efficiency and speed as Nmap. Attackers can also use various scripts in the Nmap Script Engine for performing OS discovery on the target machine. For example, in Nmap, `smb-os-discovery` is an inbuilt script used for collecting OS information on the target machine through the SMB protocol.

In Zenmap, NSE can be generally activated using the `-sC` option. If the custom scripts are to be specified, then attackers can use the `--script` option. The NSE results will be displayed with both the Nmap normal and XML outputs.

### 5.9 OS Discovery using IPv6 Fingerprinting
**Source:** https://nmap.org

IPv6 Fingerprinting is another technique used to identify the OS running on the target machine. It has the same functionality as IPv4, such as sending probes, waiting and collecting the responses, and matching them with the database of fingerprints. The difference between IPv6 and IPv4 fingerprinting is that IPv6 uses several additional advanced IPv6-specific probes along with a separate IPv6-specific OS detection engine. Nmap sends nearly 18 probes in the following order to identify the target OS using the IPv6 fingerprinting method:

1. Sequence generation (S1–S6)
2. ICMPv6 echo (IE1)
3. ICMPv6 echo (IE2)
4. Node Information Query (NI)
5. Neighbor Solicitation (NS)
6. UDP (U1)
7. TCP explicit congestion notification (TECN)
8. TCP (T2–T7)

**Tool:** Nmap (Zenmap `-6` option along with `-O` option)

**Syntax:**
```
# nmap -6 -O [target]
```

### 5.10 OS Discovery with AI

**Example 1 — Prompt:** "Use TTL to identify the operating system running on the target IP address 10.10.1.11"

**Command:**
```bash
ping -c 1 10.10.1.11 && echo "Check the TTL value from the response to infer the OS (Linux/Unix: 64, Windows: 128)"
```
- `ping -c 1 10.10.1.11` — Initiates a single ICMP echo request to the target IP address (10.10.1.11) to determine its reachability.
- `&&` — Indicates that the following command will be executed if the preceding command (ping) is successful.
- `echo "..."` — Displays a message instructing to check the time-to-live (TTL) value from the response to infer the operating system. Typically, TTL values of 64 indicate Linux/Unix systems, while TTL values of 128 indicate Windows systems.

**Example 2 — Prompt:** "Use TTL to identify the operating system running on the target IP address 10.10.1.9"

**Command:**
```bash
ping -c 1 10.10.1.9 | grep "ttl"
```
- `ping -c 1 10.10.1.9` — Initiates a single ICMP echo request to the target IP address (10.10.1.9) to determine its reachability.
- `grep "ttl"` — Pipes the output of the ping command to grep, which filters the output to display lines containing "ttl", which includes the TTL value of the response packet. This allows for inferring the operating system based on the TTL value.

**Example 3 — Prompt:** "Use Nmap script engine to perform OS discovery on the target IP addresses in scan1.txt"

**Command:**
```bash
nmap -iL scan1.txt -O --script=default --script-args=newtargets -oN os_discovery_results.txt
```
- `-iL scan1.txt` — Specifies the input file containing the list of target IP addresses (scan1.txt).
- `-O` — Enables OS detection to identify the operating systems running on the target IP addresses.
- `--script=default` — Specifies to run default scripts provided by Nmap.
- `--script-args=newtargets` — Instructs Nmap to treat the targets as new and re-scan them, which may improve accuracy in OS detection.
- `-oN os_discovery_results.txt` — Specifies the output file to save the OS discovery results.

---

## 6. AUTOMATED NETWORK SCANNING SCRIPT WITH AI

**Prompt:** "Develop a script that will automate network scanning efforts and find out live systems, open ports, running services, service versions, etc. on target IP range 10.10.1.0/24"

**Script:**
```bash
#!/bin/bash
nmap -sP 10.10.1.0/24 -oG - | awk '/Up$/{print $2}' > live_hosts.txt &&
nmap -iL live_hosts.txt -sV -oA scan_results &&
cat scan_results.nmap
```

**Explanation:**
- The script first utilizes Nmap to perform a ping scan (-sP) on the IP range 10.10.1.0/24 to discover live hosts. The -oG - option is used to output the results in greppable format, which is then piped (|) to awk to extract the IP addresses of live hosts and save them to a file named live_hosts.txt.
- Next, the script uses Nmap again to scan the live hosts listed in live_hosts.txt for open ports and service versions (-sV). The -oA option is used to save the scan results in various formats (normal, XML, and greppable) with the prefix scan_results.
- Finally, the script displays the scan results stored in the scan_results.nmap file using cat.

This bash script automates network scanning efforts and provides detailed information about live systems, open ports, running services, and service versions on the target IP range 10.10.1.0/24.

---

## 7. SCANNING BEYOND IDS AND FIREWALLS

Intrusion detection systems (IDS) and firewalls are security mechanisms intended to prevent an attacker from accessing a network. However, even IDS and firewalls have some security limitations. Attackers try to launch attacks to exploit these limitations. Attackers can send intended packets to the target that evade the IDS/firewall by implementing the following techniques:

- Packet Fragmentation
- Source Routing
- Source Port Manipulation
- IP Address Decoy
- IP Address Spoofing
- MAC Address Spoofing
- Creating Custom Packets
- Randomizing Host Order
- Sending Bad Checksums
- Proxy Servers
- Anonymizers

### 7.1 Packet Fragmentation
Packet fragmentation refers to the splitting of a probe packet into several smaller packets (fragments) while sending it to a network. When these packets reach a host, the IDS and firewalls behind the host generally queue all of them and process them one by one. However, since this method of processing involves greater CPU and network resource consumption, the configuration of most IDS cause them to skip fragmented packets during port scans.

Therefore, attackers use packet fragmentation tools such as Nmap to split the probe packet into smaller packets that circumvent the port-scanning techniques employed by IDS. Once these fragments reach the destined host, they are reassembled to form a single packet.

#### SYN/FIN Scanning Using IP Fragments
SYN/FIN scanning using IP fragments is not a new scanning method but a modification of previous techniques. This process of scanning was developed to avoid false positives generated by other scans because of a packet filtering device on the target system. The TCP header splits into several packets to evade the packet filter. For any transmission, every TCP header must have the source and destination port for the initial packet (8-octet, 64-bit). The initialized flags in the next packet allow the remote host to reassemble the packets upon receipt via an Internet protocol module that detects the fragmented data packets using field-equivalent values of the source, destination, protocol, and identification.

In this scan, the system splits the TCP header into several fragments and transmits them over the network. However, IP reassembly on the server side may result in unpredictable and abnormal results, such as fragmentation of the IP header data. Some hosts may fail to parse and reassemble the fragmented packets, which may lead to crashes, reboots, or even network device monitoring dumps.

Some firewalls might have rule sets that block IP fragmentation queues in the kernel (e.g., CONFIG_IP_ALWAYS_DEFRAG option in the Linux kernel), although this is not widely implemented because of its adverse effects on performance. Since many IDS use signature-based methods to indicate scanning attempts on IP and/or TCP headers, the use of fragmentation will often evade this type of packet filtering and detection, resulting in a high probability of causing problems on the target network. Attackers use the SYN/FIN scanning method with IP fragmentation to evade this type of filtering and detection.

**Tool:** Nmap (Zenmap)

### 7.2 Source Routing
An IP datagram contains various fields, including the IP options field, which stores source routing information and includes a list of IP addresses through which the packet travels to its destination. As the packet travels through the nodes in the network, each router examines the destination IP address and chooses the next hop to direct the packet to the destination.

When attackers send malformed packets to a target, these packets hop through various routers and gateways to reach the destination. In some cases, the routers in the path might include configured firewalls and IDS that block such packets. To avoid them, attackers enforce a loose or strict source routing mechanism, in which they manipulate the IP address path in the IP options field so that the packet takes the attacker-defined path (without firewall-/IDS-configured routers) to reach the destination, thereby evading firewalls and IDS.

### 7.3 Source Port Manipulation
Source port manipulation is a technique used for bypassing the IDS/firewall, where the actual port numbers are manipulated with common port numbers for evading certain IDS and firewall rules. The main security misconfigurations occur because of blindly trusting the source port number. The administrator mostly configures the firewall by allowing the incoming traffic from well-known ports such as HTTP, DNS, FTP, etc. The firewall can simply allow the incoming traffic from the packets sent by the attackers using such common ports.

Although the firewalls can be made secure using application-level proxies or protocol-parsing firewall elements, this technique helps the attacker to bypass the firewall rules easily. The attacker tries to manipulate the original port number with the common port numbers, which can easily bypass the IDS/firewall.

**Tool:** Nmap (Zenmap `-g` or `--source-port` option)

### 7.4 IP Address Decoy
The IP address decoy technique refers to generating or manually specifying IP addresses of the decoys to evade IDS/firewalls. It appears to the target that the decoys as well as the host(s) are scanning the network. This technique makes it difficult for the IDS/firewall to determine which IP address is actually scanning the network and which IP addresses are decoys.

The Nmap scanning tool comes with a built-in scan function called a decoy scan, which cloaks a scan with decoys. This technique generates multiple IP addresses to perform a scan, thus making it difficult for the target security mechanisms such as IDS, firewalls, etc., to identify the original source from the registered logs. The target IDS might report scanning from 5–10 IP addresses; however, it cannot differentiate between the actual scanning IP address and the innocuous decoy IPs.

**Two types of decoy scans using Nmap:**

1. **Random decoys:**
```bash
nmap -D RND:10 [target]
```
Nmap automatically generates a random number of decoys for the scan and randomly positions the real IP address between the decoy IPs.

Example: Assume that 10.10.10.10 is the target IP address to be scanned.
```bash
# nmap -D RND:10 10.10.10.10
```

2. **Manual decoy list:**
```bash
nmap -D decoy1,decoy2,decoy3,...,ME,… [target]
```
Using this command, you can manually specify the IP addresses of the decoys to scan the victim's network. Here, you have to separate each decoy IP with a comma (,) and you can optionally use the ME command to position your real IP in the decoy list. If you place ME in the 4th position of the command, your real IP will be positioned at the 4th position accordingly. This is an optional command, and if you do not mention ME in your scan command, then Nmap will automatically place your real IP in any random position.

Example: Assume that 10.10.1.19 is the real source IP and 10.10.1.11 is the target IP address to be scanned.
```bash
# nmap -D 192.168.0.1,172.120.2.8,192.168.2.8,10.10.1.19,10.10.1.5 10.10.1.11
```

These decoys can be generated in both initial ping scans such as ICMP, SYN, ACK, etc., and during the actual port scanning phase.

IP address decoy is a useful technique for hiding your IP address. However, it will not be successful if the target employs active mechanisms such as router path tracing, response dropping, etc. Moreover, using many decoys can slow down the scanning process and affect the accuracy of the scan.

### 7.5 IP Address Spoofing
Most firewalls filter packets based on the source IP address. These firewalls examine the source IP address and determine whether the packet is coming from a legitimate source or an illegitimate source. The IDS filters packets from illegitimate sources. Attackers use IP spoofing technique to bypass such IDS/firewalls.

IP address spoofing is a hijacking technique in which an attacker obtains a computer's IP address, alters the packet headers, and sends request packets to a target machine, pretending to be a legitimate host. The packets appear to be sent from a legitimate machine but are actually sent from the attacker's machine, while his/her machine's IP address is concealed. When the victim replies to the address, it goes back to the spoofed address and not to the attacker's real address.

Attackers mostly use IP address spoofing to perform DoS attacks. When the attacker sends a connection request to the target host, the target host replies to the spoofed IP address. When spoofing a nonexistent address, the target replies to a nonexistent system and then hangs until the session times out, thus consuming a significant amount of its own resources.

**IP spoofing using Hping3:**
```bash
hping3 www.certifiedhacker.com -a 7.7.7.7
```
You can use Hping3 to perform IP spoofing. The above command helps you to send arbitrary TCP/IP packets to network hosts.

**Note:** You will not be able to complete the three-way handshake and open a successful TCP connection with spoofed IP addresses.

### 7.6 MAC Address Spoofing
Network firewalls filter packets based on the source media access control (MAC) address. They examine the MAC address in the packet header and determine whether the packets originate from a legitimate source. Firewalls allow traffic from specific sources using MAC filtering rules and restrict packets that do not satisfy the filtering rules. To avoid these restrictions, attackers use MAC spoofing techniques, in which they employ fake MAC addresses and masquerade as legitimate users to scan the hosts located behind the firewall.

The MAC address spoofing technique allows attackers to send request packets to the target machine/network, pretending to be a legitimate host. Attackers use the Nmap tool to evade firewalls via MAC address spoofing.

**Performing MAC Address Spoofing to Scan Beyond IDS and Firewall Using Nmap:**

Attackers use the `--spoof-mac` Nmap option to choose or set a specific MAC address for packets and send them to the target system/network.

1. **Random MAC address:**
```bash
nmap -sT -Pn --spoof-mac 0 [Target IP]
```
The above command automatically generates a random MAC address and attaches it to the packets in place of the original MAC address while performing host scanning. Here, `--spoof-mac 0` represents the randomization of the MAC address.

2. **Vendor-based MAC address:**
```bash
nmap -sT -Pn --spoof-mac [Vendor] [Target IP]
```
The above command allows attackers to opt for a MAC address from the vendor and spoof it by attaching it to the packets in place of the original MAC address during the scan. This type of scan allows attackers to scan in the hidden mode, as the original MAC address is not recorded in the firewall logs. `--spoof-mac [vendor]` represents the randomization of the MAC address based on the specified vendor.

3. **Manual MAC address:**
```bash
nmap -sT -Pn --spoof-mac [new MAC] [Target IP]
```
The above command allows attackers to manually choose or set a new MAC address for the packets sent during the scanning process. `--spoof-mac [new MAC]` represents manually setting the MAC address.

### 7.7 Creating Custom Packets
The attacker creates and sends custom packets to scan the intended target beyond the IDS/firewalls. Various techniques are used to create custom packets.

#### Creating Custom Packets by using Packet Crafting Tools
Attackers create custom TCP packets to scan the target by bypassing the firewalls. Attackers use various packet crafting tools such as Colasoft packet builder (https://www.colasoft.com), NetScanTools Pro (https://www.netscantools.com), etc., to scan the target that is beyond the firewall. Packet crafting tools craft and send packet streams (custom packets) using different protocols at different transfer rates.

**Colasoft Packet Builder** (https://www.colasoft.com)
Colasoft Packet Builder is a tool that allows an attacker to create custom network packets and helps security professionals assess the network. The attacker can select a TCP packet from the provided templates and change the parameters in the decoder, hexadecimal, or ASCII editor to create a packet. In addition to building packets, Colasoft Packet Builder supports saving packets to packet files and sending packets to the network.

**Three views in the Packet Builder:**
- **Packet List:** Displays all the constructed packets. When you select one or more packets in Packet List, the first highlighted packet is displayed in both Decode Editor and Hex Editor for editing.
- **Hex Editor:** The data of the packet are represented as hexadecimal values and ASCII characters; nonprintable characters are represented by a dot (".") in the ASCII section. You can edit either the hexadecimal values or the ASCII characters.
- **Decode Editor:** Allows the attacker to edit packets without remembering the value length, byte order, and offsets. You can select a field and change the value in the edit box.

For creating a packet, you can use the add or insert packet command in the Edit menu or the Toolbar to create a new packet. The attacker can send a constructed packet to wire directly and control how Colasoft Packet Builder sends the packets, specifying, for example, the interval between packets, loop times, and delay between loops.

This packet builder audits networks and checks the network protection against attacks and intruders. Attackers may use this packet builder to create fragmented packets to bypass network firewalls and IDS systems. They can also create packets and flood the victim with a very large number of packets, which could result in DoS attacks.

### 7.8 Randomizing Host Order
The attacker scans the number of hosts in the target network in a random order to scan the intended target that is lying beyond the firewall. The option used by Nmap to scan with a random host order is `--randomize-hosts`.

This technique instructs Nmap to shuffle each group of 16384 hosts before scanning with slow timing options, thus making the scan less notable to network monitoring systems and firewalls. If larger group sizes are randomized, the PING_GROUP_SZ should be increased in nmap.h and it should be compiled again. Another method can be followed by generating the target IP list with the list scan command `-sL -n -oN [filename]` and then randomizing it with a Perl script and providing the whole list to Nmap using the `-iL` command.

### 7.9 Sending Bad Checksums
The attacker sends packets with bad or bogus TCP/UDP checksums to the intended target to avoid certain firewall rule sets. TCP/UDP checksums are used to ensure data integrity. Sending packets with incorrect checksums can help attackers to acquire information from improperly configured systems by checking for any response. If there is a response, then it is from the IDS or firewall, which did not verify the obtained checksum. If there is no response or the packets are dropped, then it can be inferred that the system is configured. This technique instructs Nmap to send packets with invalid TCP, UDP, or SCTP checksums to the target host. The option used by Nmap is `--badsum`.

### 7.10 Proxy Servers
A proxy server is an application that can serve as an intermediary for connecting with other computers.

**A proxy server is used:**
- As a firewall and to protect the local network from external attacks.
- As an IP address multiplexer that allows several computers to connect to the Internet when you have only one IP address (NAT/PAT).
- To anonymize web surfing (to some extent).
- To extract unwanted content, such as ads or "unsuitable" material (using specialized proxy servers).
- To provide some protection against hacking attacks.
- To save bandwidth.

**How a proxy server works:** Initially, when you use a proxy to request a particular web page on an actual server, the proxy server receives it. The proxy server then sends your request to the actual server on your behalf. It mediates between you and the actual server to transmit and respond to the request. In this process, the proxy receives the communication between the client and the destination application. To take advantage of a proxy server, an attacker must configure client programs so that they can send their requests to the proxy server instead of the final destination.

**Why Attackers Use Proxy Servers:** It is easier for an attacker to attack or hack a particular system than to conceal the attack source. Therefore, the primary challenge for an attacker is to hide his/her identity so that he/she cannot be traced. Thus, the attacker uses a proxy server to avoid attack detection by masking his/her IP address. When the attacker uses a proxy to connect to the target system, the server logs will record the proxy's source address rather than the attacker's source address. Proxy sites help the attacker to browse the Internet anonymously and access blocked sites (i.e., evade firewall restrictions). Thus, the attacker can surf restricted sites anonymously without using the source IP address.

**Attackers use proxy servers:**
- To hide the actual source of a scan and evade certain IDS/firewall restrictions.
- To hide the source IP address so that they can hack without any legal corollary.
- To mask the actual source of the attack by employing a fake source address of the proxy.
- To remotely access intranets and other website resources that are normally off limits.
- To interrupt all the requests sent by a user and transmit them to a third destination; hence, victims will only be able to identify the proxy server address.
- To chain multiple proxy servers to avoid detection.

#### Free Proxy Servers
Some free proxy servers are available on the Internet. In the Google search engine, type "Free Proxy Servers" to see a list of such servers. Select one from this list and download and install it to browse anonymously without revealing your legitimate IP address.

#### Proxy Chaining
Proxy chaining helps an attacker to increase his/her Internet anonymity. Internet anonymity depends on the number of proxies used for fetching the target application; the larger the number of proxy servers used, the greater is the attacker's anonymity.

**Proxy chaining process:**
1. The user requests a resource from the destination.
2. A proxy client in the user's system connects to a proxy server and passes the request to the proxy server.
3. The proxy server strips the user's identification information and passes the request to the next proxy server.
4. This process is repeated by all the proxy servers in the chain.
5. Finally, the unencrypted request is passed to the web server.

**Proxy Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| Proxy Switcher | https://www.proxyswitcher.com | Allows attackers to surf the Internet anonymously without disclosing their IP address. Helps attackers to access various blocked sites in the organization. Avoids all sorts of limitations imposed by target sites. |
| CyberGhost VPN | https://www.cyberghostvpn.com | Hides the attacker's IP and replaces it with a selected IP, allowing him or her to surf anonymously and access blocked or censored content. Encrypts the connection and does not keep logs. |
| Burp Suite | https://www.portswigger.net | — |
| Tor | https://www.torproject.org | — |
| Hotspot Shield | https://www.hotspotshield.com | — |
| Proxifier | https://www.proxifier.com | — |
| IPRoyal Residential Proxy | https://iproyal.com | — |

### 7.11 Anonymizers
An anonymizer is an intermediate server placed between an end user and a website that accesses the website on their behalf and makes web surfing activities untraceable. Anonymizers allow users to bypass Internet censorship. An anonymizer eliminates all identifying information (IP address) from the system while surfing the Internet, thereby ensuring privacy. It encrypts the data transferred from a computer to the Internet service provider (ISP). Most anonymizers can anonymize web (HTTP:), File Transfer Protocol (FTP:), and gopher (gopher:) Internet services.

**To visit a page anonymously:** Visit your preferred anonymizer site and enter the name of the target website in the anonymization field. Alternatively, set your browser home page to point to an anonymizer to anonymize subsequent web access. You can choose to anonymously provide passwords and other information to sites without revealing any additional information, such as your IP address. Attackers may configure an anonymizer as a permanent proxy server by making the site name the setting for the HTTP, FTP, Gopher, and other proxy options in their application configuration menu, thereby cloaking their malicious activities.

**Why Use an Anonymizer?**
- Ensuring privacy: Protect your identity by making your web navigation activities untraceable.
- Accessing government-restricted content: Most governments prevent their citizens from accessing certain websites or content deemed inappropriate or sensitive. However, these sites can still be accessed using an anonymizer located outside the target country.
- Protection against online attacks: An anonymizer can protect you from all instances of online pharming attacks by routing all customer Internet traffic via its protected DNS server.
- Bypassing IDS and firewall rules: Firewalls are typically bypassed by employees or students accessing websites that they are not supposed to access. An anonymizer service gets around your organization's firewall by setting up a connection between your computer and the anonymizer service. Thus, firewalls see only the connection from your computer to the anonymizer's web address.

**Types of Anonymizers:**

| Type | Description |
|------|-------------|
| **Networked Anonymizers** | First transfers your information through a network of Internet-connected computers before passing it on to the website. Because the information passes through several Internet computers, it becomes cumbersome for anyone trying to track your information to establish the connection between you and the anonymizer. Example: If you want to visit any web page, you have to make a request. The request will first pass through A, B, and C Internet computers before going to the website. Advantage: Complication of the communications makes traffic analysis complex. Disadvantage: Any multi-node network communication incurs some degree of risk of compromising confidentiality at each node. |
| **Single-Point Anonymizers** | First transfer your information through a website before sending it to the target website and then pass back the information gathered from the target website to you via the website to protect your identity. Advantage: Arms-length communication hides the IP address and related identifying information. Disadvantage: It offers less resistance to sophisticated traffic analysis. |

**Anonymizer tools use various techniques such as SSH, VPN, and HTTP proxies.**

| Tool | Source | Description |
|------|--------|-------------|
| Whonix | https://www.whonix.org | A desktop OS designed for advanced security and privacy. It mitigates the threat of common attack vectors while maintaining usability. Online anonymity is realized via fail-safe, automatic, and desktop-wide use of the Tor network. It consists of a heavily reconfigured Debian base that is run inside multiple virtual machines, providing a substantial layer of protection from malware and IP address leaks. |
| Psiphon | https://psiphon.ca | — |
| TunnelBear | https://www.tunnelbear.com | — |
| Invisible Internet Project (I2P) | https://geti2p.net | — |
| Bright Data Proxy API | https://brightdata.com | — |

**Censorship Circumvention Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| AstrillVPN | https://www.astrill.com | A VPN software that enables attackers to bypass Internet censorship and access geo-blocked websites, apps, and services by hiding their IP and location. It offers data encryption and transmission technology and avoids logging traffic data and DNS queries to prevent tracking of browsing activity and metadata. |
| Tails | https://tails.net | A live OS that users can run on any computer from a USB stick or SD card. It uses state-of-the-art cryptographic tools to encrypt files, emails, and instant messaging. It allows attackers to use the Internet anonymously and circumvent censorship. It leaves no trace on the computer. |

---

## 8. STEP-BY-STEP SCANNING METHODOLOGY (SUMMARY WORKFLOW)

**Phase 1 — Host Discovery (identify live systems)**
1. Perform ARP ping scan (`nmap -sn -PR <target>`) for local IPv4 networks — most efficient and accurate.
2. If ICMP is blocked, try TCP SYN ping (`nmap -sn -PS <target>`) or TCP ACK ping (`nmap -sn -PA <target>`).
3. Use UDP ping scan (`nmap -sn -PU <target>`) to detect systems behind strict TCP-filtering firewalls.
4. Use ICMP ECHO ping sweep (`nmap -sn -PE <network>`) to discover live hosts across a subnet.
5. Use ICMP Timestamp (`-PP`) or ICMP Address Mask (`-PM`) ping when traditional ICMP ECHO is blocked.
6. Use IP Protocol ping (`nmap -sn -PO <target>`) to send different IP protocol probes.
7. Use Nmap `-iL <file>` to scan a list of targets; use `-T4` for aggressive timing; use `-OG- | awk` to extract live IPs to a file.
8. Use ping sweep tools: Angry IP Scanner, SolarWinds Engineer's Toolset, NetScanTools Pro, Colasoft Ping Tool, Advanced IP Scanner, OpUtils.

**Phase 2 — Port and Service Discovery (identify open ports and services)**
1. Start with TCP Connect/Full-Open scan (`nmap -sT <target>`) for reliable results (no privileges needed, but noisy).
2. Use Stealth/SYN scan (`nmap -sS <target>`) for stealthy half-open scanning.
3. Use Inverse TCP Flag scans when SYN packets are filtered: Xmas (`-sX`), FIN (`-sF`), NULL (`-sN`), Maimon (`-sM`).
4. Use ACK Flag Probe scan (`-sA`) to check firewall state (filtered vs. unfiltered).
5. Use TTL-based (`nmap –ttl <time> <target>`) or Window-based (`-sW`) ACK flag probe scanning on BSD-derived stacks.
6. Use IDLE/IPID scan (`-sI <zombie> <target>`) for blind scanning via a zombie host.
7. Use UDP scan (`-sU <target>`) for UDP ports (requires privileges, slower).
8. Use SCTP INIT (`-sY`) and SCTP COOKIE ECHO (`-sZ`) scans for SCTP ports.
9. Use SSDP scan for UPnP discovery; List scan (`-sL`) for sanity check without pinging; IPv6 scan (`-6`) for IPv6 targets.
10. Perform Service Version Detection (`nmap -sV <target>`) to identify service versions.
11. Use Nmap timing optimization (`-T4`, omit non-critical tests, separate UDP scans, concurrent instances) to reduce scan time.
12. Use Metasploit `auxiliary/scanner/portscan/tcp` for port scanning via msfconsole.
13. Use RustScan, sx, MegaPing, SolarWinds Engineer's Toolset, PRTG Network Monitor as additional port scanners.

**Phase 3 — OS Discovery / Banner Grabbing (identify target OS)**
1. Perform Active Banner Grabbing using Nmap's 9 OS detection tests (`nmap -O <target>`).
2. Perform Passive Banner Grabbing: capture packets with Wireshark, analyze TTL, Window Size, DF bit, TOS; compare with OS signature table (Linux TTL=64, Windows TTL=128, etc.).
3. Check error messages, page extensions (.aspx => IIS/Windows), sniff network traffic.
4. Use Unicornscan (`unicornscan <target IP>`) and observe TTL values.
5. Use Nmap Script Engine (`nmap -sC` or `--script=smb-os-discovery`) for OS discovery via scripts.
6. Use IPv6 Fingerprinting (`nmap -6 -O <target>`) for IPv6 targets.
7. Use TTL ping (`ping -c 1 <target> | grep ttl`) for quick OS inference.

**Phase 4 — Scanning Beyond IDS and Firewalls (evasion)**
1. Use Packet Fragmentation (`nmap -f`) to split probe packets and evade signature-based IDS.
2. Use Source Routing (loose/strict) to manipulate the IP path through the IP options field.
3. Use Source Port Manipulation (`nmap -g <port>` or `--source-port <port>`) to use common ports (HTTP 80, DNS 53, etc.).
4. Use IP Address Decoy (`nmap -D RND:10 <target>` or `nmap -D decoy1,decoy2,ME,... <target>`) to cloak the real source IP.
5. Use IP Address Spoofing (`hping3 <target> -a <spoofed IP>`) to pretend to be a legitimate host.
6. Use MAC Address Spoofing (`nmap -sT -Pn --spoof-mac 0|[Vendor]|[new MAC] <target>`).
7. Create Custom Packets using Colasoft Packet Builder or NetScanTools Pro.
8. Randomize Host Order (`nmap --randomize-hosts`) to shuffle target groups.
9. Send Bad Checksums (`nmap --badsum <target>`) to probe improperly configured systems.
10. Use Proxy Servers and Proxy Chaining to hide the actual source of a scan.
11. Use Anonymizers (Whonix, Tor, Psiphon, TunnelBear, I2P, AstrillVPN, Tails) to bypass censorship and hide identity.

**Phase 5 — Automation**
1. Use the custom bash script to automate live host discovery, port scanning, and service version detection across a target IP range.

---

## 9. QUICK REFERENCE: KEY COMMANDS

### Nmap Host Discovery
```bash
# Ping sweep (no port scan)
nmap -sn 10.10.1.0/24

# ARP ping scan (default for local networks)
nmap -sn -PR 192.168.1.0/24

# Disable ARP ping, use other ping types
nmap -sn --disable-arp-ping 10.10.1.0/24

# UDP ping scan
nmap -sn -PU 10.10.1.0/24

# ICMP ECHO ping sweep
nmap -sn -PE 10.10.1.0/24

# ICMP Timestamp ping
nmap -sn -PP 10.10.1.0/24

# ICMP Address Mask ping
nmap -sn -PM 10.10.1.0/24

# TCP SYN ping
nmap -sn -PS80 10.10.1.0/24

# TCP ACK ping
nmap -sn -PA80 10.10.1.0/24

# IP Protocol ping
nmap -sn -PO 10.10.1.0/24

# Extract live IPs to file
nmap -sn 10.10.1.0/24 -OG- | awk '/Up$/{print $2}' > scan1.txt

# Fast scan against list of targets
nmap -T4 -iL scan.txt -oN scan2.txt -v0

# List scan (no pinging)
nmap -sL 10.10.1.0/24

# IPv6 scan
nmap -6 2001:db8::/32
```

### Nmap Port Scanning
```bash
# TCP Connect scan
nmap -sT 10.10.1.11

# Stealth SYN scan
nmap -sS 10.10.1.11

# Xmas scan
nmap -sX 10.10.1.11

# FIN scan
nmap -sF 10.10.1.11

# NULL scan
nmap -sN 10.10.1.11

# Maimon scan
nmap -sM 10.10.1.11

# ACK flag probe scan
nmap -sA 10.10.1.11

# Window scan
nmap -sW 10.10.1.11

# IDLE scan (via zombie)
nmap -sI <zombie> 10.10.1.11

# UDP scan
nmap -sU 10.10.1.11

# SCTP INIT scan
nmap -sY 10.10.1.11

# SCTP COOKIE ECHO scan
nmap -sZ 10.10.1.11

# Service version detection
nmap -sV 10.10.1.11

# OS detection
nmap -O 10.10.1.11

# OS detection with NSE scripts
nmap -iL scan1.txt -O --script=default --script-args=newtargets -oN os_discovery_results.txt

# IPv6 OS detection
nmap -6 -O <target>

# Decoy scan (random)
nmap -D RND:10 10.10.10.10

# Decoy scan (manual)
nmap -D 192.168.0.1,172.120.2.8,10.10.1.19,10.10.1.5 10.10.1.11

# Source port manipulation
nmap -sT -Pn -g 80 10.10.1.11

# MAC spoofing (random)
nmap -sT -Pn --spoof-mac 0 10.10.1.11

# MAC spoofing (vendor)
nmap -sT -Pn --spoof-mac [Vendor] 10.10.1.11

# MAC spoofing (manual)
nmap -sT -Pn --spoof-mac [new MAC] 10.10.1.11

# Randomize host order
nmap --randomize-hosts 10.10.1.0/24

# Bad checksums
nmap --badsum 10.10.1.11

# Packet fragmentation
nmap -f 10.10.1.11
```

### Hping3 Commands
```bash
# ICMP ping
hping3 -1 10.0.0.25

# ACK scan on port 80
hping3 -A 10.0.0.25 -p 80

# UDP scan on port 80
hping3 -2 10.0.0.25 -p 80

# Collect Initial Sequence Number
hping3 192.168.1.103 -Q -p 139

# Firewalls and Timestamps
hping3 -S 72.14.207.99 -p 80 --tcp-timestamp

# SYN scan on port range 50-60
hping3 -8 50-60 -S 10.0.0.25 -V

# FIN, PUSH, URG scan on port 80
hping3 -F -P -U 10.0.0.25 -p 80

# Scan entire subnet for live host
hping3 -1 10.0.1.x --rand-dest -I eth0

# Intercept HTTP signature traffic
hping3 -9 HTTP -I eth0

# SYN flood (DoS)
hping3 -S 192.168.1.1 -a 192.168.1.254 -p 22 --flood

# ICMP scan with count (AI example)
hping3 --icmp --count 10 10.10.1.11

# ACK scan with sudo (AI example)
sudo hping3 --ack -p 80 10.10.1.11

# IP spoofing
hping3 www.certifiedhacker.com -a 7.7.7.7
```

### Metasploit Port Scan
```bash
msfconsole -q -x "use auxiliary/scanner/portscan/tcp; set RHOSTS 10.10.1.22; run; exit"
```

### OS Discovery
```bash
# Nmap OS detection
nmap -O 10.10.1.11

# Unicornscan
unicornscan 10.10.1.11

# TTL ping for OS inference
ping -c 1 10.10.1.11 | grep "ttl"

# Wireshark: capture packets, observe TTL and Window Size in first TCP packet
```

### Custom Automation Script
```bash
#!/bin/bash
nmap -sP 10.10.1.0/24 -oG - | awk '/Up$/{print $2}' > live_hosts.txt &&
nmap -iL live_hosts.txt -sV -oA scan_results &&
cat scan_results.nmap
```

---

*End of Methodology — CEH Module 03: Scanning Networks*
