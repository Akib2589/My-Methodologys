# CEH Module 20 — Cryptography: Detailed Methodology Cheat Sheet

Source: Module 20_ Cryptography.pdf
Module: Cryptography (Module 20 of CEH v12/AI-enhanced edition)

---

## PART 1: CRYPTOGRAPHY CONCEPTS

### 1. Objectives of Cryptography
| Objective | Description |
|-----------|-------------|
| Confidentiality | Assurance that information is accessible only to those authorized to access it |
| Integrity | Trustworthiness of data/resources in terms of preventing improper and unauthorized changes |
| Authentication | Assurance that the communication, document, or data is genuine |
| Nonrepudiation | Guarantee that the sender cannot deny having sent the message and the recipient cannot deny having received it |

### 2. Cryptography Process
Plaintext (readable format) → encrypted via encryption algorithms (RSA, DES, AES) → ciphertext (unreadable format) → transmitted → decrypted back into readable plaintext at destination.

### 3. Types of Cryptography

#### 3.1 Symmetric Encryption (Secret-Key Cryptography)
- Sender and receiver possess the same encryption key
- Sender encrypts plaintext with key, sends ciphertext; receiver uses same key to decrypt
- Works well when communicating with only a few people
- Limitation: sender and receiver must share the key before sending messages; limited use on the Internet where parties have no prior contact
- Solution to key-management problem: asymmetric encryption

#### 3.2 Asymmetric Encryption (Public-Key Cryptography)
- Introduced to solve key-management problems
- Involves public key (publicly available) and private key (kept secret by sender)
- Key pair comprising public key available to anyone and private key held only by key owner
- Provides confidentiality, integrity, authentication, and nonrepudiation

**Message-Sending Sequence:**
1. Individual finds public key of intended recipient in a directory
2. Public key used to encrypt message, then sent to recipient
3. Receiver uses private key to decrypt message
- Only the holder of the private key can decrypt a message encrypted with the corresponding public key
- Sender must link public keys with usernames securely (to prevent interception by impostors); digital signatures used for authentication

### 4. Strengths and Weaknesses of Crypto Methods

| | Symmetric Encryption | Asymmetric Encryption |
|---|---|---|
| **Strengths** | Faster and easier to implement (same key for encrypt/decrypt); requires less processing power; can be implemented in ASIC; prevents widespread message compromise (different secret keys per party); key not bound to data (intercepted data cannot be decrypted without key) | Convenient (no key distribution needed to encrypt messages); enhanced security (private keys never shared/transmitted); provides non-repudiable digital signatures |
| **Weaknesses** | Lack of secure channel to exchange secret key; difficult to manage/securing too many shared keys; no assurance of origin/authenticity (same key used by both parties); vulnerable to dictionary and brute-force attacks | Slow processing, requires high processing power; widespread message security compromise if private key compromised; messages cannot be decrypted if private key lost; vulnerable to MITM and brute-force attacks |

### 5. Government Access to Keys (GAK)
- Statutory obligation to disclose cryptographic keys to government agencies
- Software companies give copies of keys (or enough of the key for cracking) to government
- Law enforcement uses keys to monitor suspicious communication and collect cybercrime evidence
- **Key escrow:** key exchange arrangement where essential cryptographic keys stored with a third party in escrow; third party (generally a government agency) may use keys under predefined circumstances (court warrant) to decipher digital evidence
- Concerns: single key used to protect other keys (revealing one key exposes others); agencies may not know confidentiality level of protected information; key owner liable for consequences of key revelation

---

## PART 2: CIPHERS

### 6. Cipher Types

#### 6.1 Classical Ciphers
Operate on letters of alphabet (A–Z); implemented by hand or simple mechanical devices; easily deciphered, generally unreliable.

**Types:**
| Type | Description | Examples |
|------|-------------|----------|
| Substitution cipher | Replaces units of plaintext with ciphertext per a regular system; units may be single letters, pairs, or combinations; recipient performs inverse substitution | Beale cipher, autokey cipher, Gronsfeld cipher, Hill cipher. Example: "HELLO WORLD" → "PSTER HGFST" (H=P, E=S, etc.) |
| Transposition cipher | Rearranges letters in plaintext per a regular system to produce ciphertext | Rail fence cipher, route cipher, Myszkowski transposition. Example: "CRYPTOGRAPHY" → "AOYCRGPTYRHP" |

#### 6.2 Modern Ciphers
Designed to withstand wide range of attacks; provide message secrecy, integrity, authentication. Calculated using one-way mathematical function capable of factoring large prime numbers.

**Based on type of key used:**
- Symmetric-key algorithms (private-key cryptography): same key for encryption and decryption
- Asymmetric-key algorithms (public-key cryptography): two different keys

**Based on type of input data:**
- **Block cipher:** deterministic algorithms operating on fixed-size block of bits with unvarying transformation specified by symmetric key; used for bulk data; padding employed when block size is less than cipher block size. Examples: DES, AES, IDEA
- **Stream cipher:** symmetric-key ciphers combining plaintext digits with key stream (pseudorandom cipher digit stream); key applied to each bit one at a time. Examples: RC4, SEAL

---

## PART 3: SYMMETRIC ENCRYPTION ALGORITHMS

### 7. Symmetric Algorithm Reference Table

| Algorithm | Cipher Type | Key Size (bits) | Block Size (bits) | Application Areas |
|-----------|-------------|-----------------|-------------------|-------------------|
| DES | Block | 56 | 64 | Legacy systems, early encryption standards |
| 3DES | Block | 112, 168 | 64 | Financial services, payment systems |
| AES | Block | 128, 192, 256 | 128 | Secure communications, storage encryption, government standards |
| RC4 | Stream | 40 to 2048 (variable) | - | Secure web traffic (HTTPS), Wi-Fi security (WEP/WPA), streaming encryption |
| RC5 | Block | 0 to 2040 (variable) | 32, 64, 128 | Cryptographic libraries, secure communication |
| RC6 | Block | 128, 192, 256 | 128 | Advanced encryption, AES competition finalist |
| Blowfish | Block | 32 to 448 (variable) | 64 | Replacement for DES, secure storage |
| Twofish | Block | 128, 192, 256 | 128 | File and disk encryption, open-source software |
| IDEA | Block | 128 | 64 | Secure email (PGP), data encryption |
| Threefish | Block | 256, 512, 1024 | 256, 512, 1024 | Disk encryption (Skein hash function) |
| Serpent | Block | 128, 192, 256 | 128 | High-security applications, AES competition finalist |
| Camellia | Block | 128, 192, 256 | 128 | Secure communications, Japanese encryption standard |
| TEA | Block | 128 | 64 | Lightweight encryption, embedded systems |
| CAST-128 | Block | 40 to 128 | 64 | Various software applications, secure communications |
| CAST-256 | Block | 128, 160, 192, 224, 256 | 128 | Advanced encryption, cryptographic libraries |
| ChaCha20 | Stream | 256 | - | Secure communications, modern encryption protocols |
| Salsa20 | Stream | 256 | - | Secure communications, cryptographic protocols |

### 8. Data Encryption Standard (DES)
- Symmetric cryptosystem using secret key for both encryption and decryption
- 64-bit secret key: 56 bits generated randomly, 8 bits for error detection
- Uses Data Encryption Algorithm (DEA): secret key block cipher with 56-bit key on 64-bit blocks
- Archetypal block cipher: fixed-length plaintext bits → ciphertext bit string of same length
- Implemented in hardware; single-user encryption (e.g., encrypted files on hard disk)
- 72 quadrillion+ possible encryption keys; random key per message
- Inherently weak vs. modern technology; organizations use 3DES until they can update to AES

### 9. Triple DES (3DES)
- Interim replacement for DES; performs DES three times with three different keys
- Key bundle: three DES keys K1, K2, K3 (each standard 56-bit DES key)
- Process: **DES encrypt with K1 → DES decrypt with K2 → DES encrypt with K3**
- **Key options:**
  - Option 1: All three keys independent and different (most secure)
  - Option 2: K1 and K3 identical
  - Option 3: All three keys identical (same as applying DES three times with same key; least secure)

### 10. Advanced Encryption Standard (AES)
- NIST specification for encryption of electronic data; used by US government for sensitive but unclassified material
- Symmetric-key algorithm: same key for encryption and decryption
- Iterated block cipher: repeats defined steps multiple times
- 128-bit block size; key sizes 128/192/256 bits (AES-128/AES-192/AES-256)
- Efficient in software and hardware; works at multiple network layers

**AES Pseudocode:**
```
Cipher (byte in [4*Nb], byte out [4*Nb], word w[Nb*(Nr+1)])
begin
   byte state[4, Nb]
   state = in
   AddRoundKey (state, w)
   for round = 1 step 1 to Nr-1
       SubBytes(state)
       ShiftRows(state)
       MixColumns(state)
       AddRoundKey(state, w+round*Nb)
   end for
   SubBytes(state)
   ShiftRows(state)
   AddRoundKey(state, w+Nr*Nb)
   out = state
end
```
- Initially copies cipher input into internal state, adds initial round key
- Transforms state by iterating round function (cycles vary with block size and key length)
- After rounding, copies final state into cipher output

### 11. RC4, RC5, RC6 Algorithms (RSA Security)

#### RC4
- Variable key-size symmetric-key stream cipher; byte-oriented operations; based on random permutation
- Period likely greater than 10^100; each output byte uses 8-16 system operations (fast in software)
- Used for traffic encryption (securing websites) and SSL protocol websites

#### RC5
- Fast symmetric-key block cipher by Ronald Rivest for RSA Data Security
- Parameterized: variable block size, variable key size, variable number of rounds
- Block sizes: 32, 64, or 128 bits; rounds: 0 to 255; key size: 0 to 2,040 bits
- Routines: key expansion, encryption, decryption
- Key expansion: secret key expanded to fill key table (size depends on number of rounds)
- Encryption operations: integer addition, bitwise XOR, variable rotation; data-dependent rotation makes it secure

#### RC6
- Symmetric-key block cipher derived from RC5; parameterized (variable block size, key size, rounds)
- Differentiators vs RC5: integer multiplication (increases diffusion, fewer rounds, increased speed); four 4-bit working registers instead of two 2-bit registers (AES block size is 128 bits)

### 12. Blowfish
- Symmetric block cipher designed to replace DES or IDEA
- Same secret key for encryption and decryption
- 64-bit block length; key ranges from 32 to 448 bits
- Used in password protection tools to e-commerce websites (securing payments)
- 16-round Feistel cipher on 64-bit blocks
- Key expansion: key (≤448 bits) separated into 4,168 bytes; P-array (18 32-bit subkeys) + four 32-bit S-boxes (256 entries each)
- **Key expansion steps:**
  1. Initialize P-array and S-boxes
  2. XOR P-array with key bits (P1 XOR first 32 bits of key, P2 XOR next 32 bits, etc.)
  3. Encrypt the all-zero string
  4. New output becomes P1 and P2
  5. Encrypt new P1 and P2 with modified subkeys
  6. New output becomes P3 and P4
  7. Repeat process 521 times to calculate new subkeys for P-array and four S-boxes
