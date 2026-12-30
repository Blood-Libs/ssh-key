# Third-Party Notices and Attribution

This package (`ssh_key`) is an independent, clean-room implementation of RFC 4251 SSH wire encoding,
OpenSSH public and private keys, OpenSSH certificates (`PROTOCOL.certkeys`), SHA-256 / MD5 / SHA-512
fingerprints, `authorized_keys`, and `known_hosts` written in pure Blood `v0.0.26` (`caps: []`,
zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM, the Blood BIR VM,
and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `RustCrypto/SSH` (`ssh-encoding`, `ssh-key`, `ssh-cipher`)
- **Repository:** <https://github.com/RustCrypto/SSH>
- **Commit studied:** `5c890923edfde66be3b4e2b699dfe1c57b86df55`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright (c) 2021-2026 The RustCrypto Project Developers

Wire codec edge cases, key/certificate data models, KDF/cipher metadata boundaries, OpenSSH PEM
padding rules, and conformance test fixtures (`ssh-key/tests/examples/*`) were studied from
`RustCrypto/SSH` and re-implemented idiomatically in pure Blood.

## Specifications Implemented

- **RFC 4251 §5 & §6** — SSH Protocol Architecture: wire data types (`byte`, `boolean`, `uint32`,
  `uint64`, `string`, strict minimal `mpint`, `name-list`) and algorithm naming rules.
- **RFC 4253 §6.6** — SSH Transport Layer Protocol (`ssh-rsa`, `ssh-dss`).
- **RFC 5656** — Elliptic Curve Algorithm Integration (`ecdsa-sha2-nistp256/384/521`, SEC1 uncompressed points).
- **RFC 8032 / RFC 8709** — Ed25519 public keys, private seeds, and signatures (`ssh-ed25519`).
- **RFC 8332** — Use of RSA Keys with SHA-256 and SHA-512 (`rsa-sha2-256`, `rsa-sha2-512`).
- **OpenSSH `PROTOCOL.certkeys` / `draft-ietf-sshm-cert`** — OpenSSH Certificates (`*-cert-v01@openssh.com`).
- **OpenSSH `PROTOCOL.key`** — OpenSSH Private Key PEM/binary format (`openssh-key-v1\0`).
- **OpenSSH `PROTOCOL.u2f`** — FIDO/U2F Security Keys (`sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`).
- **OpenSSH `sshd(8)`** — `AUTHORIZED_KEYS FILE FORMAT` and `SSH_KNOWN_HOSTS FILE FORMAT` (including `|1|` HMAC-SHA1 hashed hostnames).
