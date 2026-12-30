# Changelog

All notable changes to `ssh_key` (Blood) are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **RFC 4251 §5 SSH Wire Encoding (`encoding.blood`):**
  - Zero-allocation `@derive(Copy)` `Reader` over `[u8]` with configurable anti-DoS `max_len`, bounded sub-readers (`read_prefixed_reader`), `drain_prefixed`, and verified `@budget(max_heap_allocs: 0)` primitive reads (`u8`, `bool`/`read_bool_strict`, `u32` BE, `u64` BE, `string`/`bytes`, strict minimal `mpint`, lenient `mpint`, and validated ASCII `name-list`).
  - Single-buffer pre-allocable `Writer` with zero-temp-buffer `begin_prefixed`/`end_prefixed` framing and canonical `Mpint` serialization.
- **Algorithms, Ciphers & KDFs (`algorithm.blood`):**
  - Full `Algorithm` support: `ssh-ed25519`, `ssh-rsa`, `rsa-sha2-256`, `rsa-sha2-512`, `ecdsa-sha2-nistp256/384/521`, `ssh-dss`, `sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`, custom RFC 4251 §6 `name@domain`, and matching OpenSSH certificate types (`*-cert-v01@openssh.com`).
  - OpenSSH `Cipher` metadata (block sizes, padding lengths, AEAD tag detection) and `Kdf` (`none`, `bcrypt` with `1..=1_048_576` round validation).
- **OpenSSH Public Keys (`public.blood`):**
  - `PublicKey` & `KeyData` parsing and formatting for single-line OpenSSH format (`<algo> <base64> [comment]`) and raw binary wire format.
  - Strict structural validation: exact 32-byte Ed25519 keys, uncompressed SEC1 ECDSA points (`0x04 || X || Y`) with exact 65/97/133 byte lengths and P-521 MSB bounds, non-zero RSA/DSA components, and outer-vs-inner algorithm verification.
- **Fingerprints (`fingerprint.blood`):**
  - `Fingerprint` supporting `SHA256:<unpadded-base64>`, legacy `MD5:aa:bb:...`, and `SHA512:<unpadded-base64>` with `Fingerprint.parse`, `Fingerprint.to_str`, constant-time `ct_eq` / `std.Eq`, and `@budget(max_heap_allocs: 0)` zero-alloc `fingerprint_sha256_bytes` / `fingerprint_md5_bytes` / `format_md5_fingerprint_into`.
- **OpenSSH Certificates (`certificate.blood`):**
  - Full `PROTOCOL.certkeys` decode/encode preserving exact TBS bytes (`cert.signed_data()`), `CertType` (`User = 1`, `Host = 2`), `Signature` validation, `<= 256` principal limit, CA-cannot-be-certificate enforcement, strictly increasing lexicographical `critical_options` and `extensions`, `is_valid_at(unix_ts)`, `is_valid_principal(name)`, and real RFC 8032 Ed25519 CA `verify_ed25519()` / `sign_ed25519()`.
- **OpenSSH Private Keys (`private.blood`):**
  - PEM armor codec (`-----BEGIN OPENSSH PRIVATE KEY-----`, 70-column output, LF/CRLF and 64/70-column input).
  - Full unencrypted (`cipher == "none"`) decode/encode for Ed25519, RSA, ECDSA (including short-scalar left-padding), DSA, SK-*, and custom opaque keys with `checkint1 == checkint2`, public-key consistency, deterministic `1..=k` padding validation, and `wipe()` volatile zeroization.
  - Lossless structural preservation of encrypted keys (`aes*-cbc/ctr/gcm`, `chacha20-poly1305@openssh.com`, `3des-cbc`) including bcrypt `salt`/`rounds`, plaintext `public_key`, `ciphertext`, and 16-byte AEAD `auth_tag`.
- **`authorized_keys` & `known_hosts` (`authorized_keys.blood`, `known_hosts.blood`):**
  - Multi-line `authorized_keys` parser/serializer supporting boolean flags and quoted `key="value"` options with `\"` / `\\` escapes and embedded spaces/commas.
  - Multi-line `known_hosts` parser/serializer supporting `@cert-authority` / `@revoked`, comma-separated patterns, `[host]:port`, ReDoS-safe `*`/`?` wildcards, `!negation`, and real constant-time HMAC-SHA1 verification for `|1|<salt>|<hash>` hashed hostnames (`matches_host`, `matches_host_port`).
- **Verification & Compliance:**
  - 32 test functions (60 test cases including 4 seeded `std.Tape` property tests) porting real `RustCrypto/SSH` fixtures, independently verified MD5/SHA-256/HMAC-SHA1 vectors, `@budget(max_heap_allocs: 0)` proofs, and malformed/anti-DoS regressions.
  - `caps: []`, `0 unsafe`, `0` external dependencies, Apache-2.0 `LICENSE`, `NOTICE.md`, and GitHub Actions CI workflow.
