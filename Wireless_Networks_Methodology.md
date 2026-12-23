# CEH Module 16 — Hacking Wireless Networks: Detailed Methodology Cheat Sheet

Source: Module 16_ Hacking Wireless Networks.pdf
Module: Hacking Wireless Networks (Module 16 of CEH v12/AI-enhanced edition)

---

## 1. WIRELESS CONCEPTS

### 1.1 Wireless Network Definition
A wireless network is an unbounded data communication system that uses radio-frequency (RF) technology to communicate with devices and obtain data. It frees the user from complicated and multiple wired connections using electromagnetic (EM) waves to interconnect two individual points without establishing any physical connection.

### 1.2 Wireless Terminology

| Term | Description |
|------|-------------|
| **GSM** | Global System for Mobile Communications; universal system used for mobile data transmission in wireless networks worldwide |
| **Bandwidth** | Amount of information that may be broadcast over a connection; measured in bits per second (bps) |
| **Access Point (AP)** | Connects wireless devices to a wireless/wired network; serves as a switch or hub between a wired LAN and wireless network |
| **BSSID** | Basic Service Set Identifier; MAC address of an AP or base station that has set up a basic service set (BSS) |
| **ISM Band** | Industrial, scientific, and medical band; set of frequencies used by international industrial, scientific, and medical communities |
| **Hotspot** | Places where wireless networks are available for public use; areas with Wi-Fi availability |
| **Association** | Process of connecting a wireless device to an AP |
| **SSID** | Service Set Identifier; 32-alphanumeric-character unique identifier given to a WLAN that acts as a wireless identifier of the network |
| **OFDM** | Orthogonal frequency-division multiplexing; method of digital modulation of data in which a signal is split into multiple carrier frequencies |
| **MIMO-OFDM** | Multiple input, multiple output-OFDM; influences spectral efficiency of 4G and 5G wireless communication services |
| **DSSS** | Direct-sequence spread spectrum; multiplies the original data signal with a pseudo-random noise-spreading code |
| **FHSS** | Frequency-hopping spread spectrum; method of transmitting radio signals by rapidly switching a carrier among many frequency channels |

### 1.3 Types of Wireless Networks
- **Extension to a Wired Network**: Extends a wired network by placing APs between a wired network and wireless devices. AP types: Software APs (SAPs), Hardware APs (HAPs)
- **Multiple Access Points**: Connects computers wirelessly using multiple APs; overlapping coverage areas enable roaming
- **LAN-to-LAN Wireless Network**: Local computers on different networks interconnected via hardware APs
- **3G/4G/5G Hotspot**: Provides Wi-Fi access to Wi-Fi-enabled devices

### 1.4 Wireless Standards (IEEE 802.11 Family)

| Standard | Frequency (GHz) | Modulation | Speed (Mbps) | Range (Meters) |
|----------|-----------------|------------|--------------|----------------|
| 802.11 (Wi-Fi) | 2.4 / 5 | DSSS, FHSS | 1, 2 | 20 – 100 / 35 – 100 |
| 802.11a | 5 | OFDM | 6, 9, 12, 18, 24, 36, 48, 54 | Up to 35 |
| 802.11b | 2.4 | DSSS | 1, 2, 5.5, 11 | 35 – 140 |
| 802.11g | 2.4 | OFDM | 6, 9, 12, 18, 24, 36, 48, 54 | 38 – 140 |
| 802.11n | 2.4, 5 | MIMO-OFDM | 54 – 600 | 70 – 250 |
| 802.11ac | 5 | OFDM | Gigabit | Higher |
| 802.11ax (Wi-Fi 6) | 2.4 to 5 | OFDMA, 1024-QAM | Up to 9.6 Gbps | Dense environments |
| 802.11be (Wi-Fi 7) | 2.4, 5, 6 | QAM, MLO | Up to 30 Gbps | 120 |
| 802.11ad | 60 | New PHY layer | Very high | Short range |
| 802.15.1 (Bluetooth) | 2.4 | GFSK, π/4-DPSK, 8DPSK | 25 – 50 | 10 – 240 |
| 802.15.4 (ZigBee) | 0.868, 0.915, 2.4 | O-QPSK, GFSK, BPSK | 0.02, 0.04, 0.25 | 1 – 100 |
| 802.16 (WiMAX) | 2 – 11 | SOFDMA | 34 – 1000 | 1-6 miles |
| 802.11d | Regulatory domains | Enhancement to 802.11a/b | | |
| 802.11e | QoS for voice/video | MAC layer mechanisms | | |

### 1.5 Wi-Fi Authentication Process

| Mode | Description |
|------|-------------|
| **Pre-Shared Key (PSK)** | WPA/WPA2-Personal; single shared password manually entered into both the wireless router and the client device |
| **Centralized Authentication (RADIUS/802.1X)** | WPA/WPA2-Enterprise; centralized authentication server (RADIUS) sends authentication keys to AP and client; each user has unique credentials |

### 1.6 Types of Wireless Antennas

| Antenna Type | Description |
|--------------|-------------|
| **Directional** | Broadcasts and receives radio waves from a single direction; reduces interference |
| **Omnidirectional** | Radiates EM energy in all directions; 360° horizontal radiation pattern |
| **Parabolic Grid** | Uses satellite dish principle with grid of aluminum wires; very-long-distance Wi-Fi transmissions (up to 10 miles); useful for Layer-1 DoS and MITM attacks |
| **Yagi** | Unidirectional antenna; high gain and low SNR ratio; consists of reflector, dipole, and directors |
| **Dipole** | Straight electrical conductor measuring half a wavelength; bilaterally symmetrical |
| **Reflector** | Concentrates EM energy at a focal point; generally parabolic |

### 1.7 SSID
SSID is a case-sensitive, human-readable unique identifier of a WLAN, 32 alphanumeric characters in length. Part of frame header of packets sent over a WLAN. SSID does not provide security because it is easy to obtain as plaintext from packets. Default SSID is often the vendor's name.

