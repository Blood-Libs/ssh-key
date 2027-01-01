# ssh_key

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ssh-key/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ssh-key/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ssh-key@v0.1.0 --name ssh_key`
> **Docs & Benchmarks:** [blood-libs.github.io/ssh-key/](https://blood-libs.github.io/ssh-key/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.039 ms | 0.069 ms | **Blood 1.78× faster** |
| WASM32 `Oz` gz | 19.8 KiB | 40.2 KiB | -51% |
| Native ELF / RSS | 207.0 KiB / 1660 KiB | 382.9 KiB / 1928 KiB | -46% ELF |
| LLVM Tests | 32/32 passed (0.98s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` library for **OpenSSH public keys, private keys, certificates (`PROTOCOL.certkeys`), SHA-256 / MD5 / SHA-512 fingerprints, `authorized_keys`, `known_hosts` (with real HMAC-SHA1 `|1|...` host verification), and RFC 4251 binary wire encoding**, inspired by [`RustCrypto/SSH`](https://github.com/RustCrypto/SSH).

- **`caps: []`, `0 unsafe`, `0` external dependencies** — built exclusively on Blood `std` (`std.bytes`, `std.enc`, `std.crypto.{sha256, md5, sha512, hmac, ed25519, ct}`). Runs natively on LLVM, in the Blood BIR VM, and on freestanding `wasm32-unknown-unknown`.
- **Zero-allocation hot paths** — `@derive(Copy)` `Reader` over `[u8]` with bounded sub-readers and anti-DoS length guards, plus `fingerprint_sha256_bytes` / `fingerprint_md5_bytes` / `format_md5_fingerprint_into` and constant-time `Fingerprint.ct_eq`, all verified under `@budget(max_heap_allocs: 0)`.
- **Real RFC 8032 Ed25519 & HMAC-SHA1 cryptography** — verifies and signs OpenSSH certificates with Ed25519 CAs (`Certificate.verify_ed25519`, `Certificate.sign_ed25519`), derives and validates Ed25519 keypairs (`Ed25519Keypair.from_seed`, `verify_seed`), and verifies hashed `|1|<salt>|<hash>` `known_hosts` entries via constant-time HMAC-SHA1.
- **Strict spec enforcement** — minimal RFC 4251 §5 `mpint` validation, exact Ed25519 (32B) and uncompressed SEC1 ECDSA P-256/384/521 (65B/97B/133B) checks, strictly increasing lexicographical certificate options, `<= 256` principals, CA-cannot-be-cert rule, and OpenSSH private key `checkint` + deterministic `1, 2, ..., k` padding verification.

## Installation

```sh
blood pkg add github:Blood-Libs/ssh-key@v0.1.0
```

## Quick Start

### Public Keys & Fingerprints (`PublicKey`, `Fingerprint`)

```blood
let key: ssh_key.PublicKey = ssh_key.PublicKey.from_openssh(
    "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILM+rvN+ot98qgEN796jTiQfZfG1KaT0PtFDJ/XFSqti user@example.com",
)?

assert key.algorithm() == .Ed25519
assert key.comment == "user@example.com"
assert key.fingerprint_sha256()?.to_str() == "SHA256:UCUiLr7Pjs9wFFJMDByLgc3NrtdU344OgUM45wZPcIQ"
assert key.fingerprint_md5()?.to_str() == "MD5:ae:6f:ba:1b:70:2c:ae:c7:5c:ab:6e:4d:5e:d4:c7:23"

// Constant-time fingerprint comparison
let expected: ssh_key.Fingerprint = ssh_key.Fingerprint.parse(
    "SHA256:UCUiLr7Pjs9wFFJMDByLgc3NrtdU344OgUM45wZPcIQ",
)?
assert key.fingerprint_sha256()?.ct_eq(expected)
```

### OpenSSH Certificates (`Certificate`)

```blood
let cert: ssh_key.Certificate = ssh_key.Certificate.from_openssh(cert_line)?

assert cert.cert_type.is_host()
assert cert.is_valid_at(1750000000u64)
assert cert.is_valid_principal("host.example.com")

// Verify RFC 8032 Ed25519 CA signature over exact signed TBS bytes (`cert.signed_data()`)
cert.verify_ed25519()?
```

### OpenSSH Private Keys (`PrivateKey`)

```blood
let priv_key: ssh_key.PrivateKey = ssh_key.PrivateKey.from_openssh(pem_text)?
assert !priv_key.is_encrypted()
assert priv_key.algorithm() == .Ed25519

if priv_key.key_data is .Ed25519(kp) {
    assert kp.verify_seed()
}

// Re-encode to canonical 70-column OpenSSH PEM & wipe secret material in place
let pem_out: str = priv_key.to_openssh()?
priv_key.wipe()
```

### `authorized_keys`

```blood
let entries: Vec<ssh_key.AuthorizedKeyEntry> = ssh_key.parse_authorized_keys(file_text)?
for entry in entries {
    if entry.has_flag("no-X11-forwarding") {
        let from_opt: Option<str> = entry.get_option("from")
        let _ = from_opt
    }
}
```

### `known_hosts` (Wildcards, Negation, `[host]:port` & Hashed `|1|...` HMAC-SHA1)

```blood
let entries: Vec<ssh_key.KnownHostEntry> = ssh_key.parse_known_hosts(known_hosts_text)?
for entry in entries {
    if entry.matches_host_port("192.0.2.1", 2222u16) {
        assert !entry.is_revoked()
    }
}
```

### RFC 4251 Wire Encoding (`Reader`, `Writer`, `Mpint`)

```blood
let w: ssh_key.Writer = ssh_key.Writer.with_capacity(64u64)
w.write_u32(0x29b7_f4aau32)
w.write_str("ssh-ed25519")?
w.write_mpint(ssh_key.Mpint.from_u64(65537u64))?
w.write_name_list(["ssh-ed25519", "rsa-sha2-512"])?

let r: ssh_key.Reader = ssh_key.Reader.new(w.as_bytes())
assert r.read_u32()? == 0x29b7_f4aau32
assert r.read_str()? == "ssh-ed25519"
assert r.read_mpint()? == ssh_key.Mpint.from_u64(65537u64)
let algs: Vec<str> = r.read_name_list()?
assert algs.len() == 2u64
r.finish()?
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `SshError` enum + human-readable `SshError.format` |
| `encoding.blood` | RFC 4251 §5 `@derive(Copy)` zero-alloc `Reader` (with anti-DoS `max_len` & bounded sub-readers), single-buffer `Writer` (with in-place `begin_prefixed`/`end_prefixed`), strict & lenient `Mpint`, and `name-list` |
| `algorithm.blood` | `Algorithm` (`Ed25519`, `Rsa` incl. RFC 8332 `rsa-sha2-256/512`, `Ecdsa`, `Dsa`, `SkEd25519`, `SkEcdsaSha2NistP256`, custom `Other`), certificate identifiers (`*-cert-v01@openssh.com`), `EcdsaCurve`, `HashAlg`, `Cipher`, `KdfAlg`, and `Kdf` |
| `fingerprint.blood` | `Fingerprint` (SHA-256, MD5, SHA-512), constant-time `ct_eq` / `std.Eq`, zero-alloc `fingerprint_*_bytes`, and strict `Fingerprint.parse` / `to_str` |
| `public.blood` | `PublicKey`, `KeyData`, key-specific structs (`Ed25519`, `Rsa`, `Ecdsa` strict uncompressed SEC1 65/97/133B, `Dsa`, `SkEd25519`, `SkEcdsaSha2NistP256`, `Opaque`), OpenSSH single-line & binary wire codecs |
| `certificate.blood` | `Certificate` (`PROTOCOL.certkeys`), `CertType`, `Signature`, exact TBS preservation (`signed_data()`), `is_valid_at`, `is_valid_principal`, sorted critical options & extensions, and RFC 8032 Ed25519 CA `verify_ed25519` / `sign_ed25519` |
| `private.blood` | `PrivateKey` (`PROTOCOL.key`), 70-column PEM armor codec, unencrypted keypair decode/encode with strict `checkint` & `1..=k` padding checks, lossless encrypted key preservation (AES-CBC/CTR/GCM, ChaCha20-Poly1305, 3DES + bcrypt KDF metadata), and `wipe()` |
| `authorized_keys.blood` | Multi-line `authorized_keys` parser/serializer with structured `AuthKeyOption` (`Flag` & `KeyValue`), quoted values with `\"` / `\\` escapes and embedded spaces/commas, and case-insensitive option lookups |
| `known_hosts.blood` | Multi-line `known_hosts` parser/serializer with `@cert-authority`/`@revoked` markers, iterative ReDoS-safe `*`/`?` globbing, `!negation`, `[host]:port`, and constant-time HMAC-SHA1 verification for `|1|<salt>|<hash>` |

## Parity Matrix vs Upstream `RustCrypto/SSH`

| Feature | `RustCrypto/SSH` (`ssh-encoding` + `ssh-key`) | `Blood-Libs/ssh-key` | Notes |
|---|---|---|---|
| RFC 4251 wire codec (`u8`, `bool`, `u32`, `u64`, `string`, `mpint`, `name-list`) | `Decoder` / `Writer` / `Mpint` | `Reader` (`@derive(Copy)`) / `Writer` / `Mpint` | Strict RFC 4251 §5 minimal `mpint` + lenient option; `@budget(max_heap_allocs: 0)` proven |
| Public keys (`Ed25519`, `RSA`, `ECDSA P-256/384/521`, `DSA`, `SK-*`, custom `Other`) | `PublicKey` / `KeyData` | `PublicKey` / `KeyData` | Exact OpenSSH & wire roundtrip on all upstream fixtures; strict uncompressed SEC1 lengths |
| Fingerprints (`SHA256`, `MD5`, `SHA512`) | `Fingerprint` (SHA-256 / SHA-512) | `Fingerprint` (SHA-256 / MD5 / SHA-512) | Adds OpenSSH legacy `MD5:aa:bb:...`, constant-time `ct_eq`, zero-alloc raw byte APIs |
| OpenSSH Certificates (`PROTOCOL.certkeys`) | `Certificate` / `Builder` / `Signature` | `Certificate` / `Signature` / `sign_ed25519` / `verify_ed25519` | Exact TBS `signed_data()`, real RFC 8032 Ed25519 CA verification, `<= 256` principals, sorted options |
| OpenSSH Private Keys (`PROTOCOL.key`, unencrypted) | `PrivateKey` / `KeypairData` | `PrivateKey` / `KeypairData` | Full Ed25519/RSA/ECDSA/DSA/SK/Opaque decode/encode, `checkint`, strict `1..=k` padding, `wipe()` |
| OpenSSH Private Keys (encrypted) | Parse + bcrypt-pbkdf + AES/ChaCha20 decrypt | Lossless parse/serialize of header, cipher, bcrypt salt/rounds, public key, ciphertext & AEAD tag | Passphrase decryption (`bcrypt-pbkdf`) deferred to phase 2 |
| `authorized_keys` | `AuthorizedKeys` / `ConfigOpts` | `parse_authorized_keys` / `AuthKeyOption` | Structured `Flag` & `KeyValue` with `\"` escapes and spaces inside quotes |
| `known_hosts` | `KnownHosts` / `HostPatterns` (parse only) | `parse_known_hosts` / `matches_host` / `matches_host_port` | Adds ReDoS-safe `*`/`?` globs, `!negation`, `[host]:port`, and real HMAC-SHA1 `|1|...` verification |
| PuTTY PPK (`*.ppk`), `SSHSIG`, ML-DSA composite keys, RSA/ECDSA/DSA crypto signing | Optional Cargo features | Not in `v0.1.0` | Explicitly out of scope for `v0.1.0`; documented below |

## Known Limitations (`v0.1.0`)

- **Passphrase-protected private keys:** `PrivateKey.from_openssh` parses, validates, and losslessly roundtrips encrypted keys (preserving `cipher`, `kdf` bcrypt `salt`/`rounds`, plaintext `public_key`, `ciphertext`, and 16-byte AEAD `auth_tag`), but passphrase decryption (`bcrypt-pbkdf` + OpenSSH symmetric cipher decryption) is not yet implemented.
- **Signature verification & signing:** Real RFC 8032 Ed25519 signature verification (`Certificate.verify_ed25519`) and signing (`Certificate.sign_ed25519`) are included; RSA, ECDSA (P-256/384/521), and DSA cryptographic verification/signing are structurally validated (signature framing, mpint bounds) but not cryptographically verified in `v0.1.0`.
- **Additional formats:** PuTTY `.ppk`, `SSHSIG` (`-----BEGIN SSH SIGNATURE-----`), and draft post-quantum ML-DSA keys are not included in `v0.1.0`.
- **Filesystem helpers:** By design (`caps: []`), `ssh_key` performs no filesystem I/O; pass file contents read by your application into `from_openssh`, `parse_authorized_keys`, or `parse_known_hosts`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`16991697816379702611`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 56-ssh-key Benchmark Workload (OpenSSH `authorized_keys` Parse, SHA-256 Fingerprint & Re-Serialize)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.039 ms/call | 0.069 ms/call | **Blood 1.78× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1660 KiB | 1928 KiB | -14% |
| **Native ELF binary** (stripped release) | 207.0 KiB | 382.9 KiB | -46% |
| **Release build time** (cold) | 1.8s | 6.5s | 3.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.092 ms/call | 0.108 ms/call | **Blood 1.18× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 53.5 KiB / **20.7 KiB** | 117.8 KiB / 42.2 KiB | -51% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 44.4 KiB / **19.8 KiB** | 97.2 KiB / 40.2 KiB | -51% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.98s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.78× faster natively** (`0.039 ms` vs `0.069 ms`) and **Blood is 1.18× faster in WASM32** (-51% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -14% Peak RSS.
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

## Credits & License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits (`RustCrypto/SSH` @ `5c890923edfde66be3b4e2b699dfe1c57b86df55`) and RFC attributions.
