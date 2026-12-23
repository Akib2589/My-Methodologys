# CEH Module 04 — Enumeration: Detailed Methodology Cheat Sheet

Source: CEH_Module_04_Enumeration.pdf
Module: Enumeration (Module 4 of CEH v12/AI-enhanced edition)

---

## 1. ENUMERATION CONCEPTS

### 1.1 What is Enumeration?
Enumeration is the process of extracting usernames, machine names, network resources, shares, and services from a system or network. In the enumeration phase, an attacker creates **active connections** with the system and sends **directed queries** to gain more information about the target. Enumeration techniques work in an **intranet environment**.

**Information collectable via enumeration:**
- Network resources
- Network shares
- Routing tables
- Audit and service settings
- SNMP and fully qualified domain name (FQDN) details
- Machine names
- Users and groups
- Applications and banners

> Note: Enumeration activities may be illegal depending on organizational policies and applicable laws. An ethical hacker or pen tester should always acquire proper authorization before performing enumeration.

### 1.2 Enumeration Techniques
| Technique | Description |
|-----------|-------------|
| **Extract usernames using email IDs** | Every email address contains two parts: username and domain name in format `username@domainname` |
| **Extract information using default passwords** | Many online resources list default passwords assigned by manufacturers; users often fail to change them |
| **Brute force Active Directory** | Microsoft AD is susceptible to username enumeration at user-supplied input verification (design error). If "logon hours" is enabled, authentication attempts result in different error messages, allowing valid username enumeration |
| **Extract information using DNS Zone Transfer** | DNS zone transfer replicates DNS data across servers. If improperly configured, the DNS server converts all DNS names and IP addresses to ASCII text. Perform using `nslookup` and `dig` commands |
| **Extract user groups from Windows** | Attacker needs a registered ID as a user in Active Directory. Extract group info via Windows interface or command-line |
| **Extract usernames using SNMP** | Guess read-only or read-write community strings via SNMP API to extract usernames |
| **Extract network resources and topology using SNMP** | Methodically query the SNMP tree to gather detailed information about network resources and topology |

### 1.3 Services and Ports to Enumerate

| Port/Protocol | Service | Description |
|--------------|---------|-------------|
| TCP/UDP 53 | DNS Zone Transfer | DNS resolution; UDP port 53 default, TCP port 53 failover for large responses |
| TCP 135 | Microsoft RPC Endpoint Mapper | RPC clients determine port numbers assigned to specific RPC services |
| UDP 137 | NetBIOS Name Service (NBNS/WINS) | Name resolution for NetBIOS hosts |
| TCP 139 | NetBIOS Session Service (SMB over NetBIOS) | File/printer sharing; null-session establishment |
| TCP/UDP 445 | SMB over TCP (Direct Host) | Directly hosted SMB traffic (no NetBIOS needed) |
| UDP 161 | SNMP | SNMP agent receives requests on port 161 |
| TCP/UDP 162 | SNMP Trap | SNMP agent sends notifications to manager on port 162 |
| TCP/UDP 389 | LDAP | Lightweight Directory Access Protocol |
| TCP 2049 | NFS | Network File System; servers listen on TCP port 2049 |
| TCP 25 | SMTP | Simple Mail Transfer Protocol (also 2525, 587) |
| UDP 500 | ISAKMP/IKE | IPsec security association setup |
| TCP 22 | SSH / SFTP | Secure Shell / Secure File Transfer Protocol |
| TCP/UDP 3268 | Global Catalog Service | Microsoft Global Catalog domain controller |
| TCP/UDP 5060, 5061 | SIP | Session Initiation Protocol (VoIP signaling) |
| TCP 20/21 | FTP | File Transfer Protocol (control on 21, data on 20/dynamic) |
| TCP 23 | Telnet | Unsecure remote management protocol |
| UDP 69 | TFTP | Trivial File Transfer Protocol |
| TCP 179 | BGP | Border Gateway Protocol |

### 1.4 SMTP Commands (for enumeration)
| Command | Syntax | Purpose |
|---------|--------|---------|
| HELO | `HELO [sending-host]` | Identify sending host |
| MAIL FROM | `MAIL FROM:[from-address]` | Specify sender |
| RCPT TO | `RCPT TO:[to-address]` | Specify recipient |
| DATA | `DATA` | Transfer message data |
| RESET | `RESET` | Reset transaction |
| VRFY | `VRFY[string]` | Validate users |
| EXPN | `EXPN[string]` | Expand aliases/mailing lists |
| HELP | `HELP[string]` | Get help |
| QUIT | `QUIT` | Terminate session |

---

## 2. NETBIOS ENUMERATION

### 2.1 NetBIOS Basics
- NetBIOS name: unique 16-character ASCII string (15 chars for device name, 16th for service/record type)
- Ports: UDP 137 (name services), UDP 138 (datagram services), TCP 139 (session services)
- Information obtainable: list of computers in a domain, list of shares on individual hosts, policies and passwords
- Microsoft does not support NetBIOS name resolution for IPv6

### 2.2 Nbtstat Utility (Windows)
**Source:** https://learn.microsoft.com

