
# Applied Cryptography Portfolio

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?logo=openssl&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

## About This Project

A technical portfolio documenting hands-on cryptographic
security experiments, vulnerability analysis, performance
optimization, and defensive implementations completed
at Korea University in 2026.

This project explores how cryptographic systems can fail
due to weak parameters, insecure configurations,
implementation vulnerabilities, and incorrect trust
assumptions.

It also examines how modern cryptographic mechanisms
and secure implementation practices mitigate these risks.

## Project Highlights

- 5 completed cryptography laboratories
- 36 technical exercises
- Full AES-128 key recovery using synthetic power traces
- RSA-CRT decryption speedup of up to 3.886x
- 97.07% reduction in precomputed table storage
- Fail-open signature verification vulnerability remediation
- X.509 certificate-chain and revocation validation
- OpenPGP hybrid encryption with 399-byte measured overhead per additional recipient
- Web of Trust validation across 13 experimental cases

## Laboratory Projects

| Laboratory | Focus Areas | Documentation |
|---|---|---|
| Lab 01 | Password hashing, rainbow tables, WPA2 authentication | [View Project](./01-password-security/) |
| Lab 02 | AES, DES, padding oracles, side-channel analysis | [View Project](./02-symmetric-cryptography/) |
| Lab 03 | RSA, CRT optimization, digital signatures, fault analysis | [View Project](./03-public-key-cryptography/) |
| Lab 04 | TLS, PKI, certificate validation and revocation | [View Project](./04-tls-pki-security/) |
| Lab 05 | OpenPGP, hybrid encryption, digital signatures, Web of Trust, key revocation | [View Project](./05-openpgp-security/) |

## Featured Technical Achievements

### 01. Password Security and Time-Memory Trade-Offs

Investigated password storage vulnerabilities and
implemented precomputation and rainbow table algorithms.

The rainbow table implementation reduced generated
table storage by approximately 97.07%, demonstrating
the trade-off between storage requirements, lookup
performance, and recovery coverage.

![Rainbow Table Storage](./assets/lab01/rainbow-table-storage.png)

[Explore Lab 01](./01-password-security/)

### 02. AES Side-Channel Analysis

Implemented Correlation Power Analysis (CPA) using
Python, NumPy, Hamming-weight leakage modeling,
and Pearson correlation.

The experiment successfully recovered all 16 bytes
of an AES-128 key using synthetic power traces,
achieving a peak absolute correlation of 0.9584
for the first key byte.

![AES CPA Results](./assets/lab02/aes-cpa-peak.png)

[Explore Lab 02](./02-symmetric-cryptography/)

### 03. RSA Performance Optimization

Implemented and benchmarked RSA decryption using
the Chinese Remainder Theorem and OpenSSL BIGNUM APIs.

| RSA Key Size | Observed Speedup |
|---|---:|
| 2048-bit | 3.316x |
| 3072-bit | 3.886x |

![RSA CRT Benchmark](./assets/lab03/rsa-crt-benchmark.png)

The optimized implementation preserved correct
decryption behavior while reducing computational cost.

### 04. Secure Digital Signature Verification

Identified and corrected a fail-open vulnerability
in a simulated software update verification system.

Implemented a fail-closed verification policy that
accepts updates only when RSA-PSS signature
verification explicitly succeeds.

![RSA PSS Verification](./assets/lab03/rsa-pss-verification.png)

[Explore Lab 03](./03-public-key-cryptography/)

### 05. TLS and Public Key Infrastructure

Implemented and tested X.509 certificate verification,
hostname validation, certificate trust-chain analysis,
and CRL-based revocation checking.

Demonstrated that a revoked certificate could remain
acceptable without revocation enforcement, while
enabling CRL checks correctly rejected it.

![Certificate Revocation](./assets/lab04/certificate-revocation.png)

[Explore Lab 04](./04-tls-pki-security/)

### 06. OpenPGP and Secure Messaging

Evaluated RSA-3072 and AES-256 hybrid encryption,
recipient fingerprint verification, fail-closed signature
validation, and decentralized trust using GnuPG.

All eight exercises passed. Across nine encryption
configurations, each additional recipient added 399 bytes
of measured overhead while the encrypted file remained
in a single data packet. Thirteen Web of Trust cases
also verified the distinction between key validity and
ownertrust.

[Explore Lab 05](./05-openpgp-security/)

## Technical Skills

| Category | Skills |
|---|---|
| Programming | Python, C |
| Cryptography | AES, DES, RSA, SHA-256, HMAC, PBKDF2 |
| Public Key Infrastructure | TLS, X.509, CSR, CA trust, CRL |
| Secure Messaging and Key Management | OpenPGP, GnuPG, fingerprint verification, Web of Trust, key revocation |
| Security Analysis | Cryptanalysis, side-channel analysis, fault analysis |
| Defensive Security | Secure RNG, authenticated encryption, fail-closed verification |
| Numerical Computing | NumPy, Pearson correlation, vectorized computation |
| Development Tools | Git, GitHub, VS Code, GCC |
| Infrastructure | Docker, Linux, WSL2 |
| Security Tools | OpenSSL, GnuPG, Wireshark, John the Ripper, Aircrack-ng |

## Experimental Environment

- Intel Core i7-11370H
- Ubuntu Linux / WSL2
- Docker-based laboratory environment
- Python 3.12.3
- GCC 13.3.0
- OpenSSL 3.0.13
- GnuPG 2.4.4 / libgcrypt 1.10.3 (Lab 05)

Experimental results reflect the specific laboratory
datasets, hardware, and implementation configurations.

## Repository Structure

    applied-cryptography-portfolio/
    |
    |-- README.md
    |-- .gitignore
    |
    |-- 01-password-security/
    |   `-- README.md
    |
    |-- 02-symmetric-cryptography/
    |   `-- README.md
    |
    |-- 03-public-key-cryptography/
    |   `-- README.md
    |
    |-- 04-tls-pki-security/
    |   `-- README.md
    |
    |-- 05-openpgp-security/
    |   `-- README.md
    |
    `-- assets/
        |-- lab01/
        |-- lab02/
        |-- lab03/
        `-- lab04/

## Key Learning Outcomes

- Understanding how cryptographic vulnerabilities
  emerge from insecure implementations.
- Evaluating the security and performance of
  cryptographic algorithms.
- Identifying and analyzing authentication weaknesses.
- Implementing and testing defensive countermeasures.
- Understanding certificate trust and lifecycle management.
- Distinguishing encryption, signer authentication, and public-key identity validation.
- Communicating technical security findings through
  structured documentation and experimental evidence.

## Ethical Scope

All experiments were conducted within authorized,
controlled academic environments for educational
and defensive security purposes.

This repository presents technical case studies,
independently created visualizations, and summarized
experimental results.

Sensitive credentials, private keys, laboratory flags,
restricted course materials, and complete assignment
solutions are not redistributed.

## Acknowledgements

The original laboratory framework and starter materials
were provided by the Modern Cryptography course
instructors at Korea University.

This portfolio documents my laboratory contributions,
technical analysis, experimental observations, and
learning outcomes.

## About Me

Cybersecurity undergraduate at Korea University
with interests in:

- Security Engineering
- Cloud Security
- Cryptography
- Vulnerability Research
- Defensive Security
