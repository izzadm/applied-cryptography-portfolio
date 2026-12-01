
# Lab 04 — TLS, PKI and Certificate Security

## Overview

This laboratory investigates the security mechanisms
underlying TLS, Public Key Infrastructure (PKI),
X.509 certificates, and certificate authority trust.

The experiments cover private-key protection,
certificate issuance, certificate-chain validation,
TLS interception, historical cryptographic vulnerabilities,
and certificate revocation.

## Technologies

- Python
- Python cryptography library
- OpenSSL
- X.509
- RSA
- PBKDF2
- AES-256-CBC
- SHA-256 and MD5
- TLS interception proxy
- Docker and Linux

## 1. Encrypted Private-Key Analysis

Investigated the structure and protection mechanisms
of password-encrypted PKCS#8 RSA private keys.

### Technical Contributions

- Examined ASN.1 structures and Object Identifiers.
- Analyzed PBES2 encryption parameters.
- Examined PBKDF2 salts and iteration counts.
- Identified HMAC-SHA-256 and AES-256-CBC parameters.
- Implemented password-protected private-key loading
  using the Python cryptography library.
- Validated recovered private keys against their
  corresponding public keys.

### Experimental Results

- PBKDF2 iteration count: 200,000.
- Encryption algorithm: AES-256-CBC.
- Private-key decryption: Successful.
- Public-key matching: Passed.

### Security Takeaway

Password-based encryption protects private keys at rest.

Salts prevent reusable precomputation attacks, while
iteration counts increase the computational cost of
password guessing.

Private-key protection still depends heavily on
password strength and secure key management.

## 2. Certificate Signing Requests and CA Issuance

Implemented Certificate Signing Request (CSR)
generation and investigated the certificate
issuance process.

### Technical Contributions

- Generated X.509 Certificate Signing Requests.
- Configured Common Name and Subject Alternative Name.
- Signed CSRs using RSA and SHA-256.
- Serialized requests into PEM format.
- Verified issued certificate public keys and DNS names.

### Experimental Results

- CSR generation: Successful.
- Certificate issuance: Successful.
- Public-key consistency: Verified.
- Requested DNS name: Verified.

### Security Takeaway

A CSR allows an applicant to demonstrate possession
of a private key without disclosing it to the CA.

The certificate authority determines the final
certificate properties and signs the certificate
using its own private key.

## 3. X.509 Certificate-Chain Validation

Implemented server-certificate verification using
Python and the OpenSSL command-line interface.

### Technical Contributions

- Configured explicit root trust anchors.
- Supplied intermediate certificates as chain material.
- Isolated verification from system trust stores.
- Enabled TLS server-purpose validation.
- Implemented hostname verification.
- Captured verification results and error messages.

### Experimental Results

| Verification Condition | Result |
|---|---|
| Trusted chain and correct hostname | ACCEPT |
| Trusted chain and incorrect hostname | REJECT |
| Missing required intermediate certificate | REJECT |

### Security Takeaway

A valid digital signature alone is insufficient
to establish certificate trust.

Certificate verification must also consider the
trust chain, validity period, intended purpose,
and expected server identity.

## 4. TLS Interception and Trust Store Analysis

Investigated HTTPS interception using an authorized
TLS proxy within a controlled laboratory environment.

### Technical Contributions

- Configured a browser to use the laboratory proxy.
- Examined browser certificate trust behavior.
- Compared original and intercepted certificates.
- Extracted X.509 subject and issuer information.
- Calculated SHA-256 certificate fingerprints.
- Extracted DNS names from SAN extensions.
- Observed trust failures after removing the proxy CA.

### Experimental Results

| Certificate Property | Comparison |
|---|---|
| Requested DNS name | Identical |
| Certificate issuer | Different |
| SHA-256 fingerprint | Different |

| Trust Configuration | Observed Behavior |
|---|---|
| Proxy root CA trusted | Connection accepted |
| Proxy root CA removed | Certificate trust error |

### Security Takeaway

TLS security depends on the integrity of the client's
certificate trust store.

A trusted interception proxy can establish separate
TLS connections with the client and original server.

This does not break the underlying encryption
algorithm. Instead, it relies on the client's
trust in the proxy certificate authority.

## 5. MD5 Collision Analysis

Investigated the collision-resistance weakness of MD5
using a supplied collection of binary files.

### Technical Contributions

- Calculated MD5 digests for twelve binary samples.
- Implemented dictionary-based digest comparison.
- Distinguished identical files from genuine collisions.
- Compared MD5 and SHA-256 digest values.

### Experimental Results

Successfully identified two distinct binary files with:

- Different file contents.
- Identical MD5 digests.
- Different SHA-256 digests.

The experiment identified an existing collision
within the supplied dataset rather than generating
a new cryptographic collision.

### Security Takeaway

Identical MD5 hashes do not guarantee identical
file contents.

MD5 is unsuitable for security applications that
depend on collision resistance, particularly
digital signatures and certificate verification.

## 6. Historical Rogue CA Certificate Analysis