- Round function: splits 32-bit input into four 8-bit quarters → S-boxes → outputs added modulo 2^32 and XORed → final 32-bit output

### 13. Twofish
- US Government AES finalist (not chosen); designed by Bruce Schneier et al.
- 128-bit block cipher; single key for any length up to 256 bits; Feistel cipher
- Fast for CPU/hardware; flexible for network-based applications
- Performance trade-offs on encryption speed, hardware gate count, memory usage
- Optimizable based on key scheduling

### 14. Threefish
- Developed 2008; part of Skein algorithm; NIST SHA-3 contest entry
- Large tweakable symmetric-key block cipher; block and key sizes equal: 256, 512, 1024
- Only three operations: ARX (addition-rotation-XOR); simple coding; operations on 64-bit words
- Rounds: 256-bit → 72, 512-bit → 72, 1024-bit → 80 rounds
- No S-boxes (prevents cache timing attacks)

### 15. Serpent
- Symmetric-key block cipher; AES finalist; designed by Ross Anderson, Eli Biham, Lars Knudsen
- 128-bit block; key sizes 128/192/256 bits
- Integratable into software/hardware without restrictions
- 32 rounds of substitution/permutation on four 32-bit word blocks using 8-variable S-boxes (4-bit entry, 4-bit exit); S-boxes work in parallel 32 times
- Minimizes correlation between encoded images/plaintexts more than Twofish and Rijndael

### 16. TEA (Tiny Encryption Algorithm)
- Created by David Wheeler and Roger Needham (1994); simple, easy to implement
- Feistel cipher with 64 rounds (suggestion; can be fewer/more; rounds in pairs called cycles)
- 128-bit key on 64-bit block; constant = 2^32/golden ratio ("delta"); multiple of delta used each round
- 128-bit key split into four 32-bit subkeys: K[0], K[1], K[2], K[3]
- Uses addition/subtraction with mod 2^32 (instead of XOR)
- Block divided into R and L halves; R processed through round function:
  - Left shift R by 4; add to K[0]; add delta; shift right by 5; add to K[1]
  - Result XORed with L; L and R swapped for next round

### 17. CAST-128 (CAST5)
- Symmetric-key block cipher; classical 12- or 16-round Feistel network; 64-bit block size
- Key size 40-128 bits in 8-bit increments
- Components: large 8×32-bit S-boxes (S1-S4) based on bent functions, modular addition/subtraction, key-dependent rotation, XOR
- Uses masking key (Km1) and rotation key (Kr1)
- Round function: three alternating types (addition, subtraction, XOR) in different stages
- Default cipher in GPG and PGP

**CAST-256:** extension of CAST-128; 128-bit block size; key sizes 128-256 bits; uses zero-correlation cryptanalysis

### 18. GOST Block Cipher (Magma)
- Government Standard symmetric-key block cipher; 32-round Feistel network; 64-bit blocks; 256-bit key
- S-box can be kept secret (~354 bits of secret information)
- Round function: 32-bit subkey modulo 2^32 added, put through S-boxes, rotate left shift by 11 bits
- Key scheduling: 256-bit key broken into eight 32-bit subkeys; each used four times; key words used in order for first 24 rounds, reverse order for last 8 rounds
- **Kuznyechik:** latest GOST extension; uses 128-bit blocks

### 19. Camellia
- Symmetric-key block cipher; 18 rounds (128-bit keys) or 24 rounds (256-bit keys)
- Feistel cipher; 128-bit block size; key sizes 128/192/256 bits
- Four 8×8-bit S-boxes (affine transformations + logical operations); FL-function or inverse every six rounds
- Key whitening technique for increased security
- Part of TLS protocol; cannot be brute-forced with latest technology despite 128-bit key; security equivalent to AES/Rijndael

---

## PART 4: ASYMMETRIC ENCRYPTION ALGORITHMS

### 20. Asymmetric Algorithm Reference Table

| Algorithm | Key Size (bits) | Application Areas |
|-----------|-----------------|-------------------|
| RSA (Rivest–Shamir–Adleman) | Variable | Encryption, digital signatures, key exchange |
| DSA (Digital Signature Algorithm) | Variable | Digital signatures |
| Diffie-Hellman | Variable | Key exchange, secure communication |
| ECC (Elliptic Curve Cryptography) | 160-521 | Encryption, digital signatures, key exchange |
| ElGamal | Variable | Encryption, key exchange |

### 21. DSA (Digital Signature Algorithm)
- FIPS for digital signatures; proposed by NIST for Digital Signature Standard (DSS, FIPS 186)
- Generates/verifies digital signatures for sensitive/unclassified applications
- Creates 320-bit digital signature with 512-1024-bit security
- Digital signature: mathematical scheme for authentication of digital messages
- Computation uses DSA rules + parameters; verifies signatory identity and data integrity
- Main role of hash: provide integrity in document management

**DSA Processes:**
- **Signature Generation:** private key used to know who signed it
- **Signature Verification:** public key used to verify whether digital signature is genuine

**Benefits:** less forgery than written signatures; quick/easy business transactions; mitigates fake currency problems

**DSA Algorithm (Entity A):**
1. Select prime q: 2^159 < q < 2^160
2. Choose t (0 ≤ t ≤ 8); select prime p where 2^(511+64t) < p < 2^(512+64t), with q dividing (p-1)
3. Select generator α of unique cyclic group of order q in Z*p (choose g in Z*p, compute α = g^((p-1)/q) mod p until α ≠ 1)
4. Select random integer d: 1 ≤ d ≤ q-1
5. Compute y = α^d mod p
- A's public key = (p, q, α, y); A's private key = d

**To sign message m:**
1. Select random secret integer k: 0 < k < q
2. Compute r = (α^k mod p) mod q
3. Compute k^-1 mod q
4. Compute s = k^-1 {h(m) + dr} mod q (h = Secure Hash Algorithm)
5. A's signature for m = pair (r, s)

**To verify signature (r, s) on m (Entity B):**
1. Obtain A's authentic public key (p, q, α, y)
2. Verify 0 < r < q and 0 < s < q; reject if not
3. Compute w = s^-1 mod q and h(m)
4. Compute u1 = w*h(m) mod q and u2 = rw mod q
5. Compute v = (α^u1 * y^u2 mod p) mod q
6. Accept signature iff v = r

### 22. RSA (Rivest Shamir Adleman)
- Public-key cryptosystem by Ron Rivest, Adi Shamir, Leonard Adleman
- Uses modular arithmetic and elementary number theories with two large prime numbers
- De-facto encryption standard; built into OS by Microsoft, Apple, Sun, Novell; hardware-secured phones, Ethernet cards, smart cards

**RSA Works As:**
1. Two large primes (a, b); product c = ab (c = modulus)
2. Choose number e < c, relatively prime to (a-1)(b-1) (no common factor except 1)
3. Choose number f such that (ef - 1) divisible by (a-1)(b-1)
4. e and f = public and private exponents
5. Public key = (c, e); private key = (c, f)
- Difficult to obtain private key from public key; if c factored into a and b, private key can be deciphered
- Security depends on difficulty of factoring

**Practical Interchange (Digital Envelope):**
1. Sender encrypts message using randomly chosen DES symmetric key
2. Sender looks up recipient's public key; encrypts DES key using RSA
3. Sender transmits RSA digital envelope (DES-encrypted message + RSA-encrypted DES key) to recipient
4. Recipient decrypts DES key, then uses DES key to decrypt message
- Combines high speed of DES with key-management convenience of RSA

**RSA Signature Scheme:**
- First technique for digital signatures; deterministic; provides message recovery from signature
- John encrypts document M using his private key SA → signature Sjohn(M); sends M + Sjohn(M) to Alice; Alice decrypts using John's public key → verifies signature

**RSA Key Generation (Entity A):**
1. Generate two large distinct primes p and q (roughly same bit length)
2. Compute n = pq and φ = (p-1)(q-1)
3. Choose random integer e: 1 < e < φ, gcd(e, φ) = 1
4. Use extended Euclidean algorithm to compute unique d: 1 < d < φ, ed ≡ 1 (mod φ)
5. A's public key = (n, e); A's private key = d
- Destroy p and q after key generation

**Signature Generation (A signs message m):**
1. Compute m̃ = R(m), integer in range [0, n-1]
2. Compute s = m̃^d mod n
3. Signature = s

**Signature Verification (B verifies):**
1. Obtain A's authentic public key (n, e)
2. Compute m̃ = s^e mod n
3. Verify m̃ = mR; reject if not
4. Recover m = R^-1(m̃)

**RSA Example:**
```
P = 61  (first prime, destroy after computing E and D)
Q = 53  (second prime, destroy after computing E and D)
PQ = 3233  (modulus, public)
E = 17  (public exponent, public)
D = 2753  (private exponent, secret)
Public key = (E, PQ); Private key = D
encrypt(T) = (T^E) mod PQ = (T^17) mod 3233
decrypt(C) = (C^D) mod PQ = (C^2753) mod 3233
encrypt(123) = (123^17) mod 3233 = 855
decrypt(855) = (855^2753) mod 3233 = 123
```
- Powers of 855 mod 3233: 855^1=855, ^2=367, ^4=2136, ^8=733, ^16=611, ^32=1526, ^64=916, ^128=1709, ^256=1282, ^512=1160, ^1024=672, ^2048=2197
- 855^2753 = 855^(1+64+128+512+2048) mod 3233 = 123

### 23. Diffie-Hellman
- Cryptographic protocol allowing two parties to establish shared key over insecure channel
- Published by Whitfield Diffie and Martin Hellman (1976); independently developed earlier by Malcolm J. Williamson (British Intelligence, classified)
- **Parameters:** p (prime number), g (generator < p; for every n between 1 and p-1, exists power k of g such that n = g^k mod p)

**Algorithm (Alice and Bob):**
1. Alice generates random private value a; Bob generates random private value b (drawn from integers)
2. Derive public values: Alice's = g^a mod p; Bob's = g^b mod p
3. Exchange public values
4. Alice computes g^ab = (g^b)^a mod p; Bob computes g^ba = (g^a)^b mod p
5. g^ab = g^ba = k → shared secret key k
- Does not provide authentication; vulnerable to cryptographic attacks; basis of many authentication mechanisms (e.g., forward secrecy in TLS ephemeral modes)