---

## 2. WIRELESS ENCRYPTION ALGORITHMS

### 2.1 WEP (Wired Equivalent Privacy)
- Component of IEEE 802.11 WLAN standards; uses RC4 symmetric encryption algorithm
- 64-bit WEP uses 40-bit key; 128-bit WEP uses 104-bit key; 256-bit WEP uses 232-bit key
- **How WEP Works:**
  1. CRC-32 checksum calculates a 32-bit integrity check value (ICV) for the data
  2. A 24-bit arbitrary number known as the initialization vector (IV) is added to the WEP key; together called the WEP seed
  3. The WEP seed is used as input to the RC4 algorithm to generate a keystream, bit-wise XORed with data + ICV to produce encrypted data
  4. The IV field (IV + PAD + KID) is added to the ciphertext to generate a MAC frame

### 2.2 WPA (Wi-Fi Protected Access)
- Security protocol defined by 802.11i standard; uses TKIP for data encryption
- TKIP uses RC4 stream cipher with 128-bit keys and 64-bit MIC
- WEP uses 40-bit or 104-bit encryption key; TKIP uses 128-bit keys for each packet
- **TKIP Components:** Per-packet mixing functions, MICs, extended IVs, re-keying mechanisms
- **Temporal Keys (TK):** Derived from pairwise master key (PMK); changed every 10,000 packets
- **Four-Way Handshake (TK Installation):**
  1. AP sends an ANonce to the client, which uses it to construct the pairwise transient key (PTK)
  2. Client responds with its own Nonce value (SNonce) to the AP, together with an MIC
  3. AP sends the group temporal key (GTK) and a sequence number, together with another MIC
  4. Client confirms that the temporal keys are installed
- **How WPA Works:** TK, transmit address, and TKIP sequence counter (TSC) used as input to RC4 to generate keystream; MSDU and MIC combined using Michael algorithm; fragmented to generate MPDU; 32-bit ICV calculated for MPDU; MPDU + ICV bitwise XORed with keystream to produce encrypted data; IV added to encrypted data to generate MAC frame

### 2.3 WPA2
- Replaced WPA in 2006; compatible with 802.11i standard; uses NIST FIPS 140-2-compliant AES encryption algorithm and CCMP
- **Modes of Operation:**
  - **WPA2-Personal:** Uses pre-shared key (PSK); each wireless device uses the same 256-bit key generated from a password; 128-bit key derived from passphrase of 8–63 ASCII characters
  - **WPA2-Enterprise:** Uses EAP or RADIUS for centralized client authentication; token cards, Kerberos, certificates
- **How WPA2 Works:** Additional authentication data (AAD) generated using MAC header; sequenced packet number (PN) and portion of MAC header generate a Nonce; plaintext data, temporal keys, AAD, and Nonce used as input for AES and CCMP encryption; PN included in CCMP header for protection against replay attacks

### 2.4 WPA3
- Announced by Wi-Fi Alliance in January 2018; two variants: WPA3-Personal and WPA3-Enterprise
- **WPA3-Personal:** Uses Simultaneous Authentication of Equals (SAE), also known as Dragonfly Key Exchange, replacing PSK; resistance to offline dictionary attacks; resistance to key recovery; forward secrecy
- **WPA3-Enterprise:** Uses GCMP-256 for authenticated encryption; HMAC-SHA-384 for key derivation; ECDH and ECDSA using 384-bit elliptic curve for key establishment; BIP-GMAC-256 for frame protection
- **Enhancements:** Secured handshake (SAE/Dragonfly), Wi-Fi Easy Connect (DPP), Unauthenticated encryption (OWE), Bigger session keys (192 bits or higher)

### 2.5 Comparison of WEP, WPA, WPA2, WPA3

| Algorithm | IV Size | Encryption Key Length | Key Management | Integrity Check |
|-----------|---------|----------------------|----------------|-----------------|
| WEP (RC4) | 24-bits | 40/104-bits | None | CRC-32 |
| WPA (RC4, TKIP) | 48-bits | 128-bits | 4-way handshake | Michael algorithm and CRC-32 |
| WPA2 (AES-CCMP) | 48-bits | 128-bits | 4-way handshake | CBC-MAC |
| WPA3 (AES-GCMP 256) | 1 - 2^64 | 192-bits | ECDH and ECDSA | BIP-GMAC-256 |

### 2.6 WEP Flaws
- No defined method for encryption key distribution; PSKs rarely changed
- RC4 key scheduling vulnerabilities; same key used repeatedly
- Weak IVs allow attackers to deduce base WEP key
- Tools such as Fern Wifi Cracker and WEP-key-break can crack WEP keys
- Fluhrer–Mantin–Shamir (FMS) attack exploits RC4 key scheduling weakness when IVs are reused

### 2.7 WPA Issues
- Weak passwords vulnerable to password-cracking attacks
- Lack of forward secrecy
- Vulnerability to packet spoofing and decryption
- Predictability of group temporal key (GTK)
- Guessing of IP addresses

### 2.8 WPA2 Issues
- Weak passwords vulnerable to eavesdropping, dictionary, and password-cracking attacks
- Lack of forward secrecy
- Vulnerability to MITM and DoS attacks (Hole96 vulnerability)
- Predictability of GTK
- KRACK vulnerabilities (key reinstallation attack)
- Vulnerability to wireless DoS attacks
- Insecure WPS PIN recovery

### 2.9 WPA3 Issues
- Implementation challenges; limited adoption; resource intensive
- Configuration errors
- Timing attacks on SAE implementations
- Cache-based side-channel attacks
- Transition mode weakness
- Hardware requirements

---

## 3. WIRELESS THREATS

### 3.1 Access Control Attacks

