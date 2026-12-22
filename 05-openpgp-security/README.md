# Lab 05 — OpenPGP and Email Security

## Overview

This laboratory investigates file encryption, digital signatures, public-key identity validation, decentralized trust, and cryptographic key lifecycle management using OpenPGP. The experiments build on the symmetric encryption, public-key cryptography, and PKI concepts covered in previous laboratories.

All eight parts passed the course's automated verification in an isolated academic Docker environment.

## Technologies

- Python
- GnuPG 2.4.4 and libgcrypt 1.10.3
- OpenPGP (RFC 4880 compatibility profile)
- RSA-3072, AES-256, and SHA-256
- PGP Web of Trust
- Docker, Ubuntu Linux, and WSL2

The compatibility profile was used for the prescribed experiments; it is not a recommendation to select legacy OpenPGP formats for new systems.

## 1. Key Generation and Public-Key Validation

### Technical Contributions

- Generated separate RSA-3072 primary signing/certification keys and encryption subkeys.
- Examined public-key metadata, key usage flags, expiration, and full fingerprints.
- Validated recipient identities against independent fingerprint references and evaluated local certification.

### Experimental Results

- Separate primary and encryption subkeys: verified.
- Passphrase protection and public-only key exchange: verified.
- Subkey binding and local recipient certification: verified.

### Security Takeaway

Importing a public certificate does not establish its owner's identity. Independent fingerprint verification is essential before trusting a recipient key.

## 2. Hybrid Encryption and Packet Analysis

### Technical Contributions

- Evaluated hybrid file encryption using AES-256 and RSA session-key transport.
- Compared OpenPGP binary and ASCII-armored representations.
- Inspected packet structure and verified original-byte recovery, randomized encryption, and ciphertext integrity rejection.

### Experimental Results

| Measurement | Observed result |
|---|---:|
| Binary encrypted message | 654 bytes |
| ASCII-armored representation | 947 bytes |
| Armor overhead | 293 bytes (44.8%) |
| Session key size | 256 bits |
| PKESK / SEIPD packet version | 3 / 1 |
| Original-byte recovery | Successful |
| Tampering rejection | Successful |

```mermaid
flowchart TD
    A[Original file] --> B[AES-256 encryption]
    K[Random session key] --> B
    K --> C[RSA protection using verified recipient public key]
    C --> D[PKESK packet]
    B --> E[SEIPD packet]
    D --> F[OpenPGP message]
    E --> F
```

### Security Takeaway

Hybrid encryption separates efficient bulk-data encryption from public-key session-key protection. ASCII Armor changes representation, not cryptographic security. The legacy MDC provides modification detection, not sender authentication.

## 3. Multiple-Recipient Encryption

### Technical Contributions

- Evaluated encrypted-message size across one, two, and three recipients.
- Measured PKESK and SEIPD counts across three input sizes.
- Verified that designated recipients of a message recover the same session key without exposing its value.

### Experimental Results

| Input size | 1 recipient | 2 recipients | 3 recipients |
|---|---:|---:|---:|
| 1 KiB | 1,490 B | 1,889 B | 2,288 B |
| 1 MiB | 1,049,050 B | 1,049,449 B | 1,049,848 B |
| 10 MiB | 10,486,235 B | 10,486,634 B | 10,487,033 B |

All nine configurations contained one SEIPD packet and one PKESK packet per recipient. Each additional recipient increased the measured binary message size by **399 bytes** in this experiment.

### Security Takeaway

Multiple-recipient encryption avoids duplicating the bulk ciphertext. The relative storage overhead decreases as file size increases.

## 4. Digital Signatures and Secure Verification

### Technical Contributions

- Generated detached RSA/SHA-256 signatures.
- Evaluated cryptographic signature validity separately from signer identity validation.
- Applied fail-closed decisions for missing keys, invalid signatures, and inconsistent signer fingerprints.

### Experimental Results

| Verification condition | Outcome |
|---|---|
| Original valid signature | ACCEPT |
| Modified document | REJECT |
| Modified signature | REJECT |
| Valid signature from an unexpected identity | REJECT as expected sender |
| Missing verification key | REJECT |

### Security Takeaway

A valid signature establishes integrity relative to a particular signing key, not the claimed real-world identity by itself. The verified fingerprint must also match an independently established trust reference.

## 5. Combined Signing and Encryption