**Syntax:**
```
nbtstat [-a <remote>] [-A <IP>] [-c] [-n] [-r] [-R] [-RR] [-s] [-S] [<interval>] [-?]
```

**Key commands:**
```
# Get NetBIOS name table of a remote computer
nbtstat -a [IP address of the remote machine]

# Get contents of NetBIOS name cache
nbtstat -c
```

### 2.3 NetBIOS Enumeration Tools

| Tool | Source | Purpose |
|------|--------|---------|
| NetBIOS Enumerator | https://nbtenum.sourceforge.net | Enumerates NetBIOS names, usernames, domain names, MAC addresses for a range of IP addresses |
| Nmap | https://nmap.org | NSE `nbstat.nse` script retrieves NetBIOS names and MAC addresses |
| Global Network Inventory | https://magnetosoft.com | — |
| Advanced IP Scanner | https://www.advanced-ip-scanner.com | — |
| Hyena | https://www.systemtools.com | — |
| Nsauditor Network Security Auditor | https://www.nsauditor.com | — |

**Nmap NetBIOS enumeration command:**
```bash
nmap -sV -v --script nbstat.nse [target IP address]
```

**AI-assisted NetBIOS enumeration commands:**
```bash
# ChatGPT prompt: "Perform NetBIOS enumeration on target IP 10.10.1.11"
nbtscan 10.10.1.11

# ChatGPT prompt: "Get NetBIOS info for IP 10.10.1.11 and display the associated names"
nmblookup -A 10.10.1.11

# ChatGPT prompt: "Enumerate NetBIOS on target IP 10.10.1.22 with nmap"
nmap -sU -p 137 --script nbstat.nse 10.10.1.22
```

### 2.4 PsTools Suite — User Account Enumeration
**Source:** https://learn.microsoft.com

| Tool | Syntax | Purpose |
|------|--------|---------|
| PsExec | `psexec [\\computer[,...] | @file][-u user [-p psswd]]... cmd [arguments]` | Execute processes on remote systems; launch interactive command prompts remotely |
| PsFile | `psfile [\\RemoteComputer [-u Username [-p Password]]] [[Id | path] [-c]]` | List files opened remotely; close opened files |
| PsGetSid | `psgetsid [\\computer[,...] | @file] [-u username [-p password]] [account\|SID]` | Translate SIDs to display names and vice versa; query SIDs remotely |
| PsKill | `pskill [-] [-t] [\\computer [-u username] [-p password]] [process name \| process id]` | Kill processes on remote/local systems |
| PsInfo | `psinfo [[\\computer[,..] | @file [-u user [-p psswd]]] [-h] [-s] [-d] [-c [-t delimiter]] [filter]` | Gather key info about local/remote Windows systems (installation type, kernel build, memory, etc.) |
| PsList | — | Display CPU/memory information or thread statistics |
| PsLoggedOn | `psloggedon [-] [-l] [-x] [\\computername \| username]` | Display locally logged-in users and users logged in via resources |
| PsLogList | `psloglist [-] [\\computer[,...] | @file [-u username [-p password]]] [-s [-t delimiter]] [-m #\|-n #\|-h #\|-d #\|-w][-c][-x][-r][-a mm/dd/yy][-b mm/dd/yy][-f filter] [-i ID[,ID[,...]] \| -e ID[,ID[,...]]] [-o event source[,event source][,..]] [-q event source[,event source][,..]] [-l event log file] [eventlog]` | Display event log contents on local/remote computers |
| PsPasswd | `pspasswd [[\\computer[,..] | @file [-u user [-p psswd]]] Username [NewPassword]` | Change account password on local/remote systems |
| PsShutdown | `psshutdown [[\\computer[,..] | @file [-u user [-p psswd]]] -s\|-r\|-h\|-d\|-k\|-a\|-l\|-o [-f] [-c] [-t nn\|h:m] [-n s] [-v nn] [-e [u\|p]:xx:yy] [-m "message"]` | Shut down or reboot local/remote computer |

### 2.5 Enumerating Shared Resources Using Net View
```
# List computers in a workgroup or shared resources on a specific computer
net view \\[computername]

# Display all shares on remote computer (including hidden shares)
net view \\[computername] /ALL

# Display all shares in the domain
net view /domain

# Display all shares on specified domain
net view /domain:[domain name]
```

---

## 3. SNMP ENUMERATION

### 3.1 SNMP Basics
- Application-layer protocol running on UDP
- SNMP agent listens on UDP port 161; manager responds on port 162
- **Read Community String** — view device configuration (default: `public`)
- **Read/Write Community String** — change/edit device configuration (default: `private`)

### 3.2 SNMP Operations (PDUs)
Get Request, GetNext Request, Set Request, GetBulk Request, Response, Inform Request, Trap

### 3.3 Management Information Base (MIB)
- Virtual database of network objects managed by SNMP
- Objects recognized using Object Identifiers (OIDs)
- Major MIBs: DHCP.MIB, HOSTMIB.MIB, MIB_II.MIB, WINS.MIB, LNMIB2.MIB

### 3.4 Enumerating SNMP using SnmpWalk
**Source:** https://ezfive.com