| Attack Type | Description | Method and Tools |
|-------------|-------------|-----------------|
| **MAC Spoofing** | Reconfigure MAC address to appear as an authorized AP to a host on a trusted network | SMAC |
| **AP Misconfiguration** | Improperly configured critical security settings at APs expose network to vulnerabilities | Default SSIDs, weak passwords, configuration errors |
| **Ad Hoc Associations** | Wi-Fi clients communicate directly without AP; inherently insecure, no strong authentication or encryption | Ad-hoc mode exploitation |
| **Promiscuous Client** | Attacker places AP near target Wi-Fi network with common SSID and stronger signal; lures client to connect | Evil twin, fake AP |
| **Client Mis-association** | Client connects with an AP outside the legitimate network; attacker sets up rogue AP outside corporate perimeter | Rogue AP, spoofed SSID beacons |
| **Unauthorized Association** | Accidental association or malicious association using soft APs instead of corporate APs | Soft AP, laptop NIC as AP |

### 3.2 Integrity Attacks

| Attack Type | Description | Method and Tools |
|-------------|-------------|-----------------|
| **Data-Frame Injection** | Constructing and sending forged 802.11 frames | Airpwn-ng, Wperf |
| **WEP Injection** | Constructing and sending forged WEP encryption keys | WEP cracking + injection tools |
| **Bit-Flipping Attacks** | Capturing frame and flipping random bits in data payload, modifying ICV | Bit-flipping tools |
| **Extensible AP Replay** | Capturing 802.1X EAP protocols (Identity, Success, Failure) for later replay | Wireless capture + injection tools |
| **Data Replay** | Capturing 802.11 data frames for later (modified) replay | Capture + injection tools |
| **Initialization Vector Replay Attacks** | Deriving keystream by sending plaintext message | IV replay tools |
| **RADIUS Replay** | Capturing RADIUS Access-Accept or Reject messages for later replay | Ethernet capture + injection tools |
| **Wireless Network Viruses** | Compromise APs | Virus delivery tools |

### 3.3 Confidentiality Attacks

| Attack Type | Description | Method and Tools |
|-------------|-------------|-----------------|
| **Eavesdropping** | Capturing and decoding unprotected application traffic | Wireshark, Ettercap, Kismet, commercial analyzers |
| **Traffic Analysis** | Inferring information from observation of external traffic characteristics | Wireshark, Ettercap, Snort |
| **Cracking WEP Key** | Capturing data to recover WEP key using brute force or FMS cryptanalysis | Aircrack-ng, WEPCrack |
| **Evil Twin AP** | Posing as authorized AP by beaconing WLAN's SSID to lure users | Hostapd, EvilTwinFramework, Wifiphisher |
| **Honeypot AP** | Setting AP's SSID same as legitimate AP | Manipulating SSID |
| **Session Hijacking** | Manipulating network so attacker's host appears to be desired destination | Session manipulation tools |
| **Masquerading** | Pretending to be authorized user to gain access to system | Stealing login IDs/passwords, bypassing authentication |
| **MITM Attack** | Running conventional MITM tools on evil-twin AP to intercept TCP sessions or SSL/SSH tunnels | dsniff, Ettercap, aLTEr attack |

### 3.4 Availability Attacks

| Attack Type | Description | Method and Tools |
|-------------|-------------|-----------------|
| **Access Point Theft** | Physically removing an AP from its installed location | Stealth and/or speed |
| **Disassociation Attacks** | Destroying connectivity between AP and client | Destruction of connectivity |
| **EAP-Failure** | Observing valid 802.1X EAP exchange then sending forged EAP-Failure message | Airtool Pi |
| **Beacon Flood** | Generating thousands of counterfeit 802.11 beacons | Beacon flood tools |
| **Denial-of-Service** | Exploiting CSMA/CA clear channel assessment (CCA) to make channel appear busy | Adapter supporting CW Tx mode, low-level utility for continuous transmissions |
| **De-authenticate Flood** | Flooding client(s) with forged de-authenticates or disassociates | AirJack |
| **Routing Attacks** | Distributing routing information within network | RIP protocol, AODV, DSR protocols using wormhole and sinkhole attacks |
| **Authenticate Flood** | Sending forged authenticates or associates from random MACs to fill target AP's association table | AirJack |
| **ARP Cache Poisoning Attacks** | Creating many attack vectors | ARP spoofing tools |
| **Power Saving Attacks** | Transmitting spoofed TIM or DTIM to client in power-saving mode | TIM/DTIM spoofing tools |
| **TKIP MIC Exploit** | Generating invalid TKIP data to exceed target AP's MIC error threshold, suspending WLAN service | TKIP MIC exploitation tools |

### 3.5 Authentication Attacks

| Attack Type | Description | Method and Tools |
|-------------|-------------|-----------------|
| **PSK Cracking** | Recovering WPA PSK from captured key handshake frames using dictionary attack | Cowpatty, Fern Wifi Cracker |
| **LEAP Cracking** | Recovering user credentials from captured 802.1X LEAP packets using dictionary attack | Asleap, THC-LEAPcracker |
| **VPN Login Cracking** | Gaining user credentials (PPTP password, IPsec PSK) using brute-force | ike_scan, IKECrack, Anger, THC-pptp-bruter |
| **Domain Login Cracking** | Recovering user credentials by cracking NetBIOS password hashes | John the Ripper, L0phtCrack, THC-Hydra |
| **Key Reinstallation Attack** | Exploiting four-way handshake of WPA2 protocol | Nonce reuse technique |
| **Identity Theft** | Capturing user identities from cleartext 802.1X Identity Response packets | Packet capturing tools |
| **Shared Key Guessing** | Attempting 802.11 shared key authentication with vendor default or cracked WEP keys | WEP cracking tools, Wifite |
| **Password Speculation** | Repeatedly attempting 802.1X authentication using captured identity | Password dictionary |
| **Application Login Theft** | Capturing user credentials from cleartext application protocols | Ace Password Sniffer, dsniff, Wi-Jacking Attack |