### Technical Contributions

- Evaluated inline signing and encryption within a single OpenPGP message.
- Distinguished successful decryption, MDC verification, signature validity, and expected-sender verification.
- Required all applicable checks before accepting authenticated plaintext.

### Experimental Results

| Message mode | Decryption | MDC | Signature valid | Expected sender verified |
|---|---|---|---|---|
| Encryption only | Yes | Yes | No | No |
| Signature only (expected signer) | N/A | N/A | Yes | Yes |
| Sign and encrypt (expected signer) | Yes | Yes | Yes | Yes |
| Sign and encrypt (unexpected signer) | Yes | Yes | Yes | No |

### Security Takeaway

Confidentiality, integrity, and sender authentication are separate security properties. Successful decryption does not establish who sent a message.

## 6. Recipient Identity and Substitution Prevention

### Technical Contributions

- Evaluated the impact of incorrect key-to-identity associations using synthetic course identities.
- Compared user ID labels with independently verified full fingerprints.
- Verified that recipient fingerprint validation and sender signature checks reject incorrect identity associations.

### Experimental Results

- Identical claimed identities did not imply identical public keys.
- Independently pinned recipient fingerprints blocked substitution.
- Modified signed content and unexpected signer identities were rejected.

### Security Takeaway

Strong cryptographic algorithms cannot compensate for an incorrect trust decision. Recipient validation must happen before encryption, and sender verification must remain independent.

## 7. Web of Trust

### Technical Contributions

- Distinguished key certification, local ownertrust, and computed key validity.
- Evaluated direct certification, indirect validation, marginal introducers, and multi-depth certification paths.
- Resolved a certification digest compatibility issue by selecting SHA-256.

### Experimental Results

The configured PGP trust policy required one fully trusted introducer or three marginally trusted introducers, with a maximum certification depth of five.

| Introducer ownertrust | Directly certified key validity | Indirectly certified key validity |
|---|---|---|
| Unknown | Full | Insufficient |
| Never | Full | Insufficient |
| Marginal | Full | Marginal |
| Full | Full | Full |

| Valid marginal introducers | Target key validity |
|---:|---|
| 1 | Marginal |
| 2 | Marginal |
| 3 | Full |

All 13 cases across the four isolated experiments passed. Local certifications remained local, and full key validity did not automatically confer introducer trust.

### Security Takeaway

The Web of Trust allows users to maintain their own trust decisions. Trust in a key's association with an identity is distinct from trust in its owner as a certifier.

## 8. Key Revocation and Forward Secrecy

### Technical Contributions

- Evaluated encryption-key lifecycle management and revocation distribution.
- Compared updated and stale public-key information.
- Analyzed the confidentiality implications of long-term encryption-key compromise in an isolated exercise.

### Experimental Results

| Security condition | Observed outcome |
|---|---|
| Archived messages examined | 3 |
| Distinct session keys | Verified |
| New encryption with updated revoked-key information | Rejected |
| New encryption with stale key information | Not prevented |
| Past-message confidentiality restored by revocation | No |
| Primary signing key unavailable in subkey-compromise test | Verified |
| Forward secrecy in tested configuration | Not provided |

### Security Takeaway

Revocation protects future key-use decisions only when participants receive and enforce the update. It does not erase historical ciphertext or restore confidentiality after key compromise. Distinct random session keys alone do not guarantee forward secrecy.

## Skills Demonstrated

- OpenPGP key and certificate lifecycle management
- GnuPG integration and cryptographic packet analysis
- Hybrid encryption and multi-recipient overhead measurement
- Digital signature verification and fail-closed authentication
- Public-key fingerprint validation
- Decentralized trust and revocation policy analysis
- Python automation and controlled security testing
- Experimental documentation and defensive security engineering

## Conclusion

This laboratory strengthened my understanding of secure communication beyond encryption algorithms alone. Its experiments showed how key ownership, verification policy, trust decisions, and revocation distribution affect confidentiality and authentication. These concepts are relevant to secure messaging, identity management, and cloud security engineering.

## Ethical Scope and Attribution

All experiments were conducted using synthetic materials within the authorized academic laboratory environment of the Modern Cryptography course at Korea University. This document summarizes experimental results and learning outcomes. Course-provided source materials, complete assignment solutions, private keys, passphrases, and session-key values are not redistributed.
