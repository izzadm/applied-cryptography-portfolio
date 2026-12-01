
# Lab 02 — Symmetric Cryptography and Side-Channel Analysis

## Overview

This laboratory investigates the security of symmetric
cryptographic algorithms, encryption modes, authentication
mechanisms, and implementation-level vulnerabilities.

The experiments demonstrate how insecure cryptographic
constructions and unintended information leakage can
compromise otherwise secure encryption algorithms.

## Technologies

- Python
- NumPy
- Matplotlib
- PyCryptodome
- AES and DES
- HMAC-SHA-256
- Docker and Linux

## 1. DES Brute-Force Analysis

Implemented an exhaustive key search against a reduced
24-bit DES keyspace.

### Implementation

- Candidate key generation.
- Known-plaintext verification.
- Automatic termination upon finding a matching key.
- Execution time and candidate count measurement.
- Decryption using the recovered key.

### Experimental Results

| Metric | Result |
|---|---:|
| Experimental keyspace | 24 bits |
| Full DES effective keyspace | 56 bits |
| Search throughput | Approximately 96,996 keys/sec |
| Key recovery | Successful |

### Security Takeaway

Small keyspaces make exhaustive search practical.
The experiment demonstrates why DES is no longer
appropriate for modern security applications.

The measured throughput reflects the specific Python
implementation and laboratory hardware, rather than
the capabilities of optimized cracking hardware.

## 2. Double DES Meet-in-the-Middle Analysis

Implemented a Meet-in-the-Middle attack against
Double DES in a reduced-keyspace laboratory environment.

### Technical Contributions

- Intermediate cryptographic value comparison.
- Candidate key-pair identification.
- Verification of recovered key pairs.
- Decryption using the recovered keys.

### Security Takeaway

Applying encryption twice does not necessarily double
its effective security. Meet-in-the-Middle attacks
demonstrate how additional memory can reduce the
computational complexity of key recovery.

## 3. AES-CBC Implementation

Implemented AES encryption and decryption using
Cipher Block Chaining (CBC) mode.

### Technical Contributions

- PKCS#7 padding and unpadding.
- Padding validation.
- AES-CBC encryption and decryption.
- Initialization vector handling.
- Input validation and correctness testing.

### Security Takeaway

CBC mode provides confidentiality but does not
independently guarantee message integrity or authenticity.

## 4. CBC Bit-Flipping Analysis

Investigated the malleability of CBC-encrypted data
using a simulated authentication service.

### Experimental Results

Successfully demonstrated an unauthorized modification
of a privilege field within an encrypted laboratory token
without recovering the encryption key.

### Security Takeaway

Encryption alone cannot prevent ciphertext manipulation.
Cryptographic authentication is necessary to detect
unauthorized modifications.

## 5. Padding Oracle Analysis

Investigated an AES-CBC implementation that exposed
information about plaintext padding validity.

### Technical Contributions

- Oracle-response analysis.
- Block-by-block plaintext recovery.
- Intermediate state analysis.
- PKCS#7 padding handling.
- Automated experimental validation.

### Security Takeaway

Observable differences in error responses can reveal
sensitive information about encrypted plaintext.

Secure implementations should authenticate ciphertext
before processing decrypted data and avoid exposing
distinguishable cryptographic error responses.

## 6. MAC-then-Encrypt vs. Encrypt-then-MAC

Compared two cryptographic constructions to investigate
how authentication and encryption ordering affects security.

### Experimental Results

| Construction | Observed behavior |
|---|---|
| MAC-then-Encrypt | Vulnerable implementation exposed padding information |
| Encrypt-then-MAC | Modified ciphertext rejected before decryption |

The vulnerable laboratory service allowed successful
plaintext recovery using 10,179 oracle queries.

### Security Takeaway

Authenticating ciphertext before decryption prevents
unauthenticated modifications from reaching sensitive
decryption and padding-processing operations.

Modern applications should generally use established
authenticated encryption schemes such as AES-GCM
or ChaCha20-Poly1305.

## 7. AES Correlation Power Analysis (CPA)

Implemented statistical side-channel analysis against
AES-128 using supplied synthetic power traces and
known plaintexts.

### Technical Contributions

- Hamming-weight leakage modeling.
- AES intermediate value analysis.
- NumPy broadcasting and vectorized computation.
- Pearson correlation calculation.
- Statistical key candidate ranking.
- Full AES-128 key recovery.
- Correlation visualization using Matplotlib.

### Experimental Results

| Metric | Result |
|---|---:|
| Target algorithm | AES-128 |
| Key candidates per byte | 256 |
| Recovered key bytes | 16/16 |
| Samples per power trace | 240 |
| Peak absolute correlation for byte 0 | 0.9584 |
| Peak sample position for byte 0 | 8 |
| Full key recovery | Successful |
| Encrypted message recovery | Successful |

### Security Takeaway

A mathematically secure cryptographic algorithm can
still be compromised through information leakage
from its implementation.

Side-channel-resistant hardware and software designs
must account for leakage through power consumption,
timing, and other observable physical properties.

The experiment used synthetic power traces and did
not involve physical measurement equipment.

## Skills Demonstrated

- Symmetric cryptography
- Cryptographic vulnerability analysis
- Block cipher security
- Message authentication
- Statistical side-channel analysis
- Pearson correlation
- Vectorized numerical computation
- Python programming
- Data visualization
- Security testing and documentation

## Conclusion

This laboratory demonstrated that cryptographic security
depends on more than algorithm strength alone.

Secure encryption modes, authentication mechanisms,
error handling, key lengths, and implementation-level
protections are all necessary to protect sensitive data.

The experiments strengthened my understanding of
cryptographic vulnerabilities and the importance of
secure implementation practices.

## Ethical Scope and Attribution

All experiments were conducted in authorized academic
laboratory environments using supplied test data,
simulated services, and synthetic power traces.

This case study summarizes my academic work completed
for the Modern Cryptography course at Korea University.

Restricted course materials, secret keys, laboratory
flags, and complete assignment solutions are not
redistributed.


### Authentication Order Visualization

![Authentication Order Comparison](../assets/lab02/authentication-order.png)

Encrypt-then-MAC verifies ciphertext authenticity before
decryption, preventing unauthenticated modifications from
reaching sensitive padding-processing operations.

This diagram illustrates the security differences observed
in the laboratory implementations.


### Experimental Visualization

![AES Correlation Power Analysis](../assets/lab02/aes-cpa-peak.png)

The experiment achieved full AES-128 key recovery using
synthetic power traces, with a peak absolute Pearson
correlation of 0.9584 for the first key byte.

This demonstrates how statistical analysis of
implementation-level information leakage can compromise
cryptographically secure algorithms.