### 3.6 Honeypot AP Attack
Attacker sets up unauthorized wireless network using rogue AP with high-power antennas and same SSID as target network. Transmits stronger beacon signal than legitimate APs so NICs searching for strongest signal connect to rogue AP.

### 3.7 Wormhole Attack
Exploits dynamic routing protocols (DSR, AODV). Attacker builds tunnel between source (S) and destination (D) using malicious node (M). Sniffs RREQ from S and forwards to D before original reaches D; sniffs RREP from D and forwards to S. Creates fake direct link between S and D via M.

### 3.8 Sinkhole Attack
Variant of selective forwarding attack; attacker advertises compromised node as shortest route to base station; places malicious node near base station; attracts neighboring nodes with fake routing path information.

### 3.9 Inter-Chip Privilege Escalation / Wireless Co-Existence Attack
Exploits vulnerabilities in wireless chips (Bluetooth, Wi-Fi, combo chips). Bluetooth chip can capture credentials from Wi-Fi chip or manipulate traffic going through Wi-Fi chip.

### 3.10 aLTEr Attack (LTE/4G)
Performed on LTE devices encrypting user data in AES-CTR mode (no integrity protection). Attacker installs virtual fake communication tower between two authentic endpoints.
- **Steps:** Install malicious tower masquerading as real tower → Determine user's position and send packet appearing as valid request to real tower → Real tower responds with requested web link → Attacker connects user to unwanted/harmful websites
- **Phases:** Information gathering (identity mapping, website fingerprinting) → Attack phase (MITM using fake tower, DNS spoofing)

### 3.11 Wi-Jacking Attack
Gaining access to wireless networks without cracking mechanisms.
- **Conditions:** Active client connected to target network; client connected to open network with auto-reconnection; chromium-based browser; browser stores router admin interface credentials; router uses unencrypted HTTP for configuration interface
- **Steps:** Send de-authentication requests using aireplay-ng → Perform KARMA attack using hostapd-wpe → Use dnsmasq and Python scripts to inject malicious URL → Wait for victim to access HTTP page → Use XMLHttpRequest to login to router and extract WPA2 PSK

### 3.12 RFID Cloning Attack
Capturing data from legitimate RFID tag and creating clone using new chip. Tools: iCopy-X, RFIDler, RFID Mifare Cloner, Flipper Zero, Boscloner Pro.

---

## 4. WIRELESS HACKING METHODOLOGY

### 4.1 Methodology Steps

| Step | Description |
|------|-------------|
| **1. Wi-Fi Discovery** | Find Wi-Fi network or device; locate target wireless network using tools such as inSSIDer, NetSurveyor |
| **2. Wireless Traffic Analysis** | Analyze traffic of discovered wireless network; determine vulnerabilities and susceptible victims |
| **3. Launch of Wireless Attacks** | Launch various attacks (fragmentation, MAC spoofing, DoS, ARP poisoning) |
| **4. Wi-Fi Encryption Cracking** | Crack WPA/WPA2/WPA3 encryption |
| **5. Wi-Fi Network Compromising** | Gain unauthorized access to network resources |

---

## 5. WI-FI DISCOVERY

### 5.1 Wireless Network Footprinting
Footprinting involves locating and analyzing the network. Attacker identifies the BSS provided by the AP using the SSID.

**Passive Footprinting Method:** Attacker detects existence of AP by sniffing packets from airwaves; discloses wireless devices, APs, and SSID; attacker neither connects to APs/clients nor injects data packets.

**Active Footprinting Method:** Attacker's wireless device sends probe request with SSID to AP and waits for response. If no SSID in advance, sends probe request with empty SSID; most APs respond with their own SSID in probe response packet.

**Finding Wi-Fi Networks in Range:** Attackers use Wi-Fi chalking techniques:
- **WarWalking:** Walking around with Wi-Fi-enabled laptops with wireless discovery tool
- **WarChalking:** Drawing symbols in public places to advertise open Wi-Fi networks
- **WarFlying:** Using drones to detect open wireless networks
- **WarDriving:** Driving around with Wi-Fi-enabled laptops with wireless discovery tool

**Tools:** Laptop with Wi-Fi card, external Wi-Fi antenna, network discovery software

### 5.2 Wi-Fi Discovery Tools

| Tool | Source | Description |
|------|--------|-------------|
| **inSSIDer** | https://www.metageek.com | Wi-Fi optimization and troubleshooting tool; scans for wireless networks; visualizes signal strengths and channels; exports Wi-Fi and GPS data to KML file |
| **Sparrow-wifi** | https://github.com | GUI-based 2.4 GHz and 5 GHz Wi-Fi spectral awareness tool; integrates SDR (HackRF), Bluetooth tools (Ubertooth), GPS; discovers Wi-Fi APs, identifies SSIDs, source hunting, spectrum analysis |
| **Wi-Fi Scanner** | https://lizardsystems.com | Wi-Fi network discovery |
| **Acrylic WiFi Heatmaps** | https://www.acrylicwifi.com | Wi-Fi heatmap discovery |
| **WirelessMon** | https://www.passmark.com | Wi-Fi discovery |
| **Ekahau Wi-Fi Heatmaps** | https://www.ekahau.com | Wi-Fi heatmap discovery |
| **NetSpot** | https://www.netspotapp.com | Wi-Fi discovery |
| **AirMagnet Survey PRO** | https://www.netally.com | Wi-Fi survey |

**Mobile-based Wi-Fi Discovery Tools:** WiFi Analyzer, Opensignal, Network Signal Info Pro, Net Signal Pro:WiFi & 5G Meter, NetSpot WiFi Analyzer, WiFiman

### 5.3 Finding WPS-Enabled APs (Wash Command)
Wash is a command-line utility to identify WPS-enabled APs and check whether AP is in locked state. Part of Reaver package.