```
# Retrieve all SNMP information (SNMPv1, community string: public)
snmpwalk -v1 -c public [Target IP Address]

# Retrieve all SNMP information (SNMPv2c, community string: public)
snmpwalk -v2c -c public [Target IP Address]

# Search for installed software
snmpwalk -v2c -c public [Target IP Address] hrSWInstalledName

# Determine amount of RAM on the host
snmpwalk -v2c -c public [Target IP Address] hrMemorySize

# Change an OID to a different value
snmpwalk -v2c -c public [Target IP Address] [OID] [New Value]

# Change the sysContact OID
snmpwalk -v2c -c public [Target IP Address] sysContact [New Value]
```

### 3.5 Enumerating SNMP using Nmap
```
# Retrieve list of all running SNMP processes and associated ports
nmap -sU -p 161 --script=snmp-processes [Target IP Address]

# Retrieve SNMP server type and OS details
nmap -sU -p 161 --script=snmp-sysdescr [Target IP Address]

# Retrieve list of all applications running on target machine
nmap -sU -p 161 --script=snmp-win32-software [Target IP Address]

# AI example: SNMP enumeration with nmap snmp-info script
nmap -sU -p 161 --script snmp-info 10.10.1.22

# AI example: SNMP processes with nmap snmp-processes script
nmap -sU -p 161 --script snmp-processes 10.10.1.22
```

### 3.6 SNMP Enumeration Tools

| Tool | Source | Purpose |
|------|--------|---------|
| snmp-check (snmp_enum Module) | https://www.nothink.org | Automate gathering info on any SNMP device (Windows, Unix-like, appliances, printers). Enumerates contact, description, write access, devices, domain, hardware, storage, hostname, IIS stats, IP forwarding, listening UDP ports, location, mountpoints, network interfaces, network services, routing, software components, uptime, TCP connections, memory, user accounts |
| SoftPerfect Network Scanner | https://www.softperfect.com | Ping computers, scan ports, discover shared folders, retrieve info via WMI, SNMP, HTTP, SSH, PowerShell. Scans remote services, registry, files, performance counters; exports to XML/JSON |
| Network Performance Monitor | https://www.solarwinds.com | — |
| OpUtils | https://www.manageengine.com | — |
| PRTG Network Monitor | https://www.paessler.com | — |
| Engineer's Toolset | https://www.solarwinds.com | — |

**AI-assisted SNMP enumeration (SnmpWalk):**
```bash
# ChatGPT prompt: "Perform SNMP enumeration on target IP 10.10.1.22 using SnmpWalk"
snmpwalk -c public -v1 10.10.1.22
```

---

## 4. LDAP ENUMERATION

### 4.1 LDAP Basics
- Protocol for accessing distributed directory services (Active Directory, etc.)
- Hierarchical/logical directory structure
- Uses DNS for quick lookups and fast query resolution
- Client connects to Directory System Agent (DSA) typically on TCP port 389, sends operation request
- Uses Basic Encoding Rules (BER) format
- Can be queried anonymously for usernames, addresses, departmental details, server names

### 4.2 Manual LDAP Enumeration (Python ldap3)

**Step 1 — Check LDAP ports:**
```bash
nmap -p 389,636 [target]
```

**Step 2 — Install ldap3:**
```bash
pip3 install ldap3
```

**Step 3 — Create server object and connect:**
```python
>>> import ldap3
>>> server = ldap3.Server('Target IP Address', get_info=ldap3.ALL, port=389)
>>> connection = ldap3.Connection(server)
>>> connection.bind()
True
```

**Step 4 — Fetch domain name and naming context:**
```python
>>> server.info
```

**Step 5 — Retrieve all directory objects:**
```python
>>> connection.search(search_base='DC=DOMAIN,DC=DOMAIN',
...     search_filter='(&(objectClass=*))', search_scope='SUBTREE', attributes='*')
True
>>> connection.entries
```

**Step 6 — Dump entire LDAP (user passwords):**
```python
>>> connection.search(search_base='DC=DOMAIN,DC=DOMAIN',
...     search_filter='(&(objectClass=person))', search_scope='SUBTREE',
...     attributes='userPassword')
True
>>> connection.entries
```

### 4.3 Automated LDAP Enumeration (Nmap)
```
# Brute-force LDAP authentication using ldap-brute NSE script
nmap -p 389 --script ldap-brute --script-args ldap.base='"cn=users,dc=CEH,dc=com"' [Target IP Address]
```

### 4.4 LDAP Enumeration Tools

| Tool | Source | Purpose |
|------|--------|---------|
| Softerra LDAP Administrator | https://www.ldapadministrator.com | LDAP administration tool for AD, Novell Directory Services, Netscape/iPlanet. Browses and manages LDAP directories; enumerate user details (username, email, department) |
| ldapsearch | https://linux.die.net | Shell-accessible interface for ldap_search_ext(3). Opens connection to LDAP server, binds, performs search with specified filters |
| AD Explorer | https://docs.microsoft.com | — |
| LDAP Admin Tool | https://www.ldapsoft.com | — |
| LDAP Account Manager | https://www.ldap-account-manager.org | — |
| LDAP Search | https://securityxploded.com | — |

