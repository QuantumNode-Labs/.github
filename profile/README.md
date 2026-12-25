<img src="https://raw.githubusercontent.com/QuantumNode-Labs/.github/main/profile/assets/logo-quantumnode.png" alt="QuantumNode Labs" width="60" align="left" />

### QuantumNode Labs
**Applied Cryptography Engineering &amp; Independent Security Assurance**  
[quantumnode.com.co](https://quantumnode.com.co) &nbsp;·&nbsp; [CrypShift PQC SDK](https://github.com/QuantumNode-Labs/CrypShift) &nbsp;·&nbsp; [contact@quantumnode.com.co](mailto:contact@quantumnode.com.co)

<br clear="left" />

---

**QuantumNode Labs** develops memory-safe **Post-Quantum Cryptography (PQC)** migration infrastructure and conducts independent cryptographic, Zero-Knowledge, and smart contract security assessments for financial institutions, regulated enterprises, and distributed ledger protocols.

Our engineering and assurance practices align with **NIST FIPS 203 (`ML-KEM`)**, **NIST FIPS 204 (`ML-DSA`)**, **NSA CNSA 2.0**, **NIST IR 8547**, and **CycloneDX 1.6 Cryptography Bill of Materials (CBOM)** mandates.

### Independent Security Assurance &amp; Advisory

| Practice Area | Scope &amp; Standards Covered |
| :--- | :--- |
| **Cryptographic &amp; PQC Implementation Audits** | Constant-time and side-channel analysis, NIST FIPS 203/204 primitives, hybrid KEM/Signature combiners, X.509/PKI, RFC 7515/7516 JOSE/JWT libraries, and FIPS 140-3 module boundaries. |
| **Post-Quantum Readiness &amp; CBOM Governance** | Automated cryptographic inventory discovery (`CycloneDX 1.6`), RSA/ECC deprecation roadmaps (NIST IR 8547, DORA, PCI-DSS), and zero-downtime hybrid PQC rollout architecture. |
| **Zero-Knowledge &amp; Protocol Verification** | Arithmetic circuit soundness and under-constrained witness analysis across `Noir`, `Circom`, `Groth16`, and `BLS12-381` / `BN254` pairing constructions. |
| **Smart Contract &amp; Distributed Systems Audits** | Stateful invariant fuzzing, economic threat modeling, and manual line-by-line review of settlement contracts, custody vaults, and Layer-2 infrastructure. |

**Engagement Process:** Architecture &amp; Threat Modeling &rarr; Manual Code Review &amp; Differential Fuzzing &rarr; Fix Verification &amp; Assurance Report.  
**Audit &amp; Advisory Inquiries:** [contact@quantumnode.com.co](mailto:contact@quantumnode.com.co)

### Open-Source Infrastructure

| Repository | Domain | Technical Scope |
| :--- | :--- | :--- |
| **[CrypShift](https://github.com/QuantumNode-Labs/CrypShift)** | Post-Quantum Crypto-Agility | `#![forbid(unsafe_code)]` Rust core (`aws-lc-rs` and `RustCrypto`, opt-in FIPS 140-3 build profile), Shift-Left YAML/JSON policy engine, zero-downtime `KemKeySet` / `SigningKeySet` key rotation, legacy RSA/ECDSA transition gates, `CycloneDX 1.6` CBOM CLI, and native bindings for Python, Node.js/TypeScript, Go, C/C++, and WebAssembly. |

### Coordinated Vulnerability Disclosures (NIST NVD)

Selected vulnerabilities discovered and responsibly disclosed by QuantumNode Labs researchers in production authentication, JOSE/JWT, PKI timestamping, and RPC infrastructure:

| Advisory | Severity | Package | Specification / Domain |
| :--- | :--- | :--- | :--- |
| [CVE-2026-27962](https://nvd.nist.gov/vuln/detail/CVE-2026-27962) | Critical | `authlib` | OAuth 2.0 / JOSE Cryptographic Authentication |
| [CVE-2026-32871](https://nvd.nist.gov/vuln/detail/CVE-2026-32871) | Critical | `fastmcp` | Protocol Transport &amp; Access Control |
| [CVE-2026-27932](https://nvd.nist.gov/vuln/detail/CVE-2026-27932) | High | `joserfc` | RFC 7515 / RFC 7516 JWS &amp; JWE Cryptography |
| [CVE-2026-28498](https://nvd.nist.gov/vuln/detail/CVE-2026-28498) | High | `authlib` | OpenID Connect / Token Verification |
| [CVE-2026-28490](https://nvd.nist.gov/vuln/detail/CVE-2026-28490) | High | `authlib` | Cryptographic Session Integrity |
| [CVE-2026-33175](https://nvd.nist.gov/vuln/detail/CVE-2026-33175) | High | `oauthenticator` | Federated Identity Authentication |
| [CVE-2025-68130](https://nvd.nist.gov/vuln/detail/CVE-2025-68130) | High | `@trpc/server` | TypeScript RPC Server Infrastructure |
| [CVE-2026-33753](https://nvd.nist.gov/vuln/detail/CVE-2026-33753) | Moderate | `rfc3161-client` | RFC 3161 Internet X.509 PKI Time-Stamp Protocol |
| [CVE-2026-33314](https://nvd.nist.gov/vuln/detail/CVE-2026-33314) | Moderate | `pyload-ng` | Application Security |

### Engineering Standards

- **Memory Safety:** `#![forbid(unsafe_code)]` across pure-Rust cryptographic crates, `ZeroizeOnDrop` secret scrubbing, and `ASan` / `UBSan` C-ABI verification.
- **Differential Verification:** Cross-provider equivalence testing (`aws-lc-rs` vs. `RustCrypto`), official C2SP Wycheproof and NIST FIPS 203/204 KAT suites, and continuous `cargo-audit` supply-chain checks.
- **Standards-Only Cryptography:** Strictly vetted international standards — zero custom cryptographic primitives.
