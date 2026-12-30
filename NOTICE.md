# Third-Party Notices and Attribution

This package (`cose`) is an independent, clean-room implementation of RFC 9052 / RFC 9053 COSE
(CBOR Object Signing and Encryption), RFC 9679 COSE Key Thumbprints, RFC 9360 `x5chain` headers,
and W3C WebAuthn / FIDO2 `AuthenticatorData` helpers written in pure Blood `v0.0.26` (`caps: []`,
zero `unsafe`, zero OS/network/disk I/O, built on Blood `std` and official Blood `pkg/cbor`,
compatible with native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `google/coset`
- **Repository:** <https://github.com/google/coset>
- **Commit studied:** `5ba420885d52eac3ef701743276ddfb9be6fe003`
- **Original License:** Apache-2.0
- **Original Copyright:**
  - Copyright 2021 Google LLC

IANA registry enumerations, `ProtectedHeader` verbatim byte preservation semantics, SEC1 EC2
point conversion, CBOR canonical ordering rules, and RFC 8152 wire test vectors were studied
from `google/coset` and re-implemented idiomatically in pure Blood with built-in Ed25519, HMAC,
AEAD (AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305), RFC 9679 thumbprints, and WebAuthn helpers.

## Specifications Implemented

- **RFC 9052** (obsoletes RFC 8152) — CBOR Object Signing and Encryption (COSE): Structures and Process (`COSE_Sign1`, `COSE_Sign`, `COSE_Signature`, `COSE_Mac0`, `COSE_Mac`, `COSE_Encrypt0`, `COSE_Encrypt`, `COSE_Recipient`, `COSE_Key`, `COSE_KeySet`, `Sig_structure`, `MAC_structure`, `Enc_structure`, header bucket rules, and `crit` headers).
- **RFC 9053** — CBOR Object Signing and Encryption (COSE): Initial Algorithms (`EdDSA`, `ES256`/`ES384`/`ES512`, `HMAC_256_64`, `HMAC_256_256`, `HMAC_384_384`, `HMAC_512_512`, `A128GCM`, `A192GCM`, `A256GCM`, `ChaCha20Poly1305`, `Direct`, key wrap & ECDH identifiers).
- **RFC 9679** — CBOR Object Signing and Encryption (COSE) Key Thumbprint (`thumbprint_cbor`, `thumbprint_sha256`, `thumbprint_uri_sha256`).
- **RFC 9360** — CBOR Object Signing and Encryption (COSE): Header Parameters for Carrying and Referencing X.509 Certificates (`x5chain`).
- **RFC 8949** — Concise Binary Object Representation (CBOR) Core Deterministic Encoding (§4.2).
- **RFC 8032** — Edwards-Curve Digital Signature Algorithm (EdDSA / Ed25519).
- **W3C WebAuthn Level 2 / Level 3 & FIDO2** — `AuthenticatorData`, `AttestedCredentialData`, embedded `COSE_Key`, CBOR extensions, RP ID hash verification, and Ed25519 assertion verification.