### 24. Elliptic Curve Cryptography (ECC)
- Modern public-key cryptography to avoid larger keys; based on number theory and elliptic curves (algebraic structure); generates short, quick, robust keys
- RSA replacement; smaller key length → faster encryption

**Operational key sizes for similar security:**
| ECC Key Size | RSA Key Size |
|--------------|--------------|
| 160-223 | 1024 |
| 224-255 | 2048 |
| 256-383 | 3072 |
| 384-511 | 7680 |
| 512+ | 15360 |

- RSA 1024-bit ≈ ECC 160-223 bits; RSA 7680-bit ≈ ECC 384-511 bits

### 25. YAK Protocol
- Public-key-based Authenticated Key Exchange (AKE) protocol
- Authentication based on public key pairs; needs PKI to distribute authentic public keys
- Variant of two-pass HMQV using zero-knowledge proofs (ZKP) for proving knowledge of ephemeral secret keys
- Lacks joint key control and perfect forward secrecy

**YAK Implementation (Alice and Bob):**
1. Alice chooses random x ∈ [0, q-1], computes X = g^x, generates ZKP of x (KP{x}); sends X and KP{x} to Bob
2. Bob chooses random y ∈ [0, q-1], computes Y = g^y, generates ZKP of y (KP{y}); sends Y and KP{y} to Alice
3. Alice verifies KP{y}, computes session key k = H((Y·PKB)^x + a)
4. Bob verifies KP{x}, computes session key k = H((X·PKA)^y + b)
5. Both authenticate; obtain same session key k = H(g^(x+a)(y+b))

**Objectives:** private key security, full forward secrecy, session key security

---

## PART 5: MESSAGE DIGEST (ONE-WAY HASH) FUNCTIONS

### 26. Hash Function Concepts
- Calculates unique fixed-size bit string (message digest) of arbitrary information
- Distills file info into single fixed-length number (typically 128-256 bits)
- Changing one input bit → every output bit has 50% chance of changing
- Nearly impossible to find another file with same digest (computationally infeasible)
- One-way: nearly impossible to invert; resistant to attack; mostly unique; widely distributed
- Does not participate in encryption/decryption; enables digital signatures, MACs, derivation of encryption keys from passphrases
- Main role: provide integrity in document management; integral to digital signatures; faster than digital signature algorithms (sign hash value, smaller than document); hides document contents/source

**Widely used algorithms:** MD5, SHA

### 27. MD5 and MD6
- MD2, MD4, MD5, MD6: message digest algorithms for digital signatures (compress document before signing with private key)
- Variable length input; output always 128 bits
- MD2 supports 8-bit machines; MD4 and MD5 support 32-bit machines
- Pads message with extra bits to make bit count divisible by 512 (may include 64-bit binary message)
- MD4 collision attacks successful (full MD4 collision within a minute on typical PC); MD5 slightly more secure but slower than MD4; both not collision-resistant → use MD6, SHA-2, SHA-3
- MD5: arbitrary-length input → 128-bit (16-byte) fingerprint; used in digital signatures, file integrity checking, password storage
- MD6: Merkle-tree-like structure for parallel hash computation on long inputs; resistant to differential cryptanalysis

**MD5 Examples (minimally different messages → radically different digests):**
```
echo "There is CHF1500 in the blue bo" | md5sum
e41a323bdf20eadafd3f0e4f72055d36
echo "There is CHF1500 in the blue box" | md5sum
7a0da864a41fd0200ae0ae97afd3279d
echo "There is CHF1500 in the blue box." | md5sum
2db1ff7a70245309e9f2165c6c34999d
```

**Hash Calculators:**
| Tool | Source | Description |
|------|--------|-------------|
| MD5 Calculator | https://www.bullzip.com | Calculates MD5 hash of files (large files supported); progress counter; copy hash to clipboard; compare digests (= / < / > signs) |
| HashMyFiles | https://www.nirsoft.net | Calculates MD5 and SHA1 hashes of files; copy to clipboard or save as text/html/xml; context menu integration |
| MD6 Hash Generator | https://www.browserling.com | Online MD6 hash generation |
| All Hash Generator | https://www.browserling.com | Online multi-hash generation |
| md5 hash calculator | https://onlinehashtools.com | Online MD5 calculation |
| Message Digester | https://www.freeformatter.com | Online message digest |
| MD6 Hash Generator | https://www.atatus.com | Online MD6 hash generation |

### 28. SHA (Secure Hashing Algorithm)
- NIST developed; specified in SHS, published as FIPS PUB 180
- Cryptographically secure one-way hash; developed by Rivest; similar to MD5 family; slower than MD5 but larger digest (more secure against brute-force collision/inversion)
- Three generations: SHA-1, SHA-2, SHA-3

| Variant | Description |
|---------|-------------|
| SHA-0 | Original 160-bit hash (1993); withdrawn due to "significant flaw"; replaced by SHA-1 |
| SHA-1 | 160-bit hash; resembles MD5; 160-bit digest from message max length (2^64 - 1) bits; designed by NSA for DSA; used in PGP, TLS, SSH, SSL; not approved for cryptographic use since 2010 |
| SHA-2 | Family: SHA-256 (32-bit words), SHA-512 (64-bit words); truncated versions SHA-224, SHA-384 |
| SHA-3 | Sponge construction; message blocks XORed into initial state bits, then invertibly permuted; supports same lengths as SHA-2; different internal structure |

### 29. RIPEMD-160
- RACE Integrity Primitives Evaluation Message Digest; 160-bit hash by Hans Dobbertin, Antoon Bosselaers, Bart Preneel
- Versions: RIPEMD-128, RIPEMD-256, RIPEMD-320 (replace original RIPEMD with collision issue)
- RIPEMD-160: more secure; compression function = 80 stages (5 blocks × 16); repeats twice combining results via modulo 32 addition

### 30. HMAC (Hash-based Message Authentication Code)
- MAC using cryptographic key + cryptographic hash function
- Verifies data integrity and message authentication
- Embedded hash function (SHA-1 or MD5); strength depends on embedded hash, key size, hash output size
- Two stages: input key processed into inner key and outer key; stage 1: inner key + message → internal hash; stage 2: internal hash output + outer key → final HMAC code
- Executes underlying hash function twice → protection against length extension attacks
- Key/output size: 128 bits (MD5) or 160 bits (SHA-1)

### 31. GOST Hash Function
- Russian national standard GOST R 34.11-94
- Fixed-length output: 256 bits
- Input broken into 256-bit blocks; padding with zeros to 256 bits; remaining bits filled with 256-bit integer arithmetic sum of previously hashed blocks; 256-bit integer representing original message length produced

### 32. Multilayer Hashing
- Nested/recursive hashing: hash function applied multiple times to input or previous output
- Enhances security; harder to reverse engineer original input; brute-force more challenging

