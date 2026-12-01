
# Lab 01 — Password Security and Authentication

## Overview

This laboratory investigates password-based authentication,
password storage vulnerabilities, precomputation attacks,
and WPA2-Personal security through controlled experiments.

The objective is to understand how password recovery attacks
work and how modern authentication mechanisms defend against
them.

## Technologies

- Python
- hashlib and HMAC
- Paramiko
- Pytest
- Docker and Linux
- John the Ripper
- Wireshark
- Aircrack-ng

## 1. Password Hashing and Salting

Investigated the security differences between plaintext
password storage, unsalted hashing, and salted hashing.

### Activities

- Compared deterministic SHA-256 hash outputs.
- Examined the effect of unique salts.
- Verified password hashing behavior through tests.
- Analyzed the limitations of general-purpose hash
  functions for password storage.

### Security Takeaway

Unique salts prevent identical passwords from producing
identical stored verifiers and reduce the effectiveness
of precomputation attacks. However, salting alone does
not prevent offline password guessing.

## 2. Online SSH Authentication

Implemented password candidate verification against an
isolated, authorized SSH laboratory service.

### Implementation

- Used Paramiko for SSH authentication.
- Handled successful and failed authentication attempts.
- Ensured connections were closed after each attempt.
- Analyzed authentication behavior through server logs.

### Security Takeaway

Online guessing attempts are observable by the server.
Rate limiting, temporary account lockouts, verified host
keys, and public-key authentication help reduce risk.

## 3. Offline Password Hash Analysis

Implemented and compared offline dictionary-based recovery
against fictional salted and unsalted password databases.

### Implementation

- Unsalted SHA-256 password recovery.
- Salted SHA-256 password recovery.
- Hash computation counting.
- Execution time measurement.
- Automated correctness testing.

### Password KDF Analysis

Compared the computational characteristics of:

- SHA-256
- PBKDF2
- bcrypt
- scrypt
- Argon2id

### Security Takeaway

Fast general-purpose hash functions are unsuitable for
password storage. Password KDFs intentionally increase
the computational or memory cost of password verification,
making large-scale offline guessing more expensive.

## 4. Precomputation and Rainbow Tables

Implemented precomputation and rainbow table algorithms
to investigate the time-memory trade-off in password
recovery.

### Implementation

- Digest reduction functions.
- Rainbow chain generation.
- Chain start and endpoint selection.
- Precomputed table lookup.
- Rainbow table lookup and candidate verification.

### Experimental Results

| Metric | Precomputation | Rainbow Table |
|---|---:|---:|
| Generated JSON size | 103,963 bytes | 3,047 bytes |
| Recovered targets | 5/5 | 4/5 |
| Lookup recomputations | 0 | 319 |
| Lookup time | 0.016 ms | 2.215 ms |

The rainbow table achieved a significantly smaller
storage footprint at the cost of additional computation,
longer lookup time, and reduced recovery coverage.

These results apply to the specific classroom dataset
and experimental configuration.

### Security Takeaway

Rainbow tables demonstrate a time-memory trade-off.
Unique password salts reduce the practicality of reusing
precomputed tables across multiple accounts.

## 5. WPA2-Personal Authentication

Implemented an offline verification pipeline for
WPA2-Personal handshake data supplied in the laboratory.

### Implementation

- Pairwise Master Key (PMK) derivation.
- Pairwise Transient Key (PTK) derivation.
- Key Confirmation Key (KCK) extraction.
- EAPOL message normalization.
- Message Integrity Code (MIC) verification.
- Timing-resistant digest comparison.

### Protocol Analysis

Examined WPA2 four-way handshake messages, MAC addresses,
nonces, and EAPOL-Key fields using packet analysis tools.

### Security Takeaway

WPA2-Personal password security depends heavily on
passphrase strength because captured handshake data
can allow offline password candidate verification.

## Skills Demonstrated

- Password security analysis
- Cryptographic hash functions
- Password-based key derivation
- Authentication protocols
- Time-memory trade-off analysis
- Network packet analysis
- Python programming
- Automated testing
- Security documentation

## Conclusion

This laboratory provided practical experience analyzing
password-based authentication mechanisms and their
vulnerabilities.

The experiments demonstrated why modern authentication
systems require strong passwords, unique salts, expensive
password KDFs, and appropriate authentication controls.

## Ethical Scope and Attribution

All experiments were conducted using authorized classroom
services, fictional password records, and supplied
laboratory datasets.


### Experimental Visualizations

#### Storage Comparison

![Rainbow Table Storage Comparison](../assets/lab01/rainbow-table-storage.png)

The rainbow table reduced the generated file size by
approximately 97.07% compared with the precomputation table.

#### Lookup Performance

![Rainbow Table Lookup Performance](../assets/lab01/rainbow-table-lookup.png)

The reduced storage requirement introduced additional
computational overhead during password recovery.

These results demonstrate the practical time-memory
trade-off associated with rainbow table implementations.


This case study summarizes my academic work completed
for the Modern Cryptography course at Korea University.

Restricted course materials, credentials, packet captures,
and complete assignment solutions are not redistributed.
