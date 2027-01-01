# cose

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cose/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cose/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cose@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/cose/](https://blood-libs.github.io/cose/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.469 ms | 0.689 ms | **Blood 1.47× faster** |
| WASM32 `Oz` gz | 33.9 KiB | 53.1 KiB | -36% |
| Native ELF / RSS | 306.5 KiB / 1984 KiB | 444.4 KiB / 2256 KiB | -31% ELF |
| LLVM Tests | 28/28 passed (2.65s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of **RFC 9052 / RFC 9053 COSE (CBOR Object Signing and Encryption)**, **RFC 9679 COSE Key Thumbprints**, **RFC 9360 `x5chain`**, and **W3C WebAuthn / FIDO2 `AuthenticatorData`**, inspired by [`google/coset`](https://github.com/google/coset).

- **`caps: []`, `0 unsafe`, zero I/O** — built strictly on Blood `std` (`std.crypto.{ed25519, hmac, aes_gcm, chacha20_poly1305, sha256, ct}`, `std.bytes`, `std.enc`) and official Blood `pkg/cbor` (`caps: []`). Runs natively on LLVM, in the Blood BIR VM, and on freestanding `wasm32-unknown-unknown`.
- **Real built-in cryptography + pluggable callbacks:**
  - **Signing (`COSE_Sign1` Tag 18, `COSE_Sign` Tag 98):** built-in RFC 8032 **Ed25519 (`EdDSA` / `Ed25519`)** + generic `sign_with` / `verify_with` callbacks (embedded and detached payloads) for ES256/ES384/ES512/PS256/RS256/HSMs.
  - **MAC (`COSE_Mac0` Tag 17, `COSE_Mac` Tag 97):** built-in constant-time **HMAC-SHA-256 (`HMAC_256_64`, `HMAC_256_256`)**, **HMAC-SHA-384 (`HMAC_384_384`)**, and **HMAC-SHA-512 (`HMAC_512_512`)** + generic callbacks.
  - **AEAD Encryption (`COSE_Encrypt0` Tag 16, `COSE_Encrypt` Tag 96, `COSE_Recipient`):** built-in **`A128GCM`**, **`A256GCM`**, and **`ChaCha20Poly1305`** + generic callbacks.
- **Strict RFC 9052 security guarantees:**
  - `ProtectedHeader` preserves exact raw wire `bstr` bytes verbatim (`original_data`) so `Sig_structure` / `MAC_structure` / `Enc_structure` verify non-canonical headers without re-encoding.
  - Rejects duplicate map keys, overlapping header labels across protected & unprotected buckets, `crit` in unprotected headers, simultaneous `iv` + `partial_iv`, missing/unknown critical headers (`validate_critical_headers`), wrong/missing CBOR tags, and trailing bytes.
- **RFC 9679 COSE Key Thumbprints & W3C WebAuthn / FIDO2:**
  - Deterministic CBOR SHA-256 thumbprints (`CoseKey.thumbprint_sha256`, `thumbprint_uri_sha256`) matching the official RFC 9679 §5.4 vector.
  - Complete `AuthenticatorData` parser/encoder with `UP`/`UV`/`BE`/`BS`/`AT`/`ED` flags, `AttestedCredentialData`, embedded `COSE_Key`, CBOR extensions, constant-time `verify_rp_id`, and `verify_webauthn_assertion_ed25519`.

> **Security notice:** Underlying cryptographic primitives come from Blood `std.crypto`, which is currently pre-alpha and unaudited. For high-assurance production deployments, wire audited primitives via `sign_with` / `verify_with` / `create_with` / `encrypt_with` / `decrypt_with`.

## Installation

```sh
blood pkg add github:Blood-Libs/cose@v0.1.0
```

## Quick Start

### `COSE_Sign1` with Ed25519 (`EdDSA`, Tag 18)

```blood
let seed: [u8; 32] = ...
let priv_key: cose.CoseKey = cose.CoseKey.new_ed25519_private(seed)
let pub_key: cose.CoseKey = cose.CoseKey.new_ed25519_public(priv_key.ed25519_public_key()?)
let aad: [u8; 0] = []

let msg: cose.CoseSign1 = cose.CoseSign1.sign_ed25519_with_key(
    cose.Header.new().with_alg(.EdDSA),
    cose.Header.new().with_key_id(std.bytes.of_str("key-1")),
    .Some(std.bytes.of_str("This is the content.")),
    aad,
    priv_key,
)?

let wire: Vec<u8> = msg.encode_tagged()?
let parsed: cose.CoseSign1 = cose.CoseSign1.decode_tagged(wire.view_of())?
parsed.verify_ed25519_with_key(aad, pub_key)?
```

### `COSE_Mac0` with Constant-Time HMAC-SHA-256 (Tag 17)

```blood
let key: [u8; 32] = ...
let aad: [u8; 0] = []

let mac: cose.CoseMac0 = cose.CoseMac0.create_hmac(
    cose.Header.new().with_alg(.HMAC_256_256),
    cose.Header.new(),
    std.bytes.of_str("authenticated payload"),
    aad,
    .HMAC_256_256,
    key[0..32],
)?

let wire: Vec<u8> = mac.encode_tagged()?
let parsed: cose.CoseMac0 = cose.CoseMac0.decode_tagged(wire.view_of())?
parsed.verify_hmac(aad, key[0..32])?
```

### `COSE_Encrypt0` with AES-256-GCM (Tag 16)

```blood
let key: [u8; 32] = ...
let iv: [u8; 12] = ...
let aad: Vec<u8> = std.bytes.of_str("context-aad")

let enc: cose.CoseEncrypt0 = cose.CoseEncrypt0.encrypt_aead(
    cose.Header.new().with_alg(.A256GCM),
    cose.Header.new(),
    std.bytes.of_str("secret message").view_of(),
    aad.view_of(),
    .A256GCM,
    key[0..32],
    iv[0..12],
)?

let wire: Vec<u8> = enc.encode_tagged()?
let parsed: cose.CoseEncrypt0 = cose.CoseEncrypt0.decode_tagged(wire.view_of())?
let plaintext: Vec<u8> = parsed.decrypt_aead(aad.view_of(), key[0..32])?
```

### `COSE_Key` & RFC 9679 Key Thumbprint

```blood
let key: cose.CoseKey = cose.CoseKey.new_ec2_public(.P256, x_bytes, y_bytes)
let sha256_tp: [u8; 32] = key.thumbprint_sha256()?
let urn: str = key.thumbprint_uri_sha256()? // "urn:ietf:params:oauth:ckt:sha-256:..."
```

### WebAuthn / FIDO2 `AuthenticatorData`

```blood
let auth: cose.AuthenticatorData = cose.AuthenticatorData.parse(raw_auth_data)?
assert auth.verify_rp_id("example.com")
assert auth.flags.user_present()

if auth.attested_credential_data is .Some(acd) {
    let pub_key: cose.CoseKey = acd.credential_public_key
    cose.verify_webauthn_assertion_ed25519(assertion_auth_bytes, client_data_json, sig, pub_key)?
}
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `CoseError` enum + `CoseError.format` |
| `iana.blood` | IANA COSE registries (`Algorithm`, `HeaderParameter`, `KeyType`, `EllipticCurve`, `KeyOperation`, `CborTag`), parameter label constants, `Label` (RFC 8949 / RFC 7049 ordering), `ContentType` |
| `header.blood` | `Header`, `ProtectedHeader` (verbatim raw wire preservation), `X5Chain` (RFC 9360), counter-signature helpers, cross-bucket duplicate detection, and `crit` validation |
| `key.blood` | `CoseKey`, `CoseKeySet`, OKP/EC2/Symmetric/RSA constructors & extractors, SEC1 point codec, canonicalization, and RFC 9679 COSE Key Thumbprints |
| `sign.blood` | `Sig_structure`, `CoseSignature`, `CoseSign1` (Tag 18), `CoseSign` (Tag 98), built-in Ed25519 (`EdDSA`) signing/verification, detached payload mode, and pluggable callbacks |
| `mac.blood` | `MAC_structure`, `CoseMac0` (Tag 17), `CoseMac` (Tag 97), built-in constant-time HMAC (`HMAC_256_64/256`, `HMAC_384_384`, `HMAC_512_512`), and pluggable callbacks |
| `encrypt.blood` | `Enc_structure`, `CoseRecipient`, `CoseEncrypt0` (Tag 16), `CoseEncrypt` (Tag 96), built-in AEAD (`A128GCM`, `A256GCM`, `ChaCha20Poly1305`), and pluggable callbacks |
| `webauthn.blood` | W3C WebAuthn / FIDO2 `AuthenticatorData`, `AuthenticatorFlags`, `AttestedCredentialData`, RP ID verification, and Ed25519 assertion verification |

## Parity & Coverage vs `google/coset`

| Area | `google/coset` | `cose` (Blood `v0.1.0`) | Notes |
|---|---|---|---|
| IANA Registries (`Algorithm`, `HeaderParameter`, `KeyType`, `EllipticCurve`, `KeyOperation`, `CborTag`) | Full | Core + common RFC 9052/9053/9864 + `Algorithm.Custom(i64)` | Forward-compatible via `Custom(i64)` |
| `Header` & `ProtectedHeader` (verbatim `original_data`, `x5chain`, `crit`, cross-bucket dup check) | Full | Full (strict cross-bucket overlap & `crit` validation) | Rejects overlapping protected/unprotected labels by default |
| `COSE_Key` & `COSE_KeySet` + SEC1 + Canonicalization | Full | Full + RFC 9679 Thumbprints | Adds OKP/EC2/Symmetric/RSA extractors & RFC 9679 |
| `COSE_Sign1` / `COSE_Sign` / `COSE_Signature` / `Sig_structure` | Wire + callbacks | Wire + callbacks + built-in RFC 8032 Ed25519 | Embedded & detached payloads |
| `COSE_Mac0` / `COSE_Mac` / `MAC_structure` | Wire + callbacks | Wire + callbacks + built-in constant-time HMAC-256/384/512 | Supports `HMAC_256_64`, `HMAC_256_256`, `HMAC_384_384`, `HMAC_512_512` |
| `COSE_Encrypt0` / `COSE_Encrypt` / `COSE_Recipient` / `Enc_structure` | Wire + callbacks | Wire + callbacks + built-in `A128GCM`, `A256GCM`, `ChaCha20Poly1305` | Nested `CoseRecipient` supported |
| `CWT` Claims Set (`cwt::ClaimsSet`, Tag 61) & KDF `Context` (`PartyInfo`) | Present | Planned for v0.2 | `TAG_CWT = 61` constant provided; CBOR payload accessible directly |
| WebAuthn / FIDO2 `AuthenticatorData` | Not in coset | Included (`webauthn.blood`) | Full parser/encoder + embedded `COSE_Key` + Ed25519 assertion verification |

## Known Limitations

- Built-in signing supports Ed25519 (`EdDSA` / `Ed25519`); ECDSA (`ES256`/`ES384`/`ES512`) and RSA (`PS256`/`RS256`) are supported via pluggable `sign_with` / `verify_with` callbacks (Blood `std.crypto` does not yet include NIST P-256/384/521 or RSA).
- Built-in AEAD supports `A128GCM`, `A256GCM`, and `ChaCha20Poly1305`; `A192GCM` and AES-CCM variants are supported via `encrypt_with` / `decrypt_with` callbacks.
- `CoseKey` uses integer IANA `kty` and `key_ops` (string-typed `kty`/`key_ops` are not modeled).
- CWT (`ClaimsSet` typed struct, RFC 8392) and COSE KDF `COSE_KDF_Context` helpers are planned for a future release.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `coset` 0.4.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`3475194815440493968`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 75-cose Benchmark Workload (RFC 9052 / RFC 9053 COSE Decode, Sig/MAC TBS Structure & Canonical Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.469 ms/call | 0.689 ms/call | **Blood 1.47× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1984 KiB | 2256 KiB | -12% |
| **Native ELF binary** (stripped release) | 306.5 KiB | 444.4 KiB | -31% |
| **Release build time** (cold) | 7.0s | 9.7s | 1.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.971 ms/call | 0.944 ms/call | Rust 1.03× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 176.7 KiB / **52.6 KiB** | 168.7 KiB / 60.4 KiB | -13% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 79.6 KiB / **33.9 KiB** | 124.7 KiB / 53.1 KiB | -36% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (2.65s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.47× faster natively** (`0.469 ms` vs `0.689 ms`) and Rust leads **1.03×** in WASM32 (-36% `Oz` gz), with `0 unsafe`, `caps: []`, -31% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `google/coset` attribution and RFC specifications.