**Steps to Perform Multilayer Hashing Using CyberChef:**
1. Create sample file; open CyberChef (https://gchq.github.io/CyberChef)
2. Click "Open file as input" to upload sample file
3. Search for hashing algorithm in Operations panel (e.g., MD5); drag/drop into Recipe panel
4. Using MD5 hash value as input, select another algorithm (e.g., SHA1); drag/drop into Recipe panel
5. Select another algorithm using SHA1 output as input; perform hashing recursively

---

## PART 6: HARDWARE-BASED ENCRYPTION

### 33. Hardware Encryption Concepts
- Uses computer hardware to assist/replace software in encryption
- Cryptography workload transferred to hardware processors; system resources free for other functions
- Stores encryption keys in secured RAM or nonvolatile storage (flash memory)
- Reduced instruction sets (only authorized code executes); no third-party software (prevents malicious program execution)
- Rapid processing; tamper-resistant key storage; avoids unauthorized code

**Types:**
| Type | Description | Examples |
|------|-------------|----------|
| TPM | Trusted Platform Module; crypto-processor chip on motherboard; securely stores encryption keys; performs crypto operations; authenticates platform integrity; full disk encryption; password storage; software license protection | — |
| HSM | Hardware Security Module; external security device for crypto-processing; manages, generates, securely stores cryptographic keys; enhanced computation for symmetric keys >256 bits; network-connected via TCP/IP | Thales Luna Network HSM, nShield HSM, Utimaco HSM, Cryptosec Dekaton PCI |
| USB Encryption | Onboard encryption for USB storage; on-device credential system or software/hardware credentials from computer; protects against malware over USB; prevents data loss/leakage | Encrypted USB, Kingston Ironkey D300S, diskAshur Pro |
| Hard Drive Encryption | Data encrypted using wide range of encryption options; needs TPM or HSM (no on-device keyboard/fingerprint); installed as internal drive | Military-grade 256-bit AES Hardware Encryption, DiskCypher AES Sata Hard Drive Encryption |

---

## PART 7: QUANTUM AND OTHER ENCRYPTION TECHNIQUES

### 34. Quantum Cryptography
- Protects data against midway thefts (MITM attacks); based on quantum mechanics (quantum key distribution - QKD); uses photons instead of mathematics
- Data encrypted by sequence of photons with spinning trait traveling end-to-end
- Photons change shapes through filters: vertical, horizontal, forward slash, backslash
  - Horizontal (–): 0; Vertical (|): 1; Backslash (/): 1; Forward slash (\\): 0
- Attackers can eavesdrop but cannot manipulate data (photons through arbitrary filters)
- To breach: attacker must know exact photon shape; wrong transmission distorts photon polarization → receiver detects error (eavesdrop detection)

### 35. Other Encryption Techniques

#### Homomorphic Encryption
- Math operations performed on encrypted plaintext; data remains encrypted while being processed/manipulated
- Encryption/decryption performed by same key holder
- Sender encrypts confidential data, outsources to enterprise via cloud services for processing
- Comparison:
  - Private key: only keyholders generate/decrypt ciphertexts using similar keys
  - Public key: only public keyholder generates ciphertext; secret keyholder decrypts
  - Homomorphic: keyholder generates ciphertext; anyone can alter ciphertext; only keyholder decrypts
- Untrusted entity can manipulate data; anyone can perform math operations on ciphertext per sender's rules

#### Post-Quantum Cryptography
- Quantum-resistant/quantum-proof cryptography; mostly public-key based; protects against conventional and quantum computer attacks
- Works with communication protocols and OS networks; stand-alone replacement for vulnerable cryptosystems
- Provides secure wide-range communication, secret-key processing, public-key signatures/encryption for high-end activities (secure e-voting)
- Low-cost secure systems; preparedness for quantum computing age

#### Lightweight Cryptography
- Compact algorithm, quantum-safe, effective on low-powered devices
- Aimed at low-complexity applications: RFID tags, sensor-based apps, IoT applications
- Objective: less power/resources without compromising security

### 36. Cipher Modes of Operation

#### ECB (Electronic Code Book) Mode
- Straightforward encryption/decryption: plaintext, secret key, block cipher algorithm
- Plaintext divided into fixed-length blocks equal to secret key size
- First block + key → block cipher → first ciphertext block; repeated for all blocks
- Decryption same manner
- **Flaw:** identical plaintext blocks → identical ciphertext blocks; analysts can predict plaintext

#### CBC (Cipher Block Chaining) Mode
- Improvement over ECB; requires initialization vector (IV) and secret key
- Plaintext divided into blocks; first block XORed with IV → input to block cipher + key → first ciphertext block
- Cipher block XORed with next plaintext block; chain continues to last block
- Decryption: first ciphertext block + key → decryption; result XORed with IV → first plaintext block
- Subsequent: previous cipher block as input for XOR
- **Problem:** error in one ciphertext block propagates to subsequent blocks

#### CFB (Cipher Feedback) Mode
- Previously generated ciphertext used as feedback to encrypt next plaintext block
- IV stored in shift register; sent to encryption algorithm with secret key
- First S bits selected from result; XORed with plaintext block of size S → ciphertext block
- Next: previous cipher block into shift register; shifts S bits left; continues to end
- Decryption: same until XOR; first S bits XORed with first cipher block → first plaintext block
- Subsequent: previous cipher block as shift register input
- **Advantage:** cryptanalysis difficult due to data loss from shift registers

#### Counter Mode
- Block cipher mode using counter value in encryption/decryption
- Counter value + secret key → block cipher encryption; result XORed with plaintext block → ciphertext block
- Performed sequentially for all blocks
- Decryption: same counter values + secret keys; same encryption algorithm; result XORed with ciphertext → plaintext
- Eliminates error propagation (no previously generated ciphertext used); requires synchronized counter values on both sides

### 37. Modes of Authenticated Encryption
- AE modes provide integrity and confidentiality; MITM prevented (encryption/decryption only with shared key)
- Attacker can perform chosen ciphertext attack; AE schema rectifies this
- Ciphertext combined with MAC; choosing part of ciphertext impossible; improper ciphertexts rejected during decryption

| Mode | Description |
|------|-------------|
| Encrypt-then-MAC (EtM) | Plaintext encrypted first; MAC generated for ciphertext; MAC attached to ciphertext and transmitted; higher security than other AE approaches |
| Encrypt-and-MAC (E&M) | MAC generated for plaintext first; plaintext encrypted; ciphertext + MAC combined and transmitted |
| MAC-then-encrypt (MtE) | MAC generated for plaintext using hash function; MAC combined with plaintext; combination encrypted with secret key → ciphertext containing encrypted MAC |
| AEAD | Ensures integrity/authenticity of message containing encrypted and unencrypted data; additional data added to ciphertext; message header unencrypted (receiver verifies source); payload encrypted (confidentiality) |

---

## PART 8: CRYPTOGRAPHY TOOLS AND TOOLKITS

### 38. Cryptography Tools

| Tool | Source | Description |
|------|--------|-------------|
| BCTextEncoder | https://www.jetico.com | Encodes/decodes text data; compresses, encrypts, converts plaintext to text format (clipboard or text file); uses public key and password-based encryption; strong symmetric and public-key algorithms |
| CryptoForge | https://www.cryptoforge.com | Cryptography tool |
| AxCrypt | https://axcrypt.net | Cryptography tool |
| Microsoft Cryptography Tools | https://www.microsoft.com | Cryptography tools |
| Concealer | https://www.belightsoft.com | Cryptography tool |
| SensiGuard | https://www.sensiguard.com | Cryptography tool |
| Cypherix | https://www.cypherix.com | Cryptography tool |

### 39. Cryptography Toolkits

| Toolkit | Source | Description |
|---------|--------|-------------|
| OpenSSL | https://www.openssl.org | Open-source toolkit implementing SSL/TLS and crypto standards; command-line tool for crypto-library functions; creates/manages private/public keys, parameters; public-key crypto operations; X.509 certificates, CSRs, CRLs |
| wolfSSL | https://www.wolfssl.com | Cryptography toolkit |
| AES Crypto Toolkit | https://www.ni.com | Cryptography toolkit |
| Libsodium | https://github.com | Cryptography library |
| Crypto++ | https://cryptopp.com | Cryptography library |
| PyCryptodome | https://github.com | Cryptography library |

---

## PART 9: APPLICATIONS OF CRYPTOGRAPHY

### 40. Public Key Infrastructure (PKI)
- Security architecture for confidentiality over insecure Internet
- Hardware, software, people, policies, procedures to create, manage, distribute, use, store, revoke digital certificates
- Binds public keys with user identities via Certification Authority (CA)

**Components of PKI:**
| Component | Description |
|-----------|-------------|
| Certificate Management System | Generates, distributes, stores, verifies certificates |
| Digital Certificates | Establishes credentials of person in online transactions |
| Validation Authority (VA) | Stores certificates (with public keys) |
| Certification Authority (CA) | Issues and verifies digital certificates |
| End User | Requests, manages, uses certificates |
| Registration Authority (RA) | Acts as verifier for the CA |

**PKI Process Steps:**
1. Subject (user/company/system) applies for certificate to Registration Authority (RA)
2. RA verifies subject's identity; requests CA to issue public key certificate
3. CA issues public key certificate binding identity with public key; updated info sent to Validation Authority (VA)
4. User signs message digitally with private key; sends to client (public key certificate included so client can verify signature)
5. Client inquires with VA about validity of user's public key certificate
6. VA compares certificate with updated info from CA; determines valid/invalid

**PKI uses public-key cryptography:** CA generates public/private keys with same algorithm; private key held by subject; public key in public directory; others encrypt with subject's public key; subject decrypts with private key

### 41. Certification Authorities (CAs)
- Trusted entities issuing digital certificates; certify possession of public key by subject

| CA | Source | Description |
|----|--------|-------------|
| Comodo | https://www.comodoca.com | PKI digital certificates with strong SSL encryption (128/256-bit); Server-Gated Cryptography (SGC); Comodo Certificate Manager, Comodo EPKI Manager |
| IdenTrust | https://www.identrust.com | CA services for banks, corporates, governments, healthcare; digital signing/sealing; NIST SP 800-171 compliance; managed PKI hosting |
| DigiCert CertCentral | https://www.digicert.com | Consolidates issuing, installing, inspecting, remediating, renewing TLS/SSL certificates; high-volume issuance |
| GoDaddy | https://www.godaddy.com | SSL certificates per CA/Browser Forum guidelines; SHA-2 hash; 2048-bit encryption; unlimited servers |

### 42. Signed Certificate (CA) vs. Self-Signed Certificate

**Signed Certificate:**
- User gets digital certificate from trustworthy CA
- Certificate contains: holder name, serial number, expiration dates, copy of public key, CA's digital signature
- User signs document with private key; sends to receiver
- Receiver verifies certificate via Validation Authority (VA)

**Self-Signed Certificate:**
- User creates self-signed certificate using tools (Adobe Acrobat Reader, Java keytool, Apple's Keychain)
- Certificate contains: user name, public key, digital signature
- User signs document with self-signed certificate; sends to receiver
- Receiver verifies by enquiring with user

### 43. Digital Signature
- Uses asymmetric cryptography to simulate written signature security properties
- Cryptographic means of authentication
- Private key (signer only) creates signature; public key (widely known) verifies signature
- Hash function creates message fingerprint (much smaller than message, unique); if message changed, hash changes
- Verification: hash value of original message + encryption algorithm + public key → verify signature created with related private key and new hash matches original
- Signed email may be further encrypted for confidentiality

### 44. Secure Sockets Layer (SSL)
- Application layer protocol by Netscape for managing security of message transmission on Internet
- Secure authentication between client and server
- Requires reliable transport (TCP); uses RSA asymmetric encryption for data over SSL
- Any app-layer protocol (HTTP, FTP, telnet) forms transparent layer over SSL
- SSL acts as arbitrator between encryption algorithm and session key; verifies destination server before transmission/reception
- Encrypts complete application protocol data
- **Channel security properties:**
  - Private channel: messages encrypted after handshake defines secret key
  - Authenticated channel: server endpoint always encrypted; client optionally authenticated
  - Reliable channel: message transfer has integrity check
- Uses asymmetric + symmetric authentication; public-key verifies identities; then symmetric keys for rapid communication

**SSL Handshake Protocol Flow:**
1. Client sends hello message; server responds with hello (or fatal error); attributes: protocol version, session ID, cipher suite, compression method
2. Server sends certificate for authentication; may send server-key exchange; may ask client for certificate
3. Server sends "hello done"; handshake phase complete; waits for client response
4. If client receives certificate-request: sends certificate message or "no certificate" alert; server sends client key-exchange (depends on public-key algorithm); if client cert has signing ability, digitally signed certificate verifies message; client transmits it
5. Client transmits changed cipher-spec message; copies pending cipher spec into current; initiates completion under new algorithm/keys/secrets
6. Server replies with changed cipher-spec; transfers pending to current; initiates completion; handshake complete; server exchanges application-layer data

**Session Resumption:**
1. Client sends hello with session ID of session to resume
2. Server finds match; re-establishes session under specified session state with same session ID
3. Both exchange changed spec messages; proceed directly to finished messages
4. After re-establishment, exchange data at application layer
5. If session ID doesn't exist, server creates new session ID; full handshake carried out

### 45. Transport Layer Security (TLS)
- Establishes secure connection between client and server; privacy and integrity during transmission
- Symmetric key for bulk encryption; asymmetric key for authentication/key exchange; MACs for message integrity
- Uses RSA with 1024/2048 bits; reduces message tampering, forgery, interception
- Independent of application protocol; higher-level protocols lie on top transparently

**TLS Layers:**
1. **TLS Record Protocol:** layered protocol; secured connections with encryption (e.g., DES); secures app data using handshake-generated keys; verifies integrity/origin
   - Connection private: symmetric cryptography (DES); unique keys per connection depending on secret negotiated by another protocol (TLS Handshake)
   - Connection reliable: message integrity check using keyed MAC; secure hash functions (SHA, MD5) for MAC
   - Functions: fragments outgoing data/reassembles incoming; optionally compresses/decompresses; applies/verifies MAC; encrypts/decrypts; sends to TCP layer
2. **TLS Handshake Protocol:** client/server authenticate each other; select encryption algorithm and keys before app data exchange
   - Peer identity authenticated using asymmetric crypto (mostly required)
   - Shared secret negotiation secure; negotiation reliable
   - Operates on TLS Record Protocol; produces cryptographic parameters of session state

**TLS Handshake Steps:**
1. Client sends "Client hello" with random value + supported cipher suites
2. Server responds "Server hello" with random value
3. Server sends certificate for authentication; may request client certificate; sends "Server hello done"
4. Client sends its certificate if requested
5. Client generates random pre-master secret; encrypts with server's public key; sends encrypted pre-master secret
6. Server receives pre-master secret; client and server create master secret + session keys
7. Client sends "Change cipher spec" (will use new session keys); sends "Client finished"
8. Server switches record layer to symmetric encryption using session keys; sends "Server finished"
9. Client/server exchange application data; all messages encrypted using session key

### 46. Pretty Good Privacy (PGP)
- Protocol to encrypt/decrypt data with authentication and cryptographic privacy
- Data compression, digital signing, encryption/decryption of messages, emails, files, directories
- Enhances email privacy
- Algorithm: RSA for key transport, IDEA for bulk-message encryption; RSA for digital signatures; MD5 for message digests
- Hybrid cryptosystem: conventional (~1000x faster than public-key) + public-key (key distribution solution)

**PGP Uses:**
- Encrypt message/file prior to transmission (only recipient decrypts)
- Clear signing of plaintext (sender authenticity)
- Encrypt stored files (only encrypter decrypts)
- Delete files (not just remove from directory)
- Data compression for storage/transmission

**PGP Encryption:**
1. PGP compresses data (reduces patterns exploitable by cryptanalysis)
2. PGP creates random one-time secret key (e.g., GSkAQk49fPD2h)
3. PGP encrypts plaintext with random key → ciphertext
4. Random key encrypted with recipient's public key
5. Public-key-encrypted random key (e.g., Td7YuEkLg99Qd0) sent with ciphertext

**PGP Decryption:**
1. Reverse process
2. Recipient's PGP uses private key to recover temporary random key
3. PGP uses recovered random key to decrypt conventionally encrypted ciphertext

### 47. GNU Privacy Guard (GPG)
- Software replacement of PGP; free implementation of OpenPGP standard
- Hybrid encryption: symmetric + asymmetric; receiver's public key encrypts session key
- Supports S/MIME and SSH; latest version supports ECC (ECDSA, ECDH, EdDSA); supports Libgcrypt library

**GPG Uses:**
- Key management of private/public keys
- Create new private keys; export/import keys (ASCII-armored format)
- Push public key to key server; sign code with GPG key (public signature)
- Delete private key from local storage
- Encrypt/sign files using asymmetric keys (email/FTP)
- Decrypt/verify encrypted files using asymmetric keys
- Detaching signatures (signature file detached from message)
- Managing/building web of trust
- Auto-secure messages in messaging apps (Psi, Fire)

**GPG Encryption:**
1. GPG encrypts messages using asymmetric-key pairs
2. User sends raw file; GPG signs file using sender's private key (confirm content at signing time)
3. File encrypted using receiver's public key; only receiver's private key decrypts
4. Encrypted file stored locally, distributed to FTP servers, or emailed

**GPG Decryption:**
1. Reverse of GPG encryption
2. GPG searches for receiver's private key to decrypt file
3. Signature verification done automatically using sender's public key after decryption

### 48. Web of Trust (WOT)
- Trust model of PGP/OpenPGP/GnuPG; decentralizes key distribution among PGP users
- PKI: centralized CA signs certificates; WoT: everyone is a CA, signs for trusted entities
- Network chain; individuals validate each other's certificates via signatures; signatures verify key ownership at various trust levels

**Working of WOT:**
- Every PGP user has ring of public keys; introduces trusted users
- User encodes data with receiver's public key (decrypted only by receiver's private key)
- Every user digitally signs data with private keys; recipient validates against sender's public key → confirms authenticity
- Data received from valid user, unmodified; only intended user accesses (holds private key)

### 49. Email Encryption

#### S/MIME in Outlook
**Prerequisite:** signing certificate attached to keychain
1. File → Options → Trust Center → Trust Center Settings
2. Choose Email Security from left pane
3. In Encrypted email section, click Settings beside Default Setting
4. In Change Security Settings, under Certificates and Algorithms, choose S/MIME certificate for Signing certificate and Encryption certificate; click OK

#### Microsoft 365 Message Encryption (OME)
- Send encrypted email to any email address; receiver logs into Office 365 or uses one-time password
**Encrypt single message:**
1. Click File → Properties in email message body
2. In Properties window, click Security Settings button in Security section
3. In Security Properties, check "Encrypt message contents and attachments"; click OK

**Encrypt all outgoing messages:**
1. File → Options → Trust Center → Trust Center Settings
2. Choose Email Security from left pane
3. In Encrypted email section, check "Encrypt contents and attachments for all outgoing messages"; click OK

**Encrypt options per message:** Options menu → Encrypt → choose Encrypt-Only or Do Not Forward

#### Signing/Encrypting Email on Mac (Apple Mail)
**Sending:**
1. Access Apple Mail → File → New Message
2. Place cursor on From field; select account holding personal certificate in keychain from pop-up
3. Blue tick displayed → outgoing message can be digitally signed

**Receiving:**
- Signed tick icon → message digitally signed by legitimate sender; recipient accesses sender's digital certificate by clicking icon
- Warning message → original email data tampered with; authenticator identity cannot be identified
- Closed lock icon → message encrypted; recipient accesses email only with valid private key for decryption

#### OpenPGP / FlowCrypt (Gmail)
- OpenPGP = hybrid of PGP; deployed on Windows, macOS, Android, iOS, Linux, browser plugins; stronger security
- Browser extensions (FlowCrypt) configured with OpenPGP for secure email

**FlowCrypt Steps (Chrome/Firefox with OpenPGP):**
1. Open browser; enable OpenPGP; install/configure FlowCrypt extension
2. **Sender:** log into Gmail at mail.google.com using same browser
3. Select Secure Compose icon → New Secure Message compose mailbox
4. Enter recipient email in Add Recipient field (green = recipient also uses FlowCrypt)
5. Add Subject and Body (+ attachments)
6. Send by clicking Encrypt, Sign and Send
7. **Recipient:** access email by clicking received email; enter PGP keys for decryption (based on settings)

**Email Encryption Tools:**
| Tool | Source |
|------|--------|
| RMail | https://rmail.com |
| Mailvelope | https://mailvelope.com |
| Virtru | https://www.virtru.com |
| Webroot | https://www.webroot.com |
| Secure Email (S/MIME) Certificates | https://www.ssl.com |
| Proofpoint Email Protection | https://www.proofpoint.com |
| Paubox | https://www.paubox.com |

**RMail:** email security tool; open tracking, delivery proof, email encryption, electronic signatures, large file transfer; works with Outlook, Gmail; encrypts sensitive emails/attachments for security/legal compliance

---

## PART 10: DISK ENCRYPTION

### 50. Disk Encryption Concepts
- Encrypts every bit of data on disk/volume; prevents illegal access to data storage
- Protects confidentiality by converting data into unreadable code via software/hardware
- Protects data even when OS not active
- Disk-encryption software scrambles disk info into illegible code; readable only after decryption
- Useful for physically sending sensitive information; protects real-time exchange from compromise
- Attacker can access info only by decrypting message

### 51. Disk Encryption Tools

| Tool | Source | Description |
|------|--------|-------------|
| VeraCrypt | https://veracrypt.fr | On-the-fly-encrypted volume (data storage); data auto-encrypted before saving, decrypted after loading; no user intervention; entire filesystem encrypted (filenames, folder names, free space, metadata); files auto-decrypted in RAM while read/copied; auto-encrypted before written to disk |
| Rohos Disk Encryption | https://rohos.com | Hidden/encrypted partitions on computer, USB flash drive, cloud storage (Google Drive, OneDrive, Dropbox); NIST-approved AES-256; automatic encryption |
| BitLocker Drive Encryption | https://www.microsoft.com | Offline-data and OS protection; Windows volume encrypted; uses TPM microchip for enhanced protection and early boot-component integrity |

**Additional:** Symantec Encryption, SafeGuard Enterprise Encryption, GiliSoft Full Disk Encryption, Check Point Full Disk Encryption, DiskCryptor

### 52. Disk Encryption Tools for Linux

| Tool | Source | Description |
|------|--------|-------------|
| Cryptsetup | https://gitlab.com | Sets up disk encryption based on DMCrypt kernel module; plain dm-crypt, LUKS volumes, loop-AES, TrueCrypt (VeraCrypt extension), BitLocker formats |
| Cryptmount | https://cryptmount.sourceforge.net | Disk encryption tool |
| Tomb | https://dyne.org | Disk encryption tool |
| CryFS | https://www.cryfs.org | Disk encryption tool |
| GnuPG | https://www.gnupg.org | Disk encryption tool |
| Harmony Endpoint | https://www.checkpoint.com | Disk encryption tool |

### 53. Disk Encryption Tools for macOS

| Tool | Source |
|------|--------|
| FileVault | https://support.apple.com |
| VeraCrypt | https://www.veracrypt.fr |
| BestCrypt Volume Encryption | https://www.jetico.com |
| Dell Full Disk Encryption | https://www.dell.com |
| Comodo Disk Encryption | https://www.comodo.com |
| GravityZone Full Disk Encryption | https://www.bitdefender.com |

**FileVault:** XTS-AES-128 with 256-bit key; macOS Lion or higher; encryption auto-initiated in background; files encrypted as soon as created (stored on startup disk)

---

## PART 11: BLOCKCHAIN

### 54. Blockchain Concepts
- Distributed ledger technology (DLT); records/stores transaction history securely as blocks
- Data resistant to unwanted modification; account transparency via cryptographic techniques
- Multiple transactions → multiple blocks → cryptographically linked → blockchain
- Ledgers shared in network; members authenticate blocks using hash values; hashes validated by crypto miners using complex algorithms; blocks approved to join blockchain
- Implemented using hash functions (mostly SHA-256) and asymmetric key algorithms
- **Proof of work:** block validation process; miners compensated
- **Crypto mining:** adding blocks to blockchain after proof of work

**Block elements:** data (transaction details), hash, hash of previous block
- New block → new hash → shared with next block
- First block = genesis (0s)
- Block verifies previous block's hash → allowed to join blockchain
- If block tampered, next block invalidates it (hash mismatch)
- Attackers can generate valid hashes for each block; proof of work mitigates risk

### 55. Blockchain Variants

| Variant | Description | Examples | Key Aspects |
|---------|-------------|----------|-------------|
| Public ledger/blockchain | No central authority; decentralized, permission-less; anyone can join/create/share blocks; validated data secure from modification | Bitcoin, Ethereum | Everyone can participate in validation; block cannot be modified after creation; suitable for B2C services; sectors: education, healthcare |
| Private ledger/blockchain | Supervisor/central authority decides who joins; only transaction members know corresponding ledgers | Hyperledger, Ripple (XRP) | Admin provides access levels; orgs add/delete participants on demand; suitable for B2B; sectors: defense, banking |
| Federated/consortium blockchain | Partially decentralized; group of orgs (not single entity) create/manage separate networks; control given to predetermined/trusted nodes; mostly government/central banks; fast and scalable | EWF (Energy), R3 (banks) | — |
| Hybrid blockchain | Combination of private and public; selected records publicly accessible; remaining data confidential in private network; orgs select which data to make public | IBM Food Trust | — |

---

## PART 12: CRYPTANALYSIS AND CRYPTOGRAPHY ATTACKS

### 56. Cryptanalysis Methods

| Method | Description |
|--------|-------------|
| Linear Cryptanalysis | Finds linear approximations to action of cipher (particularly block ciphers); invented by Mitsuru Matsui; known plaintext attack using linear approximation to describe block cipher behavior; with sufficient plaintext-ciphertext pairs, key bits obtained; DES 56-bit brute force = 2^56 attempts; linear cryptanalysis requires ~2^43 known plaintexts; linear equation: P1 ⊕ P3 ⊕ C1 = K2; Matsui's Algorithm 2 applied using known pairs; count T (times approximation holds); partial key with greatest absolute difference from half pairs = most likely key bits |
| Differential Cryptanalysis | Applicable to symmetric-key algorithms; invented by Eli Biham and Adi Shamir; examines input differences and output differences; originally chosen plaintext; also works with known plaintext/ciphertext |
| Integral Cryptanalysis | Described by Lars Knudsen; useful against block ciphers based on substitution-permutation networks; extension of differential cryptanalysis; holds b-k bits constant, runs other k bits through all 2^k possibilities; k=1 = differential; k>1 = new technique |
| Quantum Cryptanalysis | Cracking crypto algorithms using quantum computer; Shor's quantum factoring algorithm on RSA/ECDH (factors large numbers in polynomial time); Grover's quantum search for brute-force key search on AES/SHA; requires significant time and quantum resources |

**Quantum Cryptanalysis Resources:**
- Circuit Width: qubits required per time step
- Circuit Depth: time steps required for a circuit
- Number of Gates: quantum gates in circuit
- Number of T-Gates: T-gates in circuit
- T-Depth: time steps for T-gate
- MAXDEPTH: maximum circuit depth (e.g., 2^40, 2^64, 2^96)

### 57. Cryptography Attacks

| Attack | Description |
|--------|-------------|
| Ciphertext-only Attack | Attacker has access only to collection of ciphertexts; less effective but more likely; most difficult; success if plaintexts/key deduced; any info about plaintext = success; analyze ciphertexts for patterns |
| Adaptive Chosen-plaintext Attack | Attacker has complete access to plaintext including encryption; can modify message via interactive queries; chooses subsequent plaintext blocks based on previous encryption queries; needs interaction with encryption device |
| Chosen-plaintext Attack | Attacker obtains ciphertexts for plaintexts of own choosing; derives key; decrypts other messages; knows plaintext + ciphertext → insights into key |
| Related-Key Attack | Similar to chosen plaintext; attacker obtains ciphertexts encrypted under two different closely-related keys (e.g., wireless keys derived from previous keys); likely partial break |
| Dictionary Attack | Attacker constructs dictionary of plaintext + ciphertext analyzed over time; uses dictionary to find plaintext for obtained ciphertext; used to decrypt keys, passwords, passphrases, ciphertext |
| Known-plaintext Attack | Attacker has some plaintext blocks + corresponding ciphertext + algorithm; deduces key to decipher other messages; works on block ciphers; example of linear cryptanalysis; plaintext generated via intelligent guesses/logic |
| Chosen-ciphertext Attack | Attacker obtains plaintexts for arbitrary ciphertexts of own choosing; recovers encryption key; needs access to communication channel |
| **Variants:** Lunchtime/Midnight Attack (limited system access or few plaintext-ciphertext pairs); Adaptive Chosen-ciphertext Attack (selects series of ciphertexts, observes resulting plaintext blocks) |
| Rubber Hose Attack | Extracts cryptographic secrets (passwords to encrypted files) from person by coercion/torture |
| Chosen-key Attack | Breaks ciphertext and larger dependent system; breaks n-bit key cipher into 2^(n/2) operations; gains system control, accesses confidential data, performs further attacks |
| Timing Attack | Measures exact execution times of modular exponentiation; breaks ciphertext by analyzing time taken for encryption/decryption with various inputs; varies based on input |
| Man-in-the-Middle Attack | Against cryptographic protocol; attacker intercepts client-server communication and negotiates crypto parameters; decrypts encrypted content, obtains passwords; injects commands modifying data in transit; usually on public-key cryptosystems requiring key exchange |

### 58. Code Breaking Methodologies

| Method | Description |
|--------|-------------|
| Brute Force | Exhaustive search; tries every possible character combination to determine key; efficiency depends on hardware (faster processors = more keys/second); successful brute-force on DES rendered it obsolete |
| Frequency Analysis | Study of letter/group frequency in ciphertext; examines symbol occurrence; e.g., "e" common in English; if "k" common in ciphertext, k≈e; encrypted source code vulnerable (#define, struct, else, return repeated); sophisticated cryptosystems required |
| Trickery and Deceit | Social engineering to extract crypto keys; e.g., trick/bribe someone to encrypt known message; intercept → easily decrypt using standard cryptanalysis |
| One-Time Pad | Non-repeating set of letters/numbers chosen randomly; written on sheets, pasted into pad; sender encrypts one plaintext char per key letter; receiver decrypts each ciphertext char with identical pad; page torn off and discarded after use (one-time pad) |
| **Drawback:** key length = message length; impossible to encrypt/send large messages; assumed unbreakable even with infinite resources |

### 59. Brute-Force Attack
- Cryptographic systems have no practical weaknesses but not impossible to crack
- Key specifies transformation of plaintext ↔ ciphertext
- Guess/find key → decrypt messages
- Try all possible keys until correct one found = brute-force attack
- Massive processing power; resource-intensive and time-intensive
- Average time depends on key length; short key = less time; long key = more time
- Successful iff attacker has enough time
- **Difficulty factors:** key length; number of possible values per key component; time per attempt; lockout after failed attempts

**Estimate time for successful brute-force attack:**
| Power/Cost | 40 bits (5 char) | 56 bits (7 char) | 64 bits (8 char) | 128 bits (16 char) |
|------------|------------------|------------------|------------------|-------------------|
| $2K (1 PC, individual) | 1.4 min | 73 days | 50 years | 10^20 years |
| $100K (company) | 2 sec | 35 hours | 1 year | 10^19 years |
| $1M (huge org/state) | 0.2 sec | 3.5 hours | 37 days | 10^18 years |
- AES 128-bit: ~149 trillion years (if DES 56-bit = 1 second)
- Double the time for every additional bit of key length (number of keys doubles per bit)

### 60. Birthday Attack
- Class of brute-force attacks against cryptographic hashes; based on birthday paradox
- **Birthday Paradox:** probability two people in group of 23 share birthday > 0.5 (365 days; only 23 needed for 50% chance)
- Computation: 365/365 × 364/365 × 363/365 ... × 342/365 ≈ 0.49 (49% no match); 51% chance two share birthday
- **Birthday attack idea:** find collision for a given hash
- MD5 128-bit output: 2^128 hashes to guarantee collision (3.4028e+38)
- From birthday paradox: 1.174 × √2^128 = 2^64 ≈ 21,656,477,542,535,013,597 hashes needed (still large, but orders of magnitude smaller)

### 61. Brute-Forcing VeraCrypt Encryption
- Attackers attempt to decrypt encrypted data
- Use `dd` command to extract hash value from encrypted container; hashcat or John the Ripper to brute-force password

**Steps to Brute-force VeraCrypt Using hashcat:**

**Step 1: Extract VeraCrypt Hash**
```
dd.exe if=[path_to_container] of=[path_to_hashfile.tc] bs=512 count=1
```
- Extracts first 512 bytes of hash from encrypted container; saves to .tc file

**Step 2: Crack the Hash using hashcat**

*For 4-digit numeric password:*
```
hashcat.exe -a 3 -w 1 -m 13721 [path_to_hashfile.tc] ?d?d?d?d
```
- `-a`: brute-force attack mode
- `-w`: workload profile (low to high: 1-4)
- `-m`: decryption mode
- `13721`: decryption code
- `?d?d?d?d`: masks (each ?d = numeric value 0-9)

*With wordlist:*
```
hashcat.exe -w 1 -m 13721 hash.tc wordlist.txt
```

### 62. Meet-in-the-Middle Attack on Digital Signature Schemes
- Best attack for algorithms using multiple keys; reduces brute-force permutations
- Space-time trade-off; type of birthday attack; consumes less time than exhaustive attack
- Encrypts from one end, decrypts from other, meets "in the middle"
- Attacker has known plaintext + respective encrypted text; performed for forging messages using multiple encryption schemes

**Example (double-DES):**
Plaintext "John" → double-DES encrypted "AvBr"; recover key1 and key2:
1. Attacker brute-forces key1 using all 2^56 single DES keys to encrypt plaintext "John"; saves each key + intermediate ciphertext in table
2. Attacker brute-forces key2 and decrypts "AvBr" up to 2^56 times
3. Successful when second brute-force gives same result as intermediate ciphertext in table
4. Match found → both keys determined; attack complete
- At most 2^56 or maximum 2^57 total operations (vs full double-DES)

### 63. Side-Channel Attack
- Physical attack on cryptographic device/cryptosystem to gain sensitive information
- Crypto on hardware/software running on physical devices (semiconductors) interacting with environmental factors

| Channel | Description |
|---------|-------------|
| Power Consumption | Reveals operations/parameters; hardware only; **Simple Power Analysis (SPA)**: instruction at time + input/output values; **Differential Power Analysis (DPA)**: no algorithm detail knowledge needed; statistical methods |
| Electromagnetic Field | Components generate EM radiation; measuring EM variations over chip surface → correlation to computation/data → deduce valuable info |
| Light Emission | CRT diffuse reflection of wall sufficient to reconstruct signal (Kuhn); optical radiation from LED status indicators reveals data being processed (Loughry & Umphress) |
| Timing and Delay | Computations lack time consistency (performance optimizations); variations in time infer secret information; attacker analyzes time taken per message |
| Sound | Acoustic attacks; sound from keyboards, CPU, memory |

- Attacker monitors channels → side-channel information
- Different from traditional/theoretical attacks (brute-force); depends on implementation, not algorithm

**Mitigation Techniques (for reference, not countermeasures section):** DPA-proof protocols, fixed-time algorithms, masking/blinding with random nonces, differential matching, pre-charge registers/busses, amplitude/temporal noise, security analysis software, power-line conditioning/filtering, signal-attenuating displays, blinding techniques, hardware/software isolation, tamper-resistant enclosures/shielded cables/secure elements, real-time monitoring, NIST/ISO/IEC standards, constant-time implementations, HSMs/secure enclaves/PUFs, multi-threading, randomization algorithms, cache partitioning/locking, error detection/correction

**Side-Channel Attack Scenario:**
- Encrypted data decrypted/displayed as plaintext inside trusted zone
- At decryption time, physical factors (timing, power dissipation) acting on computer components recorded by attacker
- Attacker analyzes info → useful for cryptanalysis

### 64. Hash Collision Attack
- Finding two different input messages with same hash output: hash(a1) = hash(a2)
- Algorithm randomly selects messages; attackers no role in content
- Exploits digital signature: forge victim's digital signature of message a1 on message a2
- SHA-1 widely used for digital signatures; converts input to constant-length unstructured strings (fingerprint)
- Attacker identifies similar hashed output → forges victim's signature
- Once collision detected, more collisions found by concatenating data to matching messages

### 65. DUHK Attack (Don't Use Hard-Coded Keys)
- Vulnerability allowing attackers to obtain encryption keys securing VPNs and web sessions
- Affects hardware/software using ANSI X9.31 Random Number Generator (RNG)
- PRNGs generate random bit sequences based on seed (initial secret value) and current state
- PRNG generates cryptographic keys for secure VPN channels
- **Key issues:** seed key hardcoded into implementation; attacker combines ANSI X9.31 with hard-coded seed key to decrypt encrypted data sent/received by device
- MITM attackers use DUHK to learn seed value, observe session, obtain current state; identify encryption keys; steal confidential data (business data, credentials, credit card details)

### 66. DROWN Attack (Decrypting RSA with Obsolete and Weakened eNcryption)
- Grave vulnerability affecting HTTPS and services depending on SSL/TLS
- Cross-protocol weakness; communicates with servers supporting recent SSLv3/TLS; new form of cross-protocol Bleichenbacher padding oracle attack
- **Server critically vulnerable if:**
  - Server permits SSLv2 connection (misconfiguration or incorrect defaults)
  - Same private key certificate used on different server allowing SSLv2 (TLS server also vulnerable; SSLv2 server leaks key info)
- DROWN attack decrypts latest TLS connection between victim client and server via malicious SSLv2 probes using same private key
- Attacker forces victim client/server to use RSA key exchange; disrupts connections among latest browsers/servers favoring PFS (DHE, ECDH)
- Performed as online MITM attack; breaking encrypted keys, sniffing/stealing passwords/bank details, accessing personal emails; masquerade as secure website; seize/change website contents

### 67. Rainbow Table Attack
- Reverses cryptographic hash functions using rainbow table
- Time-memory trade-off technique; less time-consuming than others
- Uses pre-calculated information stored in memory
- Attacker creates table of all possible passwords + hash values (rainbow table) in advance
- Contains word lists (dictionary files, brute-force lists) + hash values
- Lookup table for recovering plaintext password from ciphertext
- Attacker computes hash for possible passwords; compares with pre-computed table; match → password cracked
- Easy to recover passwords by comparing captured hashes with pre-computed tables

### 68. Related-Key Attack (WEP Example)
- Exploits mathematical relationship between keys in cipher; gains access to encryption/decryption functions
- Motive: find related private/secret keys
- Attacker monitors cipher operation (keys initially unknown); captures relation between keys after examination
- **WEP/RC4 example:** each AP and user interface uses same key; WEP encryption = stream cipher RC4; same keys should not repeat in stream cipher; WEP integrates 24-bit IV in every packet; RC4 key for packet = IV associated with WEP key
- WEP keys changed manually (rarely done); attacker notices keys often same
- Birthday paradox: every 4096 packets, two parties share same IV → same RC4 key
- Attacker leverages weak RC4 keys → WEP key recovery

### 69. Padding Oracle Attack (Vaudenay Attack)
- Attackers exploit padding validation of encrypted message to decipher ciphertext
- Performed on block cipher algorithms (mainly CBC mode)
- Messages padded with random bits so last block = required size
- Padding oracle verifies if message correctly padded
- Server (oracle) reveals whether padding correctly done; info allows attackers to decrypt/optionally encrypt messages using server's key without access to encryption key
- **Example (CBC decryption):** server decrypts ciphertext blocks, verifies padding, removes padding, returns original message; if unable to decrypt due to padding error, returns "Decryption failure: Invalid Padding" instead of generic "Decryption failed" → attacker exploits server as padding oracle to decipher encrypted messages

### 70. Attacks on Blockchain

#### 51% Attack (Majority Attack)
- Attacker gains control of >50% computational power (hash rate) or stacking power
- Allows double-spending, DoS, transaction reversals, malicious activities
- Targets less-secure/smaller blockchain networks (majority control easier)

**Steps:**
1. Attacker obtains control of 51%+ total mining power (rent additional mining power, purchase hardware, persuade miners to join attacker's pool)
2. Attacker isolates mining pool from network; continues mining on private blockchain (hidden from main network)
3. Attacker extends private blockchain by adding more blocks
4. Once private chain longer than public chain, attacker releases it to main network
5. Main network recognizes longer chain as valid; invalidates transactions in shorter public chain; attacker maintains control over all transactions

#### Finney Attack
- Attacker leverages time delays between broadcasting and confirmation of transactions; reverses transactions before confirmation
- Targets merchants accepting crypto payments without multiple confirmations
- Double-spends cryptocurrency; obtains goods/services free while retaining coins

**Steps:**
1. Attacker premines block with transaction sending coins to themselves/controlled address; does not broadcast immediately
2. Attacker initiates transaction with victim for goods/services; sends same coins used in pre-mined block
3. Immediately after victim accepts transaction, attacker broadcasts predetermined block to network
4. Nodes validate predetermined block and transactions; block contains same coins sent to attacker's address → conflicts with victim's transaction
5. If pre-mined block accepted before victim's transaction confirmed, attacker's transaction valid → victim's transaction reversed; attacker retains goods/services and coins

#### Eclipse Attack
- Attacker isolates target node from rest of network by surrounding with malicious nodes; controls node's view of blockchain
- Targets nodes accepting incoming connections
- Isolation allows manipulation of target's network perception; disrupt transaction processing, split mining power, facilitate double-spending

**Steps:**
1. Attacker fills target node's peer tables with own IP addresses → target connects only to attacker nodes
2. Attacker forces target node to restart (typically via DoS attack)
3. During restart, node disconnects from all legitimate nodes
4. After restart, targeted node checks peer tables for new connections; unknowingly connects to attacker nodes
5. Target node isolated from legitimate participants; inbound/outbound connections redirected to attacker nodes

#### Race Attack
- Double-spending attack exploiting delay in transaction confirmation
- Similar to Finney attack but no pre-mining required
- Relies on broadcasting transactions quickly + network latency
- Mempool contains unconfirmed transactions → manipulated by broadcasting multiple conflicting transactions quickly
- Targets victims accepting zero-confirmation transactions

**Steps:**
1. Attacker creates two transactions using same coin: Transaction A (for victim), Transaction B (for attacker's own address)
2. Attacker broadcasts Transaction A to victim and network → victim sees it
3. Victim accepts transaction, provides goods/services based on zero-confirmation
4. Immediately, attacker broadcasts Transaction B to network (hopes B confirmed before A)
5. Both transactions race for confirmation; both use same inputs → only one included in blockchain
6. If Transaction B confirmed first, Transaction A invalidated → attacker retains goods/services and cryptocurrencies

#### DeFi Sandwich Attack
- Blockchain attack targeting DEXs and AMMs to manipulate market dynamics
- Attacker exploits time delay and order execution in DEXs to manipulate token price
- Targets tokens with significantly larger transactions
- Victims buy at inflated prices or sell at deflated prices → financial losses

**Steps:**
1. Attacker searches mempool; finds large pending transaction likely to raise token's market price
2. Attacker places buy order for same token immediately before victim's transaction (increases price)
3. Victim's transaction executed; buys token at inflated price caused by attacker's front-running buy
4. Immediately after victim's transaction, attacker places sell order for same token (exploits price increase from victim's buy)
5. Attacker profits: bought at lower price before victim, sold at higher price

---

## PART 13: QUANTUM COMPUTING RISKS AND ATTACKS

### 71. Quantum Computing Risks

| Risk | Description |
|------|-------------|
| Breaking Classical Cryptographic Systems | Shor's algorithm factors large numbers, solves discrete logarithms; Grover's reduces effective key strength; threatens RSA, DSA, ECC; PKIs and digital signatures vulnerable |
| Cryptographic Transition Challenges | Quantum-resistant algorithm deployment is complex/time-consuming; vulnerability persists during transition → security breaches |
| Data Harvesting for Future Decryption | Adversaries collect/archive sensitive data encrypted with current methods; decrypt later with quantum computers; jeopardizes long-term confidentiality (govt comms, financial records, personal data) |
| Decrypting Secure Communications | SSL/TLS and VPNs depend on public-key crypto; vulnerable to quantum attacks |
| Threat of Quantum-Driven Exploits | New algorithms/techniques to undermine security; advanced side-channel attacks, new cryptographic methods |
| Threat of Quantum-enhanced Eavesdropping | Quantum sensors intercept encrypted communication with precision; capture/analyze data over secure channels |
| Undermining Blockchain Security | Derive private keys from public keys; break cryptographic hashes/digital signatures; alter blockchain records; double-spending |
| Threat to Secure Authentication Systems | Break public-key crypto underlying authentication; MFA and secure access protocols at risk |
| Risks of Quantum Malware | Predict/reconstruct keys; bypass undetected encryption; decrypt intercepted communications in real-time; exfiltrate sensitive data |

### 72. Quantum Computing Attacks

| Attack | Description |
|--------|-------------|
| Quantum Cryptanalysis Attack | Quantum techniques compromise systems resistant to classical attacks; Shor's/Grover's break encryption; forge digital signatures |
| Quantum Side-Channel Attack | Exploits info leakage from physical implementation of quantum crypto systems; analyzes quantum noise, error rates, timing, power, EM emissions; infer keys |
| Classical-to-Quantum Transition Attack | Exploits vulnerabilities during transition to quantum-resistant systems; hybrid systems may have weaknesses/interop issues |
| Harvest-Now, Decrypt-Later Attack | Intercept/store encrypted data today; decrypt later when quantum computers defeat current algorithms |
| Quantum Trojan Horse Attack | Embed malicious quantum devices/components in quantum crypto system; covertly gather/transmit sensitive info; bypass security without breaking algorithms |
| Quantum Supply Chain Attack | Tamper with quantum hardware/software/firmware before deployment; introduce vulnerabilities/backdoors; malicious quantum circuits/states |
| Quantum-Computer Sabotage Attack | Physical/cyber actions to disrupt/destroy quantum computer operations; physically damage hardware |
| Fault-Injection Attack on Quantum Hardware | Embed errors/faults into quantum system; manipulate environmental conditions (temperature, EM fields) or hardware design vulnerabilities; alter quantum states/computations |
| Quantum Denial-of-Service (DoS) Attack | Flood quantum computer/network with requests; overload processing; exploit algorithm/hardware vulnerabilities; render system inaccessible or degrade performance |
| Quantum Data Eavesdropping | Intercept/analyze quantum data transmission; exploit QKD vulnerabilities; measure transmitted quantum states to reconstruct data/keys |
| Quantum Bit-Flipping Attack | Change qubit states (0→1 or 1→0); incorrect computation results; corrupt information |
| Quantum Error Correction Mechanism Exploitation | Exploit error-correction protocol vulnerabilities; introduce undetected errors via tailored error patterns; computational failures |
| Quantum Replay Attack | Intercept/retransmit quantum communication signals; trick receiver into accepting as legitimate; capture QKD transmissions and replay them |

---

## PART 14: CRYPTANALYSIS TOOLS

### 73. Cryptanalysis Tools

| Tool | Source | Description |
|------|--------|-------------|
| CrypTool | https://www.cryptool.org | Range of software tools/resources for cryptanalysis using various techniques; projects: CT1, CT2, JCT, CTO |
| CrypTool 1 (CT1) | — | Written in C++; Windows program; supports classical/modern algorithms (encryption/decryption, key generation, passwords, authentication, protocols); cryptanalysis of Vigenère, RSA, AES, etc. |
| CrypTool 2 (CT2) | — | Visual programming GUI; execution of cascades of cryptographic procedures; Windows OS |
| JCrypTool (JCT) | — | Comprehensive crypto experimentation on Linux, macOS, Windows; develop/extend platform with crypto plug-ins |
| CrypTool-Online (CTO) | — | Runs in browser; variety of encryption methods and analysis tools |
| RsaCtfTool | https://github.com | RSA CTF tool |
| Msieve | https://sourceforge.net | Cryptanalysis tool |
| Cryptol | http://cryptol.net | Cryptanalysis tool |
| CryptoSMT | https://github.com | Cryptanalysis tool |
| MTP | https://github.com | Cryptanalysis tool |

### 74. Online MD5 Decryption Tools

| Tool | Source |
|------|--------|
| MD5 Decrypter | https://www.dcode.fr |
| MD5 Decrypt | https://iotools.cloud/tool |
| Md5 Encrypt & Decrypt | https://md5decrypt.net |
| MD5Hashing.net | https://md5hashing.net |
| MD5 Encrypt/Decrypt | https://10015.io |
| MD5 Decryption | https://www.md5online.org |
| MD5Decrypter.com | https://www.md5decrypter.com |
| Online Hash Crack | https://www.onlinehashcrack.com |
| Md5.My-Addr.com | https://md5.my-addr.com |
| Cmd5 | https://www.cmd5.org |
| Hashes | https://hashes.com |
| Online MD5 Hashed Validator | https://www.javainuse.com |
| MD5 Hash Decode | https://md5.web-max.ca |
| MD5 Decrypt | https://allinone.tools |
| GettHIT.com | https://www.getthit.com |

---

## PART 15: KEY STRETCHING

### 75. Key Stretching Concepts
- Processes to make weak key stronger (usually longer); defends against brute-force attacks
- User passwords/passphrases are weak and predictable
- Initial key given as input to algorithm generating enhanced key; enhanced key resistant to brute-force; attackers must try every possible combination of enhanced key

**Functions/Libraries:**
| Function | Description |
|----------|-------------|
| PBKDF2 | Part of PKCS #5 v2.01; applies hash/HMAC to password/passphrase along with Salt to produce derived key |
| Bcrypt | Used with passwords; variant of Blowfish algorithm converted to hashing algorithm; hashes password + adds Salt |

---

## PART 16: QUICK REFERENCE CHEAT SHEET — KEY COMMANDS AND TECHNIQUES

### Hashing
```
echo "message" | md5sum                                  # MD5 hash from command line
```

### AES Structure (round operations)
```
SubBytes(state) → ShiftRows(state) → MixColumns(state) → AddRoundKey(state, key)
```

### DES / 3DES
```
3DES process: DES-encrypt(K1) → DES-decrypt(K2) → DES-encrypt(K3)
```

### RSA Example Numbers
```
P = 61, Q = 53, PQ = 3233, E = 17, D = 2753
encrypt(T) = (T^17) mod 3233
decrypt(C) = (C^2753) mod 3233
```

### Diffie-Hellman Shared Secret
```
Alice: g^a mod p   Bob: g^b mod p
Shared key: g^ab = g^ba = k
```

### VeraCrypt Brute-Forcing (hashcat)
```
dd.exe if=[container] of=[hashfile.tc] bs=512 count=1              # Extract hash
hashcat.exe -a 3 -w 1 -m 13721 [hashfile.tc] ?d?d?d?d              # Brute-force 4-digit numeric
hashcat.exe -w 1 -m 13721 hash.tc wordlist.txt                      # Wordlist attack
```

### MD5 Examples
```
e41a323bdf20eadafd3f0e4f72055d36   # "There is CHF1500 in the blue bo"
7a0da864a41fd0200ae0ae97afd3279d   # "There is CHF1500 in the blue box"
2db1ff7a70245309e9f2165c6c34999d   # "There is CHF1500 in the blue box."
```

### Brute-Force Time Estimates (reference)
```
40 bits  = 1.4 min ($2K PC) / 2 sec ($100K) / 0.2 sec ($1M)
56 bits  = 73 days ($2K PC) / 35 hours ($100K) / 3.5 hours ($1M)
64 bits  = 50 years ($2K PC) / 1 year ($100K) / 37 days ($1M)
128 bits = 10^20 years ($2K PC) / 10^19 years ($100K) / 10^18 years ($1M)
```

### Birthday Attack (MD5 collision)
```
2^128 hashes to guarantee collision (brute force)
1.174 × √2^128 ≈ 2^64 ≈ 21,656,477,542,535,013,597 hashes (birthday paradox)
```

### Meet-in-the-Middle (double-DES)
```
Encrypt plaintext with all 2^56 keys → table of (key, intermediate ciphertext)
Decrypt ciphertext with all 2^56 keys → match intermediate ciphertext
Max 2^56 to 2^57 total operations
```

### Cryptanalysis Tools
```
CrypTool 1 (CT1) / CrypTool 2 (CT2) / JCrypTool (JCT) / CrypTool-Online (CTO)
RsaCtfTool, Msieve, Cryptol, CryptoSMT, MTP
```

---

## PART 17: COMPLETE CRYPTOGRAPHY METHODOLOGY SUMMARY

| Phase | Techniques & Steps | Tools |
|-------|-------------------|-------|
| **Encryption / Crypto Design** | Symmetric (DES, 3DES, AES, RC4/5/6, Blowfish, Twofish, Threefish, Serpent, TEA, CAST-128/256, GOST, Camellia, ChaCha20, Salsa20); Asymmetric (RSA, DSA, Diffie-Hellman, ECC, ElGamal, YAK); Hash functions (MD5/MD6, SHA-0/1/2/3, RIPEMD-160, HMAC, GOST hash); Cipher modes (ECB, CBC, CFB, Counter); AEAD modes (EtM, E&M, MtE); Key stretching (PBKDF2, Bcrypt) | AES pseudocode rounds, RSA key gen steps, DSA sign/verify steps, Diffie-Hellman key exchange, DES pseudocode, Blowfish key expansion (7 steps) |
| **PKI & Certificates** | Certificate request → RA verification → CA issues certificate → VA validation → digital signature with private key; Signed vs self-signed certificates; CAs (Comodo, IdenTrust, DigiCert, GoDaddy) | Java keytool, Adobe Acrobat Reader, Apple Keychain |
| **Secure Communication** | SSL handshake (6 steps + session resumption); TLS record + handshake protocols | OpenSSL, wolfSSL, Libsodium, Crypto++, PyCryptodome |
| **Email/File Encryption** | PGP encryption/decryption (compress → random key → encrypt → encrypt key with recipient's public key); GPG encryption/decryption; Web of Trust; S/MIME in Outlook; Microsoft 365 OME; Apple Mail signing/encryption; OpenPGP/FlowCrypt for Gmail | BCTextEncoder, CryptoForge, AxCrypt, Concealer, SensiGuard, Cypherix, PGP, GPG, Mailvelope, Virtru, FlowCrypt, RMail |
| **Disk Encryption** | On-the-fly encryption (VeraCrypt); hidden/encrypted partitions (Rohos); BitLocker with TPM; Linux (cryptsetup/LUKS, cryptmount, Tomb, CryFS); macOS (FileVault) | VeraCrypt, Rohos, BitLocker, cryptsetup, FileVault, DiskCryptor |
| **Blockchain** | Public/private/federated/hybrid blockchains; proof of work; crypto mining; hash-based block validation | SHA-256, mining tools |
| **Cryptanalysis / Attacks** | Cryptanalysis methods (linear, differential, integral, quantum); attacks (ciphertext-only, chosen/known/plaintext, adaptive chosen, related-key, dictionary, chosen-ciphertext, rubber hose, chosen-key, timing, MITM); Code breaking (brute force, frequency analysis, trickery/deceit, one-time pad); Birthday attack; Brute-forcing VeraCrypt (dd + hashcat); Meet-in-the-middle (double-DES); Side-channel (SPA/DPA, EM, light, timing, sound); Hash collision (SHA-1); DUHK; DROWN; Rainbow table; Related-key (WEP/RC4); Padding oracle (CBC); Blockchain attacks (51%, Finney, Eclipse, Race, DeFi sandwich); Quantum attacks (Shor/Grover, harvest-now-decrypt-later, trojan horse, supply chain, sabotage, fault injection, DoS, eavesdropping, bit-flipping, error correction, replay) | CrypTool (CT1/CT2/JCT/CTO), RsaCtfTool, Msieve, Cryptol, CryptoSMT, MTP, hashcat, John the Ripper, dd, Online MD5 decryption tools (dcode.fr, md5decrypt.net, cmd5.org, hashes.com, etc.) |
| **Key Management** | Key escrow (GAK); key generation, storage, rotation; HSM/TPM for key storage | HSM (Thales Luna, nShield, Utimaco, Cryptosec Dekaton), TPM |

---

*End of Cheat Sheet — CEH Module 20: Cryptography*