**Wash Command Arguments:**
| Argument | Description |
|----------|-------------|
| `-i, --interface=[iface]` | Specifies interface to capture packets |
| `-a, --all` | Displays all access points, including those with WPS disabled |
| `-f, --file [FILE...]` | Reads packets from captured files |
| `-c, --channel=[num]` | Specifies channel to listen |
| `-o, --out-file=[file]` | Writes data to a file |
| `-n, --probes=[num]` | Specifies maximum number of probes to send to each AP |
| `-D, --daemonize` | Wash daemonize |
| `-5, --5ghz` | Use 5 GHz 802.11 channels |
| `-s, --scan` | Run in scan mode |
| `-u, --survey` | Use survey mode (default) |

**Command:**
```
# sudo wash -i wlan0
```

---

## 6. WIRELESS TRAFFIC ANALYSIS

### 6.1 Wireless Sniffing
Sniffing is eavesdropping where attackers intercept ongoing wireless communication. Attackers tune receiver to target transmission frequency and identify target communication protocol. Monitor mode must be enabled on Wi-Fi card.

**Wi-Fi Packet Sniffing Tools:**
| Tool | Source | Description |
|------|--------|-------------|
| **Wireshark** | https://www.wireshark.org | Network protocol sniffer and analyzer; captures and interactively browses traffic; reads 802.11 wireless LAN; Npcap integrated for WLAN traffic analysis |
| **CommView for Wi-Fi** | https://www.tamos.com | Wireless network monitor and analyzer for 802.11 a/b/g/n; captures packets; decrypts packets with user-defined WPA-PSK keys |
| **Omnipeek Network Protocol Analyzer** | https://www.liveaction.com | Wi-Fi packet sniffer |
| **Kismet** | https://www.kismetwireless.net | Wi-Fi packet sniffer |
| **SolarWinds Network Performance Monitor** | https://www.solarwinds.com | Network monitoring |
| **Acrylic Wi-Fi Analyzer** | https://www.acrylicwifi.com | Wi-Fi analyzer |
| **airgeddon** | https://github.com | Wi-Fi auditing tool |

