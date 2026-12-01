
# Lab 03 — Public-Key Cryptography and RSA Security

## Overview

This laboratory investigates the mathematical foundations,
performance characteristics, and implementation
vulnerabilities of public-key cryptography.

The experiments focus on RSA encryption, digital signatures,
random number generation, cryptographic optimization,
and defensive implementation practices.

## Technologies

- Python
- C
- OpenSSL
- OpenSSL BIGNUM and EVP APIs
- PyCryptodome
- Python ctypes
- GCC
- Docker and Linux

## 1. Modular Exponentiation and Primality Testing

Implemented fundamental mathematical algorithms used
in public-key cryptography.

### Technical Contributions

- Square-and-Multiply modular exponentiation.
- Naive modular exponentiation for performance comparison.
- Exact primality testing using trial division.
- Fermat primality testing.
- Generation and verification of composite pseudoprimes.

### Experimental Results

| Algorithm | Multiplication Complexity |
|---|---|
| Naive modular exponentiation | O(e) |
| Square-and-Multiply | O(log e) |

Successfully generated four 128-bit composite numbers
that passed the base-2 Fermat primality test.

### Security Takeaway

Efficient modular arithmetic is essential for practical
public-key cryptography.

Passing a Fermat primality test does not necessarily
prove that a number is prime. Cryptographic prime
generation requires more reliable primality testing.

## 2. Predictable Random Number Generation

Investigated an encryption implementation that generated
AES keys and initialization vectors using a predictable,
timestamp-seeded pseudo-random number generator.

### Technical Contributions

- Reproduced the original C random number generator
  using Python ctypes.
- Analyzed a bounded timestamp search interval.
- Recovered an encrypted PDF document.
- Verified recovered file integrity using SHA-256.
- Replaced insecure randomness with OpenSSL's
  cryptographically secure random number generator.
- Implemented error handling for RNG failures.

### Experimental Results

| Metric | Result |
|---|---|
| Candidate seed space | 7,200 |
| Encrypted file recovery | Successful |
| SHA-256 integrity verification | Passed |
| Secure RNG round-trip test | Passed |
| Simulated RNG failure handling | Passed |
| Original attack against fixed implementation | Unsuccessful |

### Security Takeaway

Strong encryption algorithms cannot compensate for
predictable key generation.

Cryptographic implementations should use secure random
number generators and terminate safely when random
generation fails.

## 3. RSA-CRT Performance Optimization

Implemented RSA decryption using the Chinese Remainder
Theorem (CRT) and compared its performance with direct
RSA modular exponentiation.

### Technical Contributions

- OpenSSL BIGNUM operations.
- Reduced private exponent calculations.
- Modular exponentiation over prime factors.
- CRT recombination.
- Correctness validation.
- Decryption performance benchmarking.

### Experimental Results

| RSA Key Size | Direct RSA | CRT-RSA Speedup |
|---|---:|---:|
| 2048 bits | 1.000x | 3.316x |
| 3072 bits | 1.000x | 3.886x |

Both implementations produced equivalent decryption
results under the laboratory correctness tests.

The benchmark measured decryption operations while
excluding key generation, initialization, file I/O,
and input preparation.

### Security Takeaway

CRT improves RSA performance by replacing a large
modular exponentiation with two smaller exponentiations.

However, optimized implementations must also account
for fault attacks and other implementation-level risks.

## 4. RSA Security with Weak Prime Factors

Investigated RSA key security when the modulus contains
an insufficiently large prime factor.

### Technical Contributions

- Integer factorization of vulnerable RSA moduli.
- Prime factor validation.
- Euler totient calculation.
- Private exponent recovery.
- Decryption and correctness verification.

### Experimental Results

Successfully recovered the prime factors and private
exponent of the intentionally weakened RSA key.

### Security Takeaway

RSA security depends on appropriate prime generation
and sufficiently large prime factors.

A large modulus alone does not guarantee security if
its underlying prime factors are poorly selected.

## 5. Low-Exponent RSA Vulnerability

Investigated textbook RSA encryption using a small
public exponent and improperly encoded plaintext.

### Technical Contributions

- Analyzed low-exponent RSA conditions.
- Implemented integer root calculations.
- Recovered the original laboratory plaintext.
- Validated the recovered message.

### Security Takeaway

Textbook RSA is insecure when messages are encrypted
without appropriate padding.

A small public exponent is not inherently insecure,
but its combination with textbook RSA and certain
plaintext conditions can expose encrypted messages.

Secure RSA encryption should use an established
encoding scheme such as RSA-OAEP.

## 6. RSA Malleability and OAEP

Compared textbook RSA encryption with RSA-OAEP
to investigate ciphertext manipulation.

### Technical Contributions

- Investigated textbook RSA's multiplicative property.
- Demonstrated ciphertext malleability in a simulated
  transaction service.
- Implemented RSA-OAEP encryption using SHA-256
  and MGF1-SHA-256.