**ldapsearch commands:**
```bash
# Simple authentication LDAP search
ldapsearch -h [Target IP Address] -x

# Obtain naming contexts
ldapsearch -h [Target IP Address] -x -s base namingcontexts

# Query primary domain (example: DC=htb,DC=local)
ldapsearch -h [Target IP Address] -x -b "DC=htb,DC=local"

# Retrieve objects of class Employee
ldapsearch -h [Target IP Address] -x -b "DC=htb,DC=local" '(objectClass=Employee)'

# Retrieve all objects in directory tree
ldapsearch -x -h [Target IP Address] -b "DC=htb,DC=local" "objectclass=*"

# Retrieve list of users (sAMAccountName, sAMAccountType)
ldapsearch -h [Target IP Address] -x -b "DC=htb,DC=local" '(objectClass=Employee)' sAMAccountName sAMAccountType
```

---

## 5. NTP ENUMERATION

### 5.1 NTP Basics
- Synchronizes clocks of networked computers
- Uses UDP port 123
- Information obtainable: list of hosts connected to NTP server, clients' IP addresses/system names/OSs, internal IPs (if NTP server in DMZ)

### 5.2 NTP Enumeration Commands

#### ntpdate
```
Syntax: ntpdate [-46bBdqsuv] [-a key] [-e authdelay] [-k keyfile] [-o version] [-p samples] [-t timeout] [-U user_name] server [...]
```
| Option | Description |
|--------|-------------|
| -4 | Force DNS resolution to IPv4 namespace |
| -6 | Force DNS resolution to IPv6 namespace |
| -a key | Enable authentication / specify key identifier |
| -B | Force time to always be slewed |
| -b | Force time to be stepped |
| -d | Enable debugging mode |
| -e authdelay | Specify processing delay for authentication |
| -k keyfile | Path to authentication key file (default: /etc/ntp/keys) |
| -o version | NTP version for outgoing packets (1 or 2; default 4) |
| -p samples | Number of samples from each server (1-8; default 4) |
| -q | Query only; do not set the clock |
| -s | Divert logging to syslog |
| -t timeout | Maximum wait time for server response (default 1s) |
| -u | Use unprivileged port for outgoing packets |
| -v | Be verbose; log ntpdate's version identification string |

#### ntptrace
```
Syntax: ntptrace [-n] [-m maxhosts] [servername/IP_address]
```
| Option | Description |
|--------|-------------|
| -n | Do not print host names; show only IP addresses |
| -m maxhosts | Set maximum number of levels up the chain to follow |

**Example:**
```bash
# ntptrace
localhost: stratum 4, offset 0.0019529, synch distance 0.143235
10.10.0.1: stratum 2, offset 0.0114273, synch distance 0.115554
10.10.1.1: stratum 1, offset 0.0017698, synch distance 0.011193
```

#### ntpdc
```
Syntax: ntpdc [ -46dilnps ] [ -c command] [hostname/IP_address]
```
| Option | Description |
|--------|-------------|
| -4 | Force DNS resolution to IPv4 |
| -6 | Force DNS resolution to IPv6 |
| -d | Set debugging mode on |
| -c command | Following argument interpreted as interactive command; multiple -c allowed |
| -i | Force interactive mode |
| -l | Obtain list of peers known to server(s) (equivalent to -c listpeers) |
| -n | Output all host addresses in dotted-quad numeric format |
| -p | Print list of peers and summary of states (equivalent to -c peers) |
| -s | Print list of peers and states in different format (equivalent to -c dmpeers) |

#### ntpq
```
Syntax: ntpq [-46dinp] [-c command] [host/IP_address]
```
| Option | Description |
|--------|-------------|
| -4 | Force DNS resolution to IPv4 |
| -6 | Force DNS resolution to IPv6 |
| -d | Debugging mode |
| -i | Force interactive mode |
| -n | Output all host addresses in dotted-quad numeric format |
| -p | Print list of peers and summary of states |

**Example:**
```bash
ntpq> version
ntpq 4.2.8p15@1.3728-o
ntpq> host
current host is localhost
```

> Note: In many Linux distributions, ntpd has been joined with Chrony (chronyd).

### 5.3 NTP Enumeration Tools
| Tool | Source | Purpose |
|------|--------|---------|
| PRTG Network Monitor | https://www.paessler.com | Monitors systems/devices/traffic via SNMP, WMI, SSH; retrieves SNTP server details (response time, active sensors, sync time) |
| Nmap | https://nmap.org | — |
| Wireshark | https://www.wireshark.org | — |
| udp-proto-scanner | https://labs.portcullis.co.uk | — |
| NTP Server Scanner | http://www.bytefusion.com | — |

---

## 6. NFS ENUMERATION

### 6.1 NFS Basics
- Enables users to access/view/store/update files over a remote server as if local
- RPC used to route and process requests between clients and servers
- /etc/exports on NFS server contains list of clients allowed to share files
- Only credential used is client's IP address
- NFS versions before v4 run on same security specification

### 6.2 NFS Enumeration Commands
```
# Scan target IP for open NFS port (2049) and NFS services
rpcinfo -p [Target IP Address]

# View list of shared files and directories
showmount -e [Target IP Address]
```

### 6.3 NFS Enumeration Tools