Investigated a historical MD5-based certificate
authority vulnerability using supplied certificate
materials.

### Technical Contributions

- Parsed DER-encoded X.509 certificates.
- Extracted TBSCertificate structures.
- Verified collision properties using MD5 and SHA-256.
- Examined digital signature reuse between supplied
  colliding certificate structures.
- Implemented certificate reconstruction with
  structural input validation.
- Compared legacy and stronger OpenSSL security policies.

### Experimental Results

| Verification Policy | Result |
|---|---|
| Legacy policy permitting MD5 | ACCEPT |
| Stronger policy rejecting MD5 | REJECT |

Verification was performed using a historical
validation time to isolate the effect of the
cryptographic security policy from certificate
expiration.

### Security Takeaway

Weak hash functions can undermine the security
of otherwise valid digital signature algorithms.

Certificate reconstruction does not provide the
corresponding CA private key or the ability to sign
new certificates.

Modern PKI implementations must reject obsolete
cryptographic signature algorithms.

## 7. Password-Protected Private-Key Security

Investigated the effectiveness of password-based
private-key protection against offline password
guessing using an authorized laboratory dataset.

### Technical Contributions

- Implemented local password candidate verification.
- Used encrypted PKCS#8 DER private-key structures.
- Examined password predictability and KDF costs.
- Validated recovered private-key material against
  the supplied certificate.

### Experimental Results

- Laboratory private-key recovery: Successful.
- Certificate public-key consistency: Verified.
- RSA-OAEP challenge decryption: Successful.

### Security Takeaway

Strong encryption and password-based key derivation
cannot fully compensate for predictable passwords.

Offline attacks cannot be prevented through server-side
login rate limiting because password verification
takes place locally.

Strong passwords, appropriate KDF parameters, and
secure private-key storage are therefore essential.

## 8. Certificate Revocation and CRL Validation

Implemented certificate verification with optional
Certificate Revocation List (CRL) enforcement.

### Technical Contributions

- Implemented OpenSSL-based certificate verification.
- Configured trusted root and intermediate certificates.
- Enabled hostname and server-purpose verification.
- Integrated CRL-based leaf certificate revocation checking.
- Compared verification with and without revocation checks.
- Examined revoked and newly issued certificate serial numbers.

### Experimental Results

| Certificate State | Revocation Check | Result |
|---|---|---|
| Original valid certificate | Enabled | ACCEPT |
| Revoked certificate | Disabled | ACCEPT |
| Revoked certificate | Enabled | REJECT |
| Newly issued certificate | Enabled | ACCEPT |

### Security Takeaway

A revoked certificate may still contain a valid
digital signature and remain within its validity period.

Certificate-chain verification alone does not
necessarily detect revocation.

CRLs provide lists of revoked certificate serial numbers,
while OCSP allows clients to request the status of
individual certificates.

## Skills Demonstrated

- TLS and HTTPS security
- Public Key Infrastructure
- X.509 certificate analysis
- Certificate lifecycle management
- Certificate Signing Requests
- Certificate-chain validation
- Certificate trust store analysis
- Private-key protection
- Password-based key derivation
- Cryptographic hash analysis
- Certificate revocation
- OpenSSL automation
- Python programming
- Defensive security engineering

## Conclusion

This laboratory demonstrated how cryptographic trust
is established, maintained, and revoked within modern
communication systems.

The experiments highlighted the importance of secure
private-key storage, correct certificate verification,
trusted certificate authorities, strong cryptographic
algorithms, and revocation enforcement.

The laboratory strengthened my practical understanding
of security mechanisms relevant to HTTPS infrastructure,
enterprise security, and cloud security engineering.

## Ethical Scope and Attribution

All experiments were conducted using authorized
academic laboratory environments, supplied certificate
materials, and simulated infrastructure.

This case study summarizes my academic work completed
for the Modern Cryptography course at Korea University.

Private keys, passwords, laboratory flags, restricted
course materials, and complete assignment solutions
are not redistributed.


### Certificate Trust Chain Visualization

![Certificate Trust Chain](../assets/lab04/certificate-trust-chain.png)

The certificate trust chain establishes server
authenticity through a trusted root certificate
authority and intermediate certificate authorities.

Successful certificate validation requires an
appropriate trust chain, valid certificate dates,
correct server identity, and intended certificate usage.


### TLS Interception Architecture

![TLS Interception Architecture](../assets/lab04/tls-interception.png)

The laboratory proxy established separate TLS
connections with the client and origin server.

The browser accepted the intercepted certificate
when the proxy certificate authority was trusted.

Removing the proxy CA from the trust store resulted
in a certificate trust failure, demonstrating the
importance of secure trust store management.


### Revocation Verification Results

![Certificate Revocation Verification](../assets/lab04/certificate-revocation.png)

The revoked certificate remained acceptable when
revocation checking was disabled.

Enabling CRL enforcement correctly rejected the
revoked certificate while continuing to accept
valid and newly issued certificates.

This experiment demonstrates why certificate
revocation checking is an important component
of certificate lifecycle management.

