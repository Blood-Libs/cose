# Changelog

All notable changes to `cose` (Blood) are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **IANA COSE Registries & Common Types (`iana.blood`, `error.blood`):**
  - Typed `@derive(Copy, Eq, Show)` enums and `i64`/`u64` conversions for `Algorithm` (`EdDSA`, `Ed25519`, `ES256`, `ES384`, `ES512`, `PS256`, `RS256`, `HMAC_256_64`, `HMAC_256_256`, `HMAC_384_384`, `HMAC_512_512`, `A128GCM`, `A192GCM`, `A256GCM`, `ChaCha20Poly1305`, `Direct`, key wrap, ECDH, AES-CCM/AES-MAC, and `Custom(i64)`), `HeaderParameter`, `KeyType`, `EllipticCurve`, `KeyOperation`, and `CborTag` (`16`, `17`, `18`, `19`, `61`, `96`, `97`, `98`).
  - `Label` (`Int(i64)` / `Text(str)`) with RFC 8949 §4.2.1 Core Deterministic and RFC 7049 §3.9 length-first comparators, plus validated `ContentType`.
- **COSE Headers & Strict Bucket Validation (`header.blood`):**
  - `Header`, `ProtectedHeader` with verbatim wire `original_data` preservation (accepting non-canonical protected headers such as `41a0`, `b800`, and unsorted maps without re-encoding during verification), `X5Chain` (RFC 9360), and V1 counter-signature helpers.
  - Strict cross-bucket duplicate parameter detection (`validate_header_buckets`), `crit` unprotected prohibition, `iv`/`partial_iv` mutual exclusion, and RFC 9052 §3.1 critical header verification (`validate_critical_headers`).
- **`COSE_Key`, `COSE_KeySet` & RFC 9679 Thumbprints (`key.blood`):**
  - Ergonomic constructors and extractors for `OKP` (Ed25519 with automatic RFC 8032 public-key derivation), `EC2` (P-256/P-384/P-521/secp256k1 + SEC1 compressed/uncompressed conversion), `Symmetric`, and `RSA`.
  - `CoseKeySet` with `find_by_kid` lookup and CBOR encode/decode.
  - RFC 9679 COSE Key Thumbprint (`thumbprint_cbor`, `thumbprint_sha256`, `thumbprint_uri_sha256`) over RFC 8949 §4.2 Core Deterministic CBOR.
- **COSE Signing, MAC & Encryption Envelopes (`sign.blood`, `mac.blood`, `encrypt.blood`):**
  - `CoseSign1` (Tag 18 & untagged), `CoseSign` (Tag 98 & untagged), `CoseSignature`, and `Sig_structure` with built-in RFC 8032 Ed25519 signing/verification (embedded & detached payloads) and generic `sign_with` / `verify_with` callbacks.
  - `CoseMac0` (Tag 17 & untagged), `CoseMac` (Tag 97 & untagged), and `MAC_structure` with built-in constant-time `HMAC_256_64`, `HMAC_256_256`, `HMAC_384_384`, and `HMAC_512_512` plus generic callbacks.
  - `CoseEncrypt0` (Tag 16 & untagged), `CoseEncrypt` (Tag 96 & untagged), `CoseRecipient` (including nested recipients), and `Enc_structure` with built-in `A128GCM`, `A256GCM`, and `ChaCha20Poly1305` AEAD plus generic callbacks.
- **W3C WebAuthn / FIDO2 Helper (`webauthn.blood`):**
  - `AuthenticatorData` & `AttestedCredentialData` parser and encoder (`rp_id_hash`, `UP`/`UV`/`BE`/`BS`/`AT`/`ED` flags, `sign_count`, `aaguid`, `credential_id`, embedded `CoseKey`, and CBOR extensions), constant-time `verify_rp_id`, and `verify_webauthn_assertion_ed25519`.
- **Verification & Compliance:**
  - 28 test suites (including 5 seeded `std.Tape` property/fuzz tests) verifying RFC 8152 / RFC 9052 / RFC 9679 / OpenSSL cross-checked crypto vectors, WebAuthn flows, and trap-free fuzzing over arbitrary bytes.
  - `caps: []`, `0 unsafe`, `0 extern service`, Apache-2.0 `LICENSE`, `NOTICE.md`, and GitHub Actions CI workflow.