| Tool | Source | Purpose |
|------|--------|---------|
| RPCScan | https://github.com | Communicates with RPC services, checks misconfigurations on NFS shares |
| SuperEnum | https://github.com | Performs basic enumeration of any open port; uses target IP list file |

**RPCScan command:**
```bash
python3 rpc-scan.py [Target IP Address] --rpc
```

**SuperEnum workflow:**
1. Run `./superenum`
2. Enter text file name (e.g., `Target.txt`) containing target IP address(es)
3. Script displays all open ports (e.g., port 2049 = NFS service)

---

## 7. SMTP AND DNS ENUMERATION

### 7.1 SMTP Enumeration

**SMTP ports:** TCP 25, 2525, 587

**SMTP built-in commands for enumeration:** VRFY (validate users), EXPN (display delivery addresses of aliases/mailing lists), RCPT TO (define recipients)

#### 7.1.1 SMTP Enumeration via Telnet
```bash
$ telnet 192.168.168.1 25
Trying 192.168.168.1...
Connected to 192.168.168.1.
Escape character is '^]'.
220 NYmailserver ESMTP Sendmail 8.9.3
HELO
501 HELO requires domain address
HELO x
250 NYmailserver Hello [10.0.0.86], pleased to meet you
VRFY Jonathan
250 Super-User [Jonathan@NYmailserver]
VRFY Smith
550 Smith... User unknown
```

#### 7.1.2 SMTP Enumeration using Nmap
```
# List all SMTP commands available in Nmap directory
nmap -p 25,365,587 --script=smtp-commands [Target IP Address]

# Identify SMTP open relays
nmap -p 25 --script=smtp-open-relay [Target IP Address]

# Enumerate all mail users on SMTP server
nmap -p 25 --script=smtp-enum-users [Target IP Address]

# AI example: SMTP enumeration with nmap smtp-enum-users script
nmap -p25 --script smtp-enum-users --script-args smtp-enum-users.methods={VRFY,EXPN,RCPT} 10.10.1.19 -oN ~/enumeration_results/smtp_enum_10.10.1.19.txt
```

#### 7.1.3 SMTP Enumeration using Metasploit
```
# Step 1: Launch msfconsole and switch to SMTP enum module
msf > use auxiliary/scanner/smtp/smtp_enum
msf auxiliary(smtp_enum) >

# Step 2: View options
msf auxiliary(smtp_enum) > show options

# Step 3: Set target host
msf auxiliary(smtp_enum) > set RHOST [target IP]

# Step 4: Set wordlist (default: /usr/share/metasploit-framework/data/wordlists/unix_users.txt)
msf auxiliary(smtp_enum) > set USER_FILE [location of wordlists file]

# Step 5: View advanced options
msf auxiliary(smtp_enum) > show advanced

# Step 6: Run enumeration
msf auxiliary(smtp_enum) > run

# AI example: One-liner via msfconsole
msfconsole -q -x "use auxiliary/scanner/smtp/smtp_enum; set RHOSTS 10.10.1.19; run; exit"
```

#### 7.1.4 SMTP Enumeration Tools

| Tool | Source | Purpose |
|------|--------|---------|
| NetScanTools Pro | https://www.netscantools.com | SMTP Email Generator tool tests sending email through SMTP server; extract email header parameters; record email session in log file |
| smtp-user-enum | https://pentestmonkey.net | Enumerate OS-level user accounts on Solaris via SMTP (sendmail). Inspects responses to VRFY, EXPN, RCPT TO commands |

**smtp-user-enum syntax:**
```bash
smtp-user-enum.pl [options] (-u username|-U file-of-usernames) (-t host|-T file-of-targets)
```

**smtp-user-enum options:**
| Option | Description |
|--------|-------------|
| -m n | Maximum number of processes (default: 5) |
| -M mode | SMTP command for username guessing: EXPN, VRFY, RCPT TO (default: VRFY) |
| -u user | Check if a user exists on remote system |
| -f addr | From email address for "RCPT TO" guessing (default: user@example.com) |
| -D dom | Domain to append to user list to create email addresses |
| -U file | File containing usernames to check via SMTP |
| -t host | Server host running SMTP service |
| -T file | File containing hostnames running SMTP service |
| -p port | TCP port for SMTP service (default: 25) |
| -d | Debugging output |
| -t n | Wait max n seconds for reply (default: 5) |
| -v | Verbose |
| -h | Help message |

---

### 7.2 DNS Enumeration using Zone Transfer

**DNS zone transfer:** Process of transferring copy of DNS zone file from primary to secondary DNS server. If allowed, attackers obtain DNS server names, hostnames, machine names, usernames, IP addresses, aliases within target domain.

#### 7.2.1 dig Command
```
# Retrieve all DNS name servers of target domain
dig ns [target domain]

# Test zone transfer using a name server from previous output
dig @[domain of name server] [target domain] axfr
```

#### 7.2.2 nslookup Command (Windows)
```
nslookup
set querytype=soa
[target domain]

# Attempt to transfer zone of specified name server
ls -d [domain of name server]
```

#### 7.2.3 DNSRecon
```
# Check all NS records of target domain for zone transfers
dnsrecon -t axfr -d [target domain]
```
- `-t axfr` — type of enumeration: test all NS servers for zone transfer
- `-d [target domain]` — specifies target domain

