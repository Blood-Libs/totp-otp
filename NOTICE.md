# Third-Party Notices and Specification References

`totp_otp` (`github:Blood-Libs/totp-otp`) is an independent, clean-room port and expanded implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/clock/RNG I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `constantoine/totp-rs`
- **Repository:** <https://github.com/constantoine/totp-rs>
- **Commit Studied:** `f1bccbb6c694236b8accb2f09dc0574c42f5df88` (`v6.0.0` series)
- **Original License:** MIT License
- **Original Copyright:** Copyright (c) 2020-2026 Cléo Rebert
- **Note:** `totp_otp` is an independent implementation in Blood inspired by the API ergonomics, validation boundaries, constant-time design, Steam Guard support, and `otpauth://` URI edge-case coverage of `constantoine/totp-rs`, extended with full RFC 4226 HOTP, native Protobuf Google Authenticator `otpauth-migration://` import/export, zero-allocation `@budget(max_heap_allocs: 0)` numeric cores and validators, and SHA-256 recovery/backup codes.

## Open Standards & Formats Implemented

### 1. IETF RFC 4226 — HOTP: An HMAC-Based One-Time Password Algorithm
- **Reference:** D. M'Raihi, M. Bellare, F. Hoornaert, D. Naccache, O. Ranen, *HOTP: An HMAC-Based One-Time Password Algorithm*, IETF RFC 4226, December 2005 (<https://datatracker.ietf.org/doc/html/rfc4226>)
- **Scope:** 64-bit big-endian counter encoding, dynamic truncation (§5.3), 6–8 digit codes, 128-bit minimum / 160-bit recommended secret validation (§4), look-ahead counter resynchronization (§7.4), and all 10 official Appendix D test vectors.

### 2. IETF RFC 6238 — TOTP: Time-Based One-Time Password Algorithm
- **Reference:** D. M'Raihi, S. Machani, M. Pei, J. Rydell, *TOTP: Time-Based One-Time Password Algorithm*, IETF RFC 6238, May 2011 (<https://datatracker.ietf.org/doc/html/rfc6238>)
- **Scope:** HMAC-SHA-1, HMAC-SHA-256, and HMAC-SHA-512 time-step calculation (`T0 = 0`, configurable `step` and `skew`), replay-protection step reporting (§5.2), and all 18 official Appendix B test vectors.

### 3. IETF RFC 4648 — The Base16, Base32, and Base64 Data Encodings
- **Reference:** S. Josefsson, *The Base16, Base32, and Base64 Data Encodings*, IETF RFC 4648, October 2006 (<https://datatracker.ietf.org/doc/html/rfc4648>)
- **Scope:** Strict RFC 4648 Base32 encoding/decoding (including §3.5 canonical zero trailing bits and §10 test vectors), lenient human-entry Base32 decoding, and Base64 encoding/decoding for migration payloads.

### 4. IETF RFC 3986 & Google Authenticator Key URI Format (`otpauth://`)
- **Reference:** T. Berners-Lee et al., *Uniform Resource Identifier (URI): Generic Syntax*, RFC 3986, January 2005; Google Authenticator *Key URI Format* (<https://github.com/google/google-authenticator/wiki/Key-Uri-Format>)
- **Scope:** `otpauth://totp/...`, `otpauth://hotp/...`, and `otpauth://steam/...` URIs, RFC 3986 percent-encoding/decoding, single-pass `Issuer:account` label splitting, and issuer consistency checks.

### 5. Google Authenticator Migration Format (`otpauth-migration://offline?data=...`)
- **Reference:** Google Authenticator `MigrationPayload` / `OtpParameters` Protocol Buffers (proto3) wire schema
- **Scope:** Native zero-dependency Protobuf wire encoder/decoder (`varint`, signed 64-bit two's-complement `int32`/`int64`, length-delimited messages, forward-compatible unknown-field skipping) combined with Base64 and RFC 3986 percent-encoding.

### 6. Steam Guard TOTP
- **Scope:** 5-character base-26 token encoding over the 26-character Steam Guard alphabet (`23456789BCDFGHJKMNPQRTVWXY`) using HMAC-SHA-1 and 30-second steps.

## Trademarks

Google Authenticator is a trademark of Google LLC. Steam and Steam Guard are trademarks or registered trademarks of Valve Corporation. All other trademarks belong to their respective owners. This project is not affiliated with or endorsed by any of those organizations.
