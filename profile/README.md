<p align="center">
  <a href="https://quantumnode.com.co">
    <img src="https://raw.githubusercontent.com/QuantumNode-Labs/.github/main/profile/assets/quantumnode-banner.png" alt="QuantumNode Labs — Cryptographic Infrastructure and Security Assurance" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://quantumnode.com.co"><strong>quantumnode.com.co</strong></a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://github.com/QuantumNode-Labs/CrypShift">CrypShift PQC SDK</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="mailto:contact@quantumnode.com.co">Audit &amp; Advisory Inquiries</a>
</p>

---

### Independent Security Assurance &amp; Advisory

**QuantumNode Labs** engineers memory-safe **Post-Quantum Cryptography (NIST FIPS 203 / 204)** infrastructure and conducts manual, line-by-line cryptographic, Zero-Knowledge, and smart contract audits for financial institutions, regulated enterprises, and distributed ledger protocols.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 &middot; Cryptographic &amp; PQC Audits</strong><br />
      <sub>Constant-time and side-channel analysis, NIST FIPS 203 (<code>ML-KEM</code>) &amp; FIPS 204 (<code>ML-DSA</code>), hybrid combiners, X.509/PKI, RFC 7515/7516 JOSE/JWT libraries, and FIPS 140-3 module boundaries.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>02 &middot; PQC Readiness &amp; CBOM Governance</strong><br />
      <sub>Automated Cryptography Bill of Materials (<code>CycloneDX 1.6</code>) discovery, RSA/ECC deprecation roadmaps (CNSA 2.0, NIST IR 8547, DORA, PCI-DSS), and zero-downtime hybrid PQC rollouts.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 &middot; Zero-Knowledge Verification</strong><br />
      <sub>Arithmetic circuit soundness and under-constrained witness analysis across <code>Noir</code>, <code>Circom</code>, <code>Groth16</code>, and <code>BLS12-381</code> / <code>BN254</code> pairing constructions.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>04 &middot; Smart Contract &amp; L2 Assurance</strong><br />
      <sub>Stateful invariant fuzzing, economic threat modeling, and adversarial review of settlement contracts, shielded custody vaults, and Layer-2 infrastructure.</sub>
    </td>
  </tr>
</table>

> **Institutional Audit Scoping &amp; PQC Migration:** [contact@quantumnode.com.co](mailto:contact@quantumnode.com.co) &nbsp;&middot;&nbsp; *Threat Modeling &rarr; Manual Review &amp; Differential Fuzzing &rarr; Fix Verification &amp; Signed Report*

---

### Flagship Open-Source Infrastructure

| Repository | Domain | Architecture &amp; Coverage |
| :--- | :--- | :--- |
| **[CrypShift](https://github.com/QuantumNode-Labs/CrypShift)** | Post-Quantum Crypto-Agility | `#![forbid(unsafe_code)]` Rust core (`aws-lc-rs` &amp; `RustCrypto`, opt-in FIPS 140-3 profile), Shift-Left policy engine, zero-downtime `KemKeySet` / `SigningKeySet` key rotation, `STREAM` AEAD, legacy RSA/ECDSA transition gates, `CycloneDX 1.6` CBOM CLI, and bindings for **Python, Node.js/TS, Go, C/C++, and WASM**. |

---

### Coordinated Vulnerability Disclosures (NIST NVD)

Selected vulnerabilities discovered and responsibly disclosed by QuantumNode Labs researchers across production authentication, JOSE/JWT, PKI timestamping, and RPC infrastructure:

| NVD Identifier | Severity | Package | Specification / Domain |
| :--- | :--- | :--- | :--- |
| [CVE-2026-27962](https://nvd.nist.gov/vuln/detail/CVE-2026-27962) | **Critical** | `authlib` | OAuth 2.0 / JOSE Cryptographic Authentication |
| [CVE-2026-32871](https://nvd.nist.gov/vuln/detail/CVE-2026-32871) | **Critical** | `fastmcp` | Protocol Transport &amp; Access Control |
| [CVE-2026-27932](https://nvd.nist.gov/vuln/detail/CVE-2026-27932) | **High** | `joserfc` | RFC 7515 / RFC 7516 JWS &amp; JWE Cryptography |
| [CVE-2026-28498](https://nvd.nist.gov/vuln/detail/CVE-2026-28498) | **High** | `authlib` | OpenID Connect / Token Verification |
| [CVE-2026-28490](https://nvd.nist.gov/vuln/detail/CVE-2026-28490) | **High** | `authlib` | Cryptographic Session Integrity |
| [CVE-2026-33175](https://nvd.nist.gov/vuln/detail/CVE-2026-33175) | **High** | `oauthenticator` | Federated Identity Authentication |
| [CVE-2025-68130](https://nvd.nist.gov/vuln/detail/CVE-2025-68130) | **High** | `@trpc/server` | TypeScript RPC Server Infrastructure |
| [CVE-2026-33753](https://nvd.nist.gov/vuln/detail/CVE-2026-33753) | Moderate | `rfc3161-client` | RFC 3161 Internet X.509 PKI Time-Stamp Protocol |
| [CVE-2026-33314](https://nvd.nist.gov/vuln/detail/CVE-2026-33314) | Moderate | `pyload-ng` | Application Security |

---

<sub><strong>Assurance Baseline:</strong> <code>#![forbid(unsafe_code)]</code> Rust &middot; <code>ZeroizeOnDrop</code> Secret Scrubbing &middot; Cross-Backend Differential Fuzzing (<code>aws-lc-rs</code> vs. <code>RustCrypto</code>) &middot; C2SP Wycheproof &amp; NIST FIPS 203/204 KATs &middot; C-ABI <code>ASan</code> / <code>UBSan</code></sub>