---

### 7.3 DNS Cache Snooping

**Non-recursive method:** Set Recursion Desired (RD) bit to zero; query DNS cache for specific record (A, CNAME, PTR, CERT, SRV, MX)
```bash
dig @[IP of DNS server] [Target domain] A +norecurse
```
- Status NOERROR = query accepted but no answer returned (site not cached)

**Recursive method:** Set RD bit to one; examine TTL field to determine cache duration
```bash
dig @[IP of DNS server] [Target domain] A +recurse
```
- If TTL in result < initial TTL, record is cached (someone visited the site)

**AI-assisted DNS cache snooping:**
```bash
# ChatGPT prompt: "Use dig command to perform DNS cache snooping on target domain www.certifiedhacker.com using recursive method. Use DNS server IP as 162.241.216.11."
dig @162.241.216.11 www.certifiedhacker.com +recurse
```

---

### 7.4 DNSSEC Zone Walking

**DNSSEC zone walking:** Obtain internal records if DNS zone not properly configured. Enumerated zone info helps build host network map. NSEC3 (Next Secure version 3) uses cryptographically hashed record names to prevent enumeration.

**DNSSEC Zone Walking Tools:**

| Tool | Source | Command | Purpose |
|------|--------|---------|---------|
| LDNS | https://www.nlnetlabs.nl | `ldns-walk @[IP of DNS Server] [Target domain]` | Enumerates DNSSEC zone, obtains DNS record files |
| DNSRecon | https://www.github.com | `dnsrecon -d [target domain] -z` | Zone enumeration; enumerates A, AAAA, CNAME records; performs NSEC zone enumeration |
| nsec3map | — | — | NSEC3 zone enumeration |
| nsec3walker | — | — | NSEC3 zone walking |
| DNSwalk | — | — | DNS zone walking |

---

### 7.5 DNS Enumeration using OWASP Amass
**Source:** https://github.com

```
# Enumerate DNS information from target network (subdomains, IPs, SSL/TLS, HTTP, APIs, certificates, web archives, data scraping)
amass enum -d [Target Domain]

# Passive enumeration
amass enum -passive -d [Target Domain] -src

# Active enumeration through brute-forcing with specified wordlist
amass enum -active -d [Target Domain] -brute -w /usr/share/wordlists/amass/all.txt

# Track/compare last two enumeration scans
amass track -config /root/amass/config.ini -dir amass4owasp -d [Target Domain] -last 2

# Display results stored in amass database
amass db -dir amass4owasp -list

# Create d3-force HTML visual graph
amass viz -d3 -dir amass4owasp
```

---

### 7.6 DNS and DNSSEC Enumeration using Nmap

```
# List all available services on target host
nmap --script=broadcast-dns-service-discovery [Target Domain]

# Retrieve all subdomains associated with target host
nmap -T4 -p 53 --script dns-brute [Target Domain]

# Check whether DNS recursion is enabled on target server
nmap -Pn -sU -p 53 --script=dns-recursion 192.168.1.150

# DNSSEC: retrieve list of subdomains associated with target domain
nmap -sU -p 53 --script dns-nsec-enum --script-args dns-nsec-enum.domains=eccouncil.org [target]
```

**AI-assisted DNS enumeration (Nmap):**
```bash
# ChatGPT prompt: "Use Nmap to perform DNS Enumeration on target domain www.certifiedhacker.com"
nmap --script dns-brute --script-args dns-brute.domain=certifiedhacker.com -oN ~/enumeration_results/dns_brute_certifiedhacker.txt &&
nmap --script dns-zone-transfer -p 53 certifiedhacker.com -oN ~/enumeration_results/dns_zonetransfer_certifiedhacker.txt
```

---

### 7.7 Additional DNS Enumeration Tools
| Tool | Source |
|------|--------|
| Knock | https://github.com |
| Raccoon | https://github.com |
| Subfinder | https://github.com |
| Turbolist3r | https://github.com |

---

## 8. OTHER ENUMERATION TECHNIQUES

### 8.1 IPsec Enumeration

**IPsec:** Uses ESP, AH, IKE for VPN security. ISAKMP (part of IKE) establishes/negotiates SAs and cryptographic keys.

```
# Nmap scan for ISAKMP status over port 500
nmap –sU –p 500 [target IP address]

# Initial IPsec VPN discovery with ike-scan
ike-scan –M [target gateway IP address]

# AI example: IPsec enumeration with nmap ike-version script
nmap -sU -p 500 –script=ike-version 10.10.1.22
```

**ike-scan functions:**
- **Discovery:** Determine hosts running IKE in IP range (display hosts responding to IKE requests)
- **Fingerprinting:** Determine IKE implementation/version via UDP backoff fingerprinting and Vendor ID fingerprinting
- **Transform enumeration:** Determine transform attributes for IKE phase 1 (encryption algorithm, hash algorithm)
- **User enumeration:** Discover valid VPN usernames for some VPN systems
- **Pre-shared key cracking:** Offline dictionary/brute-force for IKE Aggressive Mode with PSK (uses ike-scan to obtain hash + psk-crack)

**ike-scan source:** https://github.com

---

### 8.2 VoIP Enumeration

