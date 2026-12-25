<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/QuantumNode-Labs/.github/main/profile/assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/QuantumNode-Labs/.github/main/profile/assets/header-light.svg">
  <img alt="QuantumNode Labs — Applied Cryptography and Independent Security Assurance" src="https://raw.githubusercontent.com/QuantumNode-Labs/.github/main/profile/assets/header-light.svg" width="100%">
</picture>

<p align="left">
  <a href="https://quantumnode.com.co">Official Website</a> &nbsp;|&nbsp;
  <a href="https://github.com/QuantumNode-Labs/CrypShift">CrypShift PQC SDK</a> &nbsp;|&nbsp;
  <a href="mailto:contact@quantumnode.com.co">Security Assurance &amp; Audit Inquiries</a>
</p>

---

## Overview

**QuantumNode Labs** is an applied cryptography engineering and independent security assurance organization. We develop memory-safe **Post-Quantum Cryptography (PQC)** migration infrastructure and conduct formal code and protocol assessments for financial institutions, regulated enterprises, and distributed ledger systems.

Our engineering and advisory practices align with **NIST FIPS 203 (`ML-KEM`)**, **NIST FIPS 204 (`ML-DSA`)**, **NSA CNSA 2.0**, **NIST IR 8547**, and **CycloneDX 1.6 Cryptography Bill of Materials (CBOM)** governance mandates.

---

## Independent Security Assurance & Advisory

We execute manual, line-by-line cryptographic and systems audits backed by differential fuzzing and formal invariant verification:

| Practice Area | Scope & Standards Covered |
| :--- | :--- |
| **Cryptographic & PQC Implementation Audits** | Constant-time and side-channel review, NIST FIPS 203/204 primitives, hybrid KEM/Signature combiners, X.509/PKI, RFC 7515/7516 JOSE/JWT implementations, and FIPS 140-3 module boundaries. |
| **Post-Quantum Readiness & CBOM Governance** | Automated cryptographic inventory discovery (`CycloneDX 1.6`), RSA/ECC deprecation roadmaps (NIST IR 8547 / DORA / PCI-DSS), and zero-downtime hybrid PQC rollout architecture. |
| **Zero-Knowledge & Protocol Verification** | Arithmetic circuit soundness and under-constrained witness analysis across `Noir`, `Circom`, `Groth16`, and `BLS12-381` / `BN254` pairing constructions. |
| **Smart Contract & Distributed Systems Audits** | Stateful invariant testing, economic threat modeling, and adversarial review of settlement contracts, custody vaults, and Layer-2 infrastructure. |

**Engagement Lifecycle:** `1. Architecture & Threat Model Scoping` -> `2. Manual Review & Differential Fuzzing` -> `3. Remediation Verification & Executive Assurance Report`.

For institutional audit scoping or Post-Quantum migration engagements: **[contact@quantumnode.com.co](mailto:contact@quantumnode.com.co)**

---

## Open-Source Engineering

| Repository | Classification | Technical Scope |
| :--- | :--- | :--- |
| **[CrypShift](https://github.com/QuantumNode-Labs/CrypShift)** | Post-Quantum Crypto-Agility SDK | `#![forbid(unsafe_code)]` Rust core (`aws-lc-rs` / `RustCrypto`, opt-in FIPS 140-3 build path), declarative policy enforcement, zero-downtime `KemKeySet` / `SigningKeySet` rollover, legacy RSA/ECDSA transition gates, `CycloneDX 1.6` CBOM CLI, and native bindings for Python, Node.js/TypeScript, Go, C/C++, and WebAssembly. |

---

## Coordinated Vulnerability Disclosures (NIST NVD)

Selected vulnerabilities discovered and responsibly disclosed by QuantumNode Labs researchers across production authentication, JOSE/JWT, PKI timestamping, and RPC infrastructure:

| NVD Identifier | Severity | Package | Specification / Domain |
| :--- | :--- | :--- | :--- |
| [CVE-2026-27962](https://nvd.nist.gov/vuln/detail/CVE-2026-27962) | Critical | `authlib` | OAuth 2.0 / JOSE Cryptographic Authentication |
| [CVE-2026-32871](https://nvd.nist.gov/vuln/detail/CVE-2026-32871) | Critical | `fastmcp` | Protocol Transport & Access Control |
| [CVE-2026-27932](https://nvd.nist.gov/vuln/detail/CVE-2026-27932) | High | `joserfc` | RFC 7515 / RFC 7516 JWS & JWE Cryptography |
| [CVE-2026-28498](https://nvd.nist.gov/vuln/detail/CVE-2026-28498) | High | `authlib` | OpenID Connect / Token Verification |
| [CVE-2026-28490](https://nvd.nist.gov/vuln/detail/CVE-2026-28490) | High | `authlib` | Cryptographic Session Integrity |
| [CVE-2026-33175](https://nvd.nist.gov/vuln/detail/CVE-2026-33175) | High | `oauthenticator` | Federated Identity Authentication |
| [CVE-2025-68130](https://nvd.nist.gov/vuln/detail/CVE-2025-68130) | High | `@trpc/server` | TypeScript RPC Server Infrastructure |
| [CVE-2026-33753](https://nvd.nist.gov/vuln/detail/CVE-2026-33753) | Moderate | `rfc3161-client` | RFC 3161 Internet X.509 PKI Time-Stamp Protocol |
| [CVE-2026-33314](https://nvd.nist.gov/vuln/detail/CVE-2026-33314) | Moderate | `pyload-ng` | Application Security |

---

## Engineering Assurance Standards

- **Memory & Type Safety:** Strict `#![forbid(unsafe_code)]` enforcement across pure-Rust cryptographic crates, deterministic `ZeroizeOnDrop` memory scrubbing, and `ASan` / `UBSan` verification across C-ABI boundaries.
- **Continuous Differential Verification:** Cross-provider equivalence testing (`aws-lc-rs` vs. `RustCrypto`), official C2SP Wycheproof and NIST FIPS 203/204 Known-Answer Test (KAT) suites, and `cargo-audit` supply-chain gates.
- **Standards-Only Primitives:** Zero unvetted custom cryptographic algorithms.

---

Copyright (c) 2026 QuantumNode Labs · [quantumnode.com.co](https://quantumnode.com.co) · [contact@quantumnode.com.co](mailto:contact@quantumnode.com.co)