- Compared valid and modified ciphertext behavior.

### Experimental Results

| Test Case | Observed Behavior |
|---|---|
| Modified textbook RSA ciphertext | Accepted |
| Valid RSA-OAEP ciphertext | Accepted |
| Modified RSA-OAEP ciphertext | Rejected |

### Security Takeaway

Textbook RSA permits meaningful ciphertext
manipulation because of its mathematical structure.

RSA-OAEP provides randomized message encoding and
protects against the specific malleability attack
demonstrated in this experiment.

## 7. RSA-PSS and Secure Signature Verification

Investigated a fail-open vulnerability in a simulated
software update verification system.

### Technical Contributions

- Implemented RSA-PSS digital signature generation.
- Implemented signature verification using OpenSSL EVP.
- Configured SHA-256 and MGF1-SHA-256.
- Configured a 32-byte PSS salt.
- Implemented input validation and resource cleanup.
- Corrected fail-open update verification logic.

### Verification Policy

| Verification Result | Meaning | Decision |
|---|---|---|
| 1 | Valid signature | ACCEPT |
| 0 | Invalid signature | REJECT |
| -1 | Verification error | REJECT |

The corrected implementation accepts an update only
when signature verification explicitly succeeds.

### Experimental Results

- Valid signatures accepted.
- Modified signatures rejected.
- Incorrect verification keys rejected.
- Malformed inputs rejected.
- Verification errors handled safely.
- Automated local verification tests passed.

### Security Takeaway

Cryptographic verification must be combined with
correct application-level decision logic.

A secure signature algorithm cannot protect a system
that incorrectly accepts failed verification results.

Fail-closed behavior is essential for software update
security and other trust-sensitive operations.

## 8. RSA-CRT Fault Analysis

Investigated how computational faults during RSA-CRT
signing can expose private-key information.

### Technical Contributions

- Analyzed intentionally faulty RSA signatures.
- Recovered the prime factors of a vulnerable modulus.
- Reconstructed the RSA private exponent.
- Generated a valid raw RSA signature for a fresh
  message representative.
- Evaluated protected signing behavior.
- Verified legitimate signatures using the public key.

### Experimental Results

| Validation | Result |
|---|---|
| RSA prime factor recovery | Successful |
| Private exponent recovery | Successful |
| Fresh-message signature verification | Passed |
| Faulty signature blocked by protected service | Passed |
| Normal protected signature verification | Passed |

### Security Takeaway

A single faulty RSA-CRT signature can expose the
private key under vulnerable implementation conditions.

Verifying a generated signature before releasing it
can prevent this specific form of faulty-signature
leakage.

Cryptographic optimization must therefore be balanced
with implementation-level security protections.

## Skills Demonstrated

- Public-key cryptography
- RSA encryption and digital signatures
- Modular arithmetic
- Primality testing
- Integer factorization
- Cryptographic performance optimization
- Secure random number generation
- OpenSSL programming
- Fault attack analysis
- Fail-closed security design
- Vulnerability remediation
- Python and C programming
- Automated security testing

## Experimental Environment

| Component | Configuration |
|---|---|
| CPU | Intel Core i7-11370H |
| Platform | Linux AMD64 |
| Python | 3.12.3 |
| GCC | 13.3.0 |
| OpenSSL | 3.0.13 |
| Environment | Docker |

## Conclusion

This laboratory demonstrated how public-key cryptographic
security depends on mathematical foundations, secure
parameter selection, unpredictable randomness, correct
verification logic, and protected implementations.

The experiments provided practical experience in both
cryptographic vulnerability analysis and defensive
security engineering.

In addition to identifying weaknesses, this laboratory
involved implementing and testing countermeasures that
preserve legitimate cryptographic functionality while
preventing the demonstrated vulnerabilities.

## Ethical Scope and Attribution

All experiments were conducted in authorized academic
laboratory environments using intentionally vulnerable
implementations, simulated services, and supplied
test data.

This case study summarizes my academic work completed
for the Modern Cryptography course at Korea University.

Restricted course materials, private keys, laboratory
flags, and complete assignment solutions are not
redistributed.


### Performance Visualization

![RSA-CRT Performance Benchmark](../assets/lab03/rsa-crt-benchmark.png)

The CRT-based implementation achieved a 3.316x speedup
for 2048-bit RSA and a 3.886x speedup for 3072-bit RSA
compared with direct modular exponentiation.

These results demonstrate the performance advantages
of mathematical optimization in public-key cryptography
while preserving correct decryption behavior.


### Vulnerability Remediation Visualization

![RSA-PSS Signature Verification](../assets/lab03/rsa-pss-verification.png)

The vulnerable implementation exhibited fail-open
behavior, allowing updates to be accepted under
certain signature verification failure conditions.

The corrected implementation enforces a fail-closed
policy by accepting updates only when signature
verification explicitly succeeds.

This demonstrates the importance of secure error
handling and application-level verification logic
in cryptographic systems.