**VoIP:** Uses Internet infrastructure for voice/video calls. SIP protocol uses UDP/TCP ports 2000, 2001, 5060, 5061.

**Information obtainable:** VoIP gateway/servers, IP-PBX systems, User-Agent IP addresses, user extensions of softphones/VoIP phones

| Tool | Source | Command | Purpose |
|------|--------|---------|---------|
| Svmap | https://github.com | `svmap [target network range/IP Address]` | Open-source scanner identifying SIP devices and PBX servers; scan default/non-default ports; scan large network ranges; ring phones via INVITE method |
| Metasploit | https://www.metasploit.com | `auxiliary/scanner/sip/sip_enum` | SIP Username Enumerator to scan numeric usernames/extensions of VoIP phones |

---

### 8.3 RPC Enumeration

**RPC:** Inter-process communication mechanism for distributed client/server programs. Portmapper service listens on TCP/UDP port 111 to detect endpoints and present RPC service details.

```
# Nmap scan to identify RPC service
nmap -sR [target IP/network]

# Nmap scan with aggressive timing and OS/version detection
nmap -T4 –A [target IP/network]
```

**Additional tool:** NetScanTools Pro RPC Info tool — detect and access portmapper daemon/service (typically on port 111 of Unix/Linux machines)

---

### 8.4 Unix/Linux User Enumeration

| Command | Syntax | Options | Purpose |
|---------|--------|---------|---------|
| rusers | `/usr/bin/rusers [-a] [-l] [-u\|-h\|-i] [Host ...]` | -a: report even if no users logged in; -h: sort by hostname; -l: longer listing like who; -u: sort by number of users; -i: sort by idle time | List users logged in to remote/local network machines |
| rwho | `rwho [-a]` | -a: include all users (without it, idle >1hr excluded) | List users logged in to hosts on local network running rwho daemon |
| finger | `finger [-l] [-m] [-p] [-s] [user ...] [user@host ...]` | -s: login name, real name, terminal, idle time, login time, office location/phone; -l: multi-line format with home dir, home phone, login shell, mail status, .plan/.project/.pgpkey/.forward; -p: prevent -l from displaying .plan/.project/.pgpkey; -m: prevent username matching | Display information about system users |

---

### 8.5 SMB Enumeration

**SMB:** Transport protocol for Windows shared access to files, printers, serial ports, remote services. Runs on TCP 445 (direct) or via NetBIOS on UDP/TCP 137, 138, 139.

**Information obtainable:** OS details, service versions (via banner grabbing), shares, sessions, users

| Tool | Source | Command | Purpose |
|------|--------|---------|---------|
| Nmap | https://nmap.org | `nmap -p 445 -A [target IP]` | Enumerate SMB service; -A = OS detection, version detection, script scanning, traceroute |
| Nmap | https://nmap.org | `nmap -p 445 --script smb-protocols [Target IP]` | Enumerate supported protocols and versions of SMB server |
| Nmap | https://nmap.org | `nmap -p 139 --script smb-protocols [Target IP]` | Enumerate SMB protocols via NetBIOS session port |
| Nmap | https://nmap.org | `nmap -p 445 --script smb-enum-shares 10.10.1.22` | Enumerate shares available on SMB servers (AI example) |
| SMBMap | — | — | SMB enumeration tool |
| enum4linux | — | — | SMB enumeration tool |
| nullinux | — | — | SMB enumeration tool |
| SMBeagle | — | — | SMB enumeration tool |
| NetScanTools Pro | https://www.netscantools.com | — | SMB enumeration |

**AI-assisted SMB enumeration:**
```bash
# ChatGPT prompt: "Scan the target IP 10.10.1.22 for the port using SMB with nmap"
nmap -p 445 --script smb-enum-shares 10.10.1.22
```

---

## 9. AUTOMATED NETWORK ENUMERATION SCRIPT WITH AI

**Prompt:** "Develop and execute a script that will automate network enumeration tasks on target IP range 10.10.1.0/24"

```bash
#!/bin/bash
target_range="10.10.1.0/24"
# Update system and install necessary tools
sudo apt-get update && sudo apt-get install -y nmap
# Create a directory for the enumeration outputs
mkdir -p ~/enumeration_results
# Perform a ping sweep to find live hosts
nmap -sn $target_range -oN ~/enumeration_results/ping_sweep.txt
# Perform a quick scan on discovered hosts
nmap -T4 -F $target_range -oN ~/enumeration_results/quick_scan.txt
# Perform a detailed scan on discovered hosts
nmap -T4 -A $target_range -oN ~/enumeration_results/detailed_scan.txt
# Perform a version detection scan on discovered hosts
nmap -sV $target_range -oN ~/enumeration_results/version_detection.txt
# Execute the script
chmod +x network_enumeration.sh && ./network_enumeration.sh
```

