# PQC Deprecation Timeline

Machine-readable timeline of the NIST post-quantum cryptography transition: which
public-key algorithms are deprecated and when, and what replaces them.

Source of truth: **NIST IR 8547**, *Transition to Post-Quantum Cryptography Standards*
(final, October 27, 2026).

## Key facts

- Every quantum-vulnerable public-key algorithm is deprecated after 2030 and disallowed after 2035.
- This covers RSA, ECDSA, EdDSA, DH and MQV at every approved security strength of 112 bits and higher.
- Deprecated means usable at the data owner's risk; disallowed means no longer approved for protecting data.
- Replacements: ML-KEM (FIPS 203) for key establishment, ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for signatures.
- Symmetric algorithms (AES, SHA-2, SHA-3, Ascon) do not need replacement.
- ML-KEM-768 is the recommended default parameter set.

## Data

| File | Format |
| --- | --- |
| [`data/deprecations.json`](data/deprecations.json) | JSON, grouped tables with metadata |
| [`data/deprecations.csv`](data/deprecations.csv) | Flat CSV, one row per algorithm |

## Tables

### Table

| Algorithm family | Parameter strength | Examples | Status |
|---|---|---|---|
| ECDSA | 112-bit | P-224 | Deprecated 2030 Disallowed 2035 |
| ECDSA | ≥ 128-bit | P-256, P-384, P-521 | Deprecated 2030 Disallowed 2035 |
| EdDSA | ≥ 128-bit | Ed25519, Ed448 | Deprecated 2030 Disallowed 2035 |
| RSA | 112-bit | RSA-2048 | Deprecated 2030 Disallowed 2035 |
| RSA | ≥ 128-bit | RSA-3072, RSA-4096 | Deprecated 2030 Disallowed 2035 |

### Table

| Scheme | Parameter strength | Examples | Status |
|---|---|---|---|
| Finite-field DH & MQV | 112-bit | DH-2048 | Deprecated 2030 Disallowed 2035 |
| Finite-field DH & MQV | ≥ 128-bit | DH-3072+ | Deprecated 2030 Disallowed 2035 |
| Elliptic-curve DH & MQV | 112-bit | ECDH P-224 | Deprecated 2030 Disallowed 2035 |
| Elliptic-curve DH & MQV | ≥ 128-bit | ECDH P-256, P-384 | Deprecated 2030 Disallowed 2035 |
| RSA key establishment | 112-bit | RSA-2048 | Deprecated 2030 Disallowed 2035 |
| RSA key establishment | ≥ 128-bit | RSA-3072+ | Deprecated 2030 Disallowed 2035 |

### Table

| Category | Examples | Status |
|---|---|---|
| Symmetric encryption | AES-128/192/256 | No replacement needed |
| Hash functions | SHA-2, SHA-3 | No replacement needed |
| AEAD / XOF | Ascon | No replacement needed |
| 112-bit symmetric standards | (legacy) | Disallowed 2030 |
| SHA-1 in FIPS modules | SHA-1 | Already disallowed |
## Live reference

Full explanations, per-algorithm pages and a migration checklist:
**<https://pqcmigration.online/>**

## Citation

> NIST IR 8547, *Transition to Post-Quantum Cryptography Standards* (final, October 27, 2026).
> Structured dataset maintained at <https://pqcmigration.online/data/deprecations.json>.

## License

CC0 1.0 Universal — public domain dedication. Use it freely, no attribution required.