### 6.2 Choosing the Optimal Wi-Fi Card
- Determine Wi-Fi requirements (listen only vs. listen and inject)
- Learn capabilities of wireless card (card manufacturer vs. chipset manufacturer)
- Determine chipset of Wi-Fi card (Internet search, Windows driver filenames, manufacturer's page, direct chip view, FCC ID Search)
- Verify chipset capabilities (OS compatibility)
- Determine drivers and patches required

### 6.3 Spectrum Analysis
Spectrum analyzers discover presence of wireless networks; monitor spectrum usage; measure spectrum power of known and unknown signals.

**RF Monitoring and Spectrum Analyzing Tools:**
| Tool | Source |
|------|--------|
| **RF Explorer** | https://rfexplorer.com |
| **Chanalyzer** | https://www.metageek.com |
| **AirCheck G3 Pro** | https://www.netally.com |
| **Spectraware S1000** | https://thinkrf.com |
| **RSA306B USB Spectrum Analyzer** | https://www.tek.com |
| **RF Explorer 6G** | https://j3.rf-explorer.com |
| **RFXpert** | https://www.dektec.com |
| **Monics 200** | https://www.kratosdefense.com |
| **Monics satID** | https://www.kratosdefense.com |
| **Signal Hound** | https://signalhound.com |
| **FieldSENSE** | https://www.fieldsense.com |

---

## 7. LAUNCH OF WIRELESS ATTACKS

### 7.1 Aircrack-ng Suite
Source: https://www.aircrack-ng.org

| Component | Description |
|-----------|-------------|
| **Airbase-ng** | Captures WPA/WPA2 handshake; can act as ad-hoc AP |
| **Aircrack-ng** | WEP and WPA/WPA2 PSK cracking tool |
| **Airdecap-ng** | Decrypts WEP/WPA/WPA2; strips wireless headers from Wi-Fi packets |
| **Airdrop-ng** | Targeted, rule-based de-authentication of users |
| **Aireplay-ng** | Gathers initialization vectors (WEP IVs) and WPA handshakes |
| **Airgraph-ng** | Creates client–AP relationship and common probe graph from airodump file |
| **Airmon-ng** | Switches from managed mode to monitor mode on wireless interfaces |
| **Airodump-ng** | Captures packets of raw 802.11 frames and collects WEP IVs |
| **Airolib-ng** | Stores and manages ESSID and password lists used in WPA/WPA2 cracking |
| **Airtun-ng** | Creates virtual tunnel interface to monitor encrypted traffic and inject arbitrary traffic |

### 7.2 Detection of Hidden SSIDs (aircrack-ng suite + mdk3)

**Steps:**
1. Run airmon-ng in monitor mode:
   ```
   airmon-ng start [Wireless interface]
   ```
   (Run `airmon-ng check kill` if processes cause trouble)

2. Start airodump-ng to discover SSIDs on the interface:
   ```
   airodump-ng [Wireless Interface]
   ```

3. Open another terminal as root and run mdk3 to brute force and retrieve actual hidden SSID:
   ```
   mdk3 [Wireless Interface] p -b 1 -c [Channel] -t [Target BSSID]
   ```

**mdk3 command options:**
| Option | Description |
|--------|-------------|
| `p` | Basic probing and ESSID Brute-force mode |
| `-b` | Beacon flood mode |
| `1` | EAPOL logoff test |
| `-c` | Selection channel |
| `-t` | Target BSSID |

### 7.3 Denial-of-Service Attacks

**Disassociation Attack:** Attacker makes victim unavailable by destroying connectivity between AP and client.

**De-authentication Attack:** Attacker floods station(s) with forged de-authenticates or disassociates to disconnect users from an AP.

### 7.4 Man-in-the-Middle (MITM) Attack

**MITM Attack Steps:**
1. Attacker sniffs victim's wireless parameters (MAC address, ESSID/BSSID, number of channels)
2. Attacker sends DEAUTH request to victim with spoofed source address of victim's AP
3. Victim's computer is de-authenticated and searches all channels for new valid AP
4. Attacker sets forged AP on new channel with original MAC address (BSSID) and ESSID of victim's AP
5. After victim associates to forged AP, attacker spoofs victim to connect to original AP
6. Attacker positions between AP and victim, listening to all traffic

**MITM Attack Using Aircrack-ng:**
1. Run airmon-ng in monitor mode
2. Start airodump to discover SSIDs on interface
3. De-authenticate client using aireplay-ng
4. Associate wireless card (fake association) with AP using aireplay-ng

### 7.5 MAC Spoofing Attack

**AP MAC Spoofing:** Attacker impersonates legitimate AP by changing MAC address to match trusted AP. Identifies MAC address of legitimate AP by monitoring traffic or scanning; configures rogue AP with same MAC address and SSID; uses deauthentication packets to force users off legitimate AP.

**MAC Spoofing:** Attackers change MAC address to that of authenticated user to bypass MAC filtering. Set value returned by ifconfig to another hex value (aa:bb:cc:dd:ee:ff) using sudo command.

**MAC Spoofing Tools:**
| Tool | Source |
|------|--------|
| **Technitium MAC Address Changer** | https://technitium.com |
| **LizardSystems Change MAC Address** | MAC address change tool |

### 7.6 Wireless ARP Poisoning Attack
ARP poisoning corrupts ARP cache with wrong MAC addresses by sending ARP replay packet with wrong MAC address. Impacts all hosts in subnet.

**ARP Poisoning Attack Using Ettercap Steps:**
1. Launch Ettercap GUI; enable unified sniffing (Sniff → Unified Sniffing)
2. In Ettercap Setup, set Primary interface to sniff
3. Identify target host (Hosts → Scan for Hosts; Hosts → Hosts List)
4. Select View → Connections to snoop on identified connections
5. Select hosts for ARP spoofing (Hosts → Targets → Current targets)
6. Select MITM → ARP poisoning; select "Sniff remote connections" and click OK

### 7.7 Rogue APs
Unauthorized APs allow anyone with 802.11-equipped device to connect to corporate network. Rogue APs are not configured for security and provide backdoor access.

**Rogue AP Deployment Steps:**
1. Choose appropriate location to plug in rogue AP for maximum coverage
2. Disable SSID broadcast (silent mode) and management features
3. Place AP behind firewall to avoid network scanners
4. Deploy rogue AP for short period

**Rogue AP Scenarios:**
- Compact pocket-sized rogue AP plugged into Ethernet port
- Rogue AP connected to corporate network over Wi-Fi link
- USB-based rogue AP plugged into network machine
- Software-based rogue AP running on network Windows machine

### 7.8 Creation of a Rogue AP Using MANA Toolkit
MANA Toolkit creates rogue APs, performs sniffing and MITM attacks, bypasses HTTPS and HSTS.

**Steps:**
1. Modify MANA's configuration file `hostapd-mana.conf` to set up fake AP; set wireless interface (wlan0), MAC address (BSSID), SSID (e.g., "Free Internet")
2. Modify script file `start-nat-simple.sh`; set wireless card parameter phy (wlan0) and upstream parameter (eth0)
3. Execute script:
   ```
   # bash [Path to MANA]/mana-toolkit/run-mana/start-nat-simple.sh
   ```
4. Connect Windows machine or mobile device to rogue AP (e.g., "Free Internet")
5. Use tcpdump and Wireshark to capture and analyze packets

### 7.9 Evil Twin
Evil twin is wireless AP pretending to be legitimate AP by imitating its SSID. KARMA tool monitors station probes to create evil twin; passively listens to wireless probe request frames and adopts commonly used SSID.

**Set Up of a Fake Hotspot (Evil Twin) Steps:**
1. Enable Internet Connection Sharing in Windows or Internet Sharing in macOS
2. Broadcast Wi-Fi connection and run sniffer program to capture passwords

### 7.10 Key Reinstallation Attack (KRACK)
Exploits flaws in four-way handshake process in WPA2 authentication protocol. Attacker forces Nonce reuse; captures victim's ANonce key; manipulates and replays cryptographic handshake messages. Works against WPA and WPA2, personal and enterprise, ciphers WPA-TKIP, AES-CCMP, GCMP.

### 7.11 Jamming Signal Attack
Jamming overwhelms volumes of malicious traffic resulting in DoS to authorized users. Uses specialized hardware; signals appear as noise to devices on wireless network.

**Jamming Signal Attack Procedure:**
1. Attacker stakes out target area with high-gain amplifier drowning out legitimate AP
2. Users unable to log in or disconnected by overpowering signal
3. Jamming signal causes DoS because 802.11 is CSMA/CA protocol requiring period of silence before radio transmits

**Wi-Fi Jamming Devices:**
| Device | Range | Antennas | Frequency Bands | Working Time |
|--------|-------|----------|-----------------|--------------|
| PCB-4510 | 50–150 m | 10 | GSM, 3G, UMTS, 4G LTE, Wi-Fi 11.b&g, GPS, 5G, Wi-Fi 11.a | 1-2 hours |
| CPB-2920 | 10–40 m | 20 | CDMA, DCS, PCS, 3G, UMTS, 4G, WiFi 11.b & g, 4G WiMAX Sprint, 5G, GPS, Lojack, VHF, Car Remote, UHF | No limit |
| CPB-2612H-5G | 20–60 m | 12 | 5G, 4G, GSM, DCS, 3G, UMTS, WiFi 11.b & g, Lojack Car Tracking, UHF, VHF | No limit |
| CPB-2080-5G | 10–40 m | 8 | 5G, 4G, GSM900, DCS, 3G, UMTS, WiFi 11.b & g | No limit |
| PCB-2112 | 20–50 m | 12 | CMDA, DCS, 3G, WiFi 11a, 4G, 5G, GPS VHF, UHF | 60-80 minutes |
| PCB-1016 | 10–30 m | 16 | CDMA, DCS, PCS, 3G, UMTS, 4G, 5G, WiFi, 11.b & g, 4G WiMAX Sprint, GPS, UHF Remote Control, 5G LTE | 3.0 hours |

### 7.12 aLTEr Attack (LTE/4G)
Attacker installs malicious tower masquerading as real tower → determines user's position and sends packet appearing as valid request → real tower responds → attacker connects user to harmful websites.

### 7.13 Wi-Jacking Attack
Steps: Send de-authentication requests using aireplay-ng → Perform KARMA attack using hostapd-wpe → Use dnsmasq and Python scripts to inject malicious URL → Wait for victim to access HTTP page → Use XMLHttpRequest to login to router and extract WPA2 PSK.

### 7.14 RFID Cloning Attack
Tools: iCopy-X, RFIDler, RFID Mifare Cloner, Flipper Zero, Boscloner Pro.

---

## 8. WI-FI ENCRYPTION CRACKING

### 8.1 WPA/WPA2 Encryption Cracking Techniques

| Technique | Description |
|-----------|-------------|
| **WPA PSK** | Uses user-defined password to initialize four-way handshake; keys brute-forced using dictionary attacks |
| **Offline attack** | Attacker near AP for few seconds to capture WPA/WPA2 authentication handshake; crack offline without packet injection |
| **De-authentication attack** | Find actively connected client; force client to disconnect; capture authentication packet when client reconnects; packet includes PMK crackable by dictionary/brute-force |
| **Brute forcing of WPA keys** | Use dictionary or tools such as aircrack and aireplay; compute-intensive |

### 8.2 Cracking WPA/WPA2 Using Aircrack-ng

**Steps:**
1. Monitor wireless traffic with airmon-ng:
   ```
   airmon-ng start [wireless interface]
   ```
   (Run `airmon-ng check kill` if processes cause trouble)

2. Run airodump-ng to get list of detected APs and connected clients:
   ```
   airodump-ng [Wireless Interface]
   ```

3. Select target wireless AP

4. Open new terminal and run airodump-ng to capture packets from targeted AP:
   ```
   airodump-ng --bssid [BSSID] -c 1 -w [ESSID] [Wireless interface]
   ```

5. Open new terminal and run aireplay-ng to send deauthentication packets:
   ```
   aireplay-ng -0 11 -a [Access point MAC address/BSSID] -c [MAC address of connected device] [Wireless interface]
   ```

6. Switch to airodump-ng terminal and keep capturing until WPA handshake received; captured packets saved in .cap file

7. Run aircrack-ng with password wordlist against captured .cap file:
   ```
   aircrack-ng -a2 [Access point MAC address/BSSID] -w password.txt [captured file name].cap
   ```

### 8.3 Additional WPA/WPA2 Cracking Tools

| Tool | Source |
|------|--------|
| **hashcat** | https://hashcat.net |
| **EAPHammer** | https://github.com |
| **Portable Penetrator** | https://www.secpoint.com |
| **WepCrackGui** | https://sourceforge.net |
| **Wifite** | https://github.com |

### 8.4 WPA Brute Forcing Using Fern Wifi Cracker
Source: https://github.com

**Steps:**
1. Run: `sudo fern-wifi-cracker`
2. Enable Monitor Mode by selecting Wi-Fi adapter and clicking "Monitor Mode"
3. Click "Scan for Access points" and select target WPA/WPA2 network
4. Initiate de-authentication attack by clicking "Attack" button
5. Tool notifies when WPA handshake captured
6. Choose wordlist file (e.g., rockyou.txt in /usr/share/wordlists/)
7. Click "Start WPA Attack"

### 8.5 WPA3 Encryption Cracking
WPA3 replaces four-way PSK handshake with Dragonfly (SAE) handshake. Dragonblood vulnerabilities allow key recovery, security downgrade, information-theft attacks. Tools: Dragonslayer, Dragonforce, Dragondrain, Dragontime.

**Downgrade Security Attacks:**
- Exploiting backward compatibility: Rogue AP with only WPA2 compatibility forces client through WPA2 four-way handshake
- Exploiting Dragonfly handshake: Attacker masquerades as authentic AP; informs user it doesn't support WPA3; suggests weaker WPA2

**Side-Channel Attacks:**
- Timing-based attack: Analyze time taken by Dragonfly handshake to encode password authentication; short-list possible passwords
- Cache-based attack: Inject malicious JavaScript/web application in browser; observe memory access patterns to retrieve password information

### 8.6 Cracking WPA3 Using Aircrack-ng and hashcat

**Steps:**
1. Set wireless interface to monitor mode:
   ```
   airmon-ng start [Wireless_Interface]
   ```

2. Run airodump-ng to capture handshake:
   ```
   airodump-ng wlan0mon
   ```
   Or focus on target:
   ```
   airodump-ng --bssid [BSSID] --channel [CH] --write capture wlan0mon
   ```

3. De-authenticate client to capture handshake:
   ```
   aireplay-ng --deauth 10 -a [BSSID] -c [Client_MAC] wlan0mon
   ```

4. Convert captured .cap file to .hccapx format using hcxtools:
   ```
   hcxpcapngtool -o capture.hccapx [capture].cap
   ```

5. Crack handshake using hashcat:
   ```
   hashcat -m 22000 capture.hccapx [/path/to/wordlist.txt]
   ```

### 8.7 Cracking WPS Using Reaver
Source: https://github.com

Reaver attacks Wi-Fi Protected Setup (WPS) registrar PINs to recover WPA/WPA2 passphrases.

**Steps:**
1. Set up wireless interface in monitoring mode:
   ```
   airmon-ng [start|stop] [interface]
   ```
   Example: `airmon-ng start wlan0`

2. Use Wash to detect WPS-enabled devices:
   ```
   wash -i [interface]
   ```
   Example: `wash -i mon0`

3. If WPS devices not detected, use Airodump-ng:
   ```
   airodump-ng [interface]
   ```
   Example: `airodump-ng wlan0mon`

4. Crack WPS PIN using Reaver:
   ```
   reaver -i [monitor-mode interface] -b [BSSID of target AP] -vv
   ```
   Example: `reaver –i wlan0mon -b B4:75:0E:89:00:60 -vv`

---

## 9. QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### Wi-Fi Discovery
```
# sudo wash -i wlan0                    # Discover WPS-enabled APs
airmon-ng start [interface]             # Enable monitor mode
airodump-ng [interface]                 # Scan for APs and clients
```

### Hidden SSID Detection
```
airmon-ng start [Wireless interface]
airodump-ng [Wireless Interface]
mdk3 [Wireless Interface] p -b 1 -c [Channel] -t [Target BSSID]
```

### De-authentication Attack
```
aireplay-ng -0 11 -a [BSSID] -c [Client MAC] [Wireless interface]
aireplay-ng --deauth 10 -a [BSSID] -c [Client_MAC] wlan0mon
```

### WPA/WPA2 Cracking (Aircrack-ng)
```
airmon-ng start [wireless interface]
airodump-ng --bssid [BSSID] -c 1 -w [ESSID] [Wireless interface]
aireplay-ng -0 11 -a [BSSID] -c [Client MAC] [Wireless interface]
aircrack-ng -a2 [BSSID] -w password.txt [capture].cap
```

### WPA3 Cracking (hcxtools + hashcat)
```
airmon-ng start [Wireless_Interface]
airodump-ng --bssid [BSSID] --channel [CH] --write capture wlan0mon
aireplay-ng --deauth 10 -a [BSSID] -c [Client_MAC] wlan0mon
hcxpcapngtool -o capture.hccapx [capture].cap
hashcat -m 22000 capture.hccapx [/path/to/wordlist.txt]
```

### WPS Cracking (Reaver)
```
airmon-ng start wlan0
wash -i mon0
airodump-ng wlan0mon
reaver -i wlan0mon -b [BSSID] -vv
```

### MAC Spoofing
```
ifconfig [interface] down
ifconfig [interface] hw ether aa:bb:cc:dd:ee:ff
ifconfig [interface] up
```

### Fern Wifi Cracker
```
sudo fern-wifi-cracker
```

### Aircrack-ng Suite Components
```
airbase-ng          # Capture WPA/WPA2 handshake; act as ad-hoc AP
aircrack-ng         # WEP/WPA/WPA2 PSK cracking
airdecap-ng         # Decrypt WEP/WPA/WPA2; strip wireless headers
airdrop-ng          # Targeted rule-based de-authentication
aireplay-ng         # Gather WEP IVs and WPA handshakes
airgraph-ng         # Create client-AP relationship graph
airmon-ng           # Switch managed/monitor mode
airodump-ng         # Capture raw 802.11 frames; collect WEP IVs
airolib-ng          # Store/manage ESSID and password lists
airtun-ng           # Virtual tunnel interface for traffic injection
```

---

## 10. COMPLETE WIRELESS HACKING METHODOLOGY SUMMARY

| Phase | Technique | Tools | Key Steps/Commands |
|-------|-----------|-------|-------------------|
| **Wi-Fi Discovery** | Passive/active footprinting, SSID detection, war driving/walking/flying | inSSIDer, Sparrow-wifi, Wi-Fi Scanner, Acrylic WiFi, NetSpot, WiFi Analyzer | `wash -i wlan0`, `airodump-ng [interface]` |
| **Wireless Traffic Analysis** | Packet sniffing, monitor mode, spectrum analysis | Wireshark, CommView for Wi-Fi, Omnipeek, Kismet, RF Explorer, Chanalyzer | Enable monitor mode; capture 802.11 frames |
| **Launch Wireless Attacks** | DoS (disassociation/de-auth), MITM, MAC spoofing, ARP poisoning, rogue AP, evil twin, jamming | Aireplay-ng, Ettercap, hostapd-wpe, dnsmasq, MANA Toolkit, airbase-ng, jammers | `aireplay-ng -0 11 -a [BSSID] -c [Client] [iface]` |
| **Hidden SSID Detection** | Brute-force ESSID with mdk3 | aircrack-ng suite, mdk3 | `mdk3 [iface] p -b 1 -c [ch] -t [BSSID]` |
| **MITM Attack** | De-auth + forged AP + traffic interception | aireplay-ng, airbase-ng, hostapd | De-auth client → forged AP → intercept |
| **ARP Poisoning** | ARP cache corruption | Ettercap | Sniff → Scan hosts → MITM → ARP poisoning |
| **Rogue AP** | Unauthorized AP deployment | MANA Toolkit, pocket/USB/software rogue APs | `bash start-nat-simple.sh` |
| **Evil Twin** | Fake AP imitating legitimate SSID | KARMA, hostapd-wpe, hostapd-mana | Broadcast same SSID; capture credentials |
| **WPA/WPA2 Cracking** | Handshake capture + dictionary/brute-force | Aircrack-ng suite, Fern Wifi Cracker, hashcat, Wifite | `airodump-ng → aireplay-ng deauth → aircrack-ng -w wordlist` |
| **WPA3 Cracking** | Dragonblood, side-channel, downgrade | hcxtools, hashcat, Dragonslayer, Dragonforce | `hashcat -m 22000 capture.hccapx wordlist` |
| **WPS Cracking** | PIN brute-force | Reaver, Wash | `wash -i mon0 → reaver -i wlan0mon -b [BSSID] -vv` |
| **RFID Cloning** | Clone RFID tags | iCopy-X, RFIDler, Flipper Zero, Boscloner Pro | Capture tag data → write to new chip |
| **Jamming** | DoS via signal interference | Wi-Fi jammers (PCB-4510, CPB-2920, etc.) | High-gain amplifier drowns out AP |

---

*End of Cheat Sheet — CEH Module 16: Hacking Wireless Networks*