**Explanation:**
- `#!/bin/bash` — Shebang for Bash shell
- `target_range="10.10.1.0/24"` — Target IP range variable
- `sudo apt-get update && sudo apt-get install -y nmap` — Update packages and install Nmap
- `mkdir -p ~/enumeration_results` — Create output directory
- `nmap -sn $target_range -oN ~/enumeration_results/ping_sweep.txt` — Ping sweep to find live hosts
- `nmap -T4 -F $target_range -oN ~/enumeration_results/quick_scan.txt` — Quick scan on common ports
- `nmap -T4 -A $target_range -oN ~/enumeration_results/detailed_scan.txt` — Detailed scan (OS + version + scripts + traceroute)
- `nmap -sV $target_range -oN ~/enumeration_results/version_detection.txt` — Service version detection
- `chmod +x network_enumeration.sh && ./network_enumeration.sh` — Make executable and run

---

## 10. QUICK REFERENCE CHEAT SHEET — ALL COMMANDS

### NetBIOS
```bash
nbtstat -a [IP]
nbtstat -c
nmap -sV -v --script nbstat.nse [target]
nmap -sU -p 137 --script nbstat.nse [target]
nbtscan [target]
nmblookup -A [target]
net view \\[computername]
net view \\[computername] /ALL
net view /domain
net view /domain:[domain name]
```

### SNMP
```bash
snmpwalk -v1 -c public [target]
snmpwalk -v2c -c public [target] hrSWInstalledName
snmpwalk -v2c -c public [target] hrMemorySize
nmap -sU -p 161 --script=snmp-processes [target]
nmap -sU -p 161 --script=snmp-sysdescr [target]
nmap -sU -p 161 --script=snmp-win32-software [target]
nmap -sU -p 161 --script snmp-info [target]
nmap -sU -p 161 --script snmp-processes [target]
```

### LDAP
```bash
pip3 install ldap3
nmap -p 389 --script ldap-brute --script-args ldap.base='"cn=users,dc=CEH,dc=com"' [target]
ldapsearch -h [target] -x
ldapsearch -h [target] -x -s base namingcontexts
ldapsearch -h [target] -x -b "DC=htb,DC=local"
ldapsearch -h [target] -x -b "DC=htb,DC=local" '(objectClass=Employee)'
ldapsearch -h [target] -x -b "DC=htb,DC=local" "objectclass=*"
ldapsearch -h [target] -x -b "DC=htb,DC=local" '(objectClass=Employee)' sAMAccountName sAMAccountType
```

### NTP
```bash
ntpdate -q [server]
ntptrace [-n] [-m maxhosts] [server]
ntpdc [-c listpeers] [host]
ntpdc -p [host]
ntpq -p [host]
```

### NFS
```bash
rpcinfo -p [target]
showmount -e [target]
python3 rpc-scan.py [target] --rpc
./superenum   # then enter Target.txt
```

### SMTP
```bash
telnet [target] 25
# VRFY username
# EXPN username
# RCPT TO: username

nmap -p 25,365,587 --script=smtp-commands [target]
nmap -p 25 --script=smtp-open-relay [target]
nmap -p 25 --script=smtp-enum-users [target]
nmap -p25 --script smtp-enum-users --script-args smtp-enum-users.methods={VRFY,EXPN,RCPT} [target] -oN smtp_enum.txt

msfconsole -q -x "use auxiliary/scanner/smtp/smtp_enum; set RHOSTS [target]; run; exit"
msf > use auxiliary/scanner/smtp/smtp_enum
msf auxiliary(smtp_enum) > set RHOST [target]
msf auxiliary(smtp_enum) > set USER_FILE [wordlist]
msf auxiliary(smtp_enum) > run

smtp-user-enum.pl -M VRFY -U userlist.txt -t [target]
smtp-user-enum.pl -u username -t [target] -p 25
```

### DNS
```bash
dig ns [domain]
dig @[nameserver] [domain] axfr
nslookup
  set querytype=soa
  [domain]
  /ls -d [domain]

dnsrecon -t axfr -d [domain]
dig @[DNS server IP] [domain] A +norecurse
dig @[DNS server IP] [domain] A +recurse

ldns-walk @[DNS server IP] [domain]
dnsrecon -d [domain] -z
amass enum -d [domain]
amass enum -passive -d [domain] -src
amass enum -active -d [domain] -brute -w /usr/share/wordlists/amass/all.txt

nmap --script=broadcast-dns-service-discovery [domain]
nmap -T4 -p 53 --script dns-brute [domain]
nmap -Pn -sU -p 53 --script=dns-recursion [target]
nmap -sU -p 53 --script dns-nsec-enum --script-args dns-nsec-enum.domains=[domain] [target]
```

### IPsec
```bash
nmap –sU –p 500 [target]
ike-scan –M [target gateway IP]
nmap -sU -p 500 –script=ike-version [target]
```

### VoIP
```bash
svmap [target network range/IP]
```

### RPC
```bash
nmap -sR [target IP/network]
nmap -T4 –A [target IP/network]
```

### Unix/Linux User Enumeration
```bash
rusers [-a] [-l] [-u|-h|-i] [Host...]
rwho [-a]
finger [-l] [-m] [-p] [-s] [user...] [user@host...]
```

### SMB
```bash
nmap -p 445 -A [target IP]
nmap -p 445 --script smb-protocols [target IP]
nmap -p 139 --script smb-protocols [target IP]
nmap -p 445 --script smb-enum-shares [target IP]
```

---

*End of Cheat Sheet — CEH Module 04: Enumeration*
