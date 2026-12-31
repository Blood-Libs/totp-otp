# Changelog

All notable changes to `totp_otp` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Precomputed HMAC `ipad`/`opad` state caching (`secret.blood`, `otp.blood`, `uri.blood`):**
  - Cached pre-hashed `std.crypto.Sha1` pair, `std.crypto.HmacSha256`, and `std.crypto.HmacSha512` states inside `Secret` upon `Totp`/`Hotp` construction, cutting per-token SHA block compressions in half (2 instead of 4) while preserving hardware SHA-NI/SHA-512 acceleration and DSE-proof `Secret.wipe`.
  - Used SIMD `u8x16` block XOR when deriving the SHA-1 `ipad`/`opad` key blocks.
- **Zero-allocation SSO OTP digit formatting (`otp.blood`, `steam.blood`):**
  - Replaced byte-by-byte `std.text.push_byte` loops with a 200-byte two-digit decimal lookup table (`DEC_PAIRS`) writing directly into a stack `[u8; 8]` buffer and materializing an inline SSO `str` via `std.bytes.to_str_ascii` (0 heap allocations).
  - Eliminated redundant `% POW10` divisions and duplicate digit checks on `Totp.generate_at`, `Hotp.generate`, `totp_str`, and `hotp_str`.
- **Single-pass unrolled Base32 decoding & zero-alloc `otpauth://` query parsing (`secret.blood`, `uri.blood`):**
  - Replaced the 3-pass Base32 decode path (`scan` + `scan` + `decode` + zero-fill) with a single-pass stack-buffered decoder unrolling 8-symbol → 5-byte quanta directly into `[u8; 65]`.
  - Switched URI delimiter scanning to SIMD `std.bytes.find_byte`, added a query-wide `%`/`+` fast check to parse unescaped keys/values (`secret`, `issuer`, `algorithm`, `digits`, `period`, `counter`) directly from `[u8]` slices with zero intermediate `str` allocations, and avoided redundant re-validation in `Totp.from_otpauth_uri`.

## [0.1.0] - 2026-12-30

### Added
- **RFC 4648 Base32 Secret Codec (`secret.blood`, `error.blood`):**
  - `Secret` wrapper with constant-time equality (`std.crypto.ct_eq`), redacted `Show` (`"<REDACTED>"`), DSE-proof `Secret.wipe` (`std.crypto.Wipe`), strict/lenient Base32 decoding, padded/unpadded/grouped Base32 encoding, hexadecimal encoding/decoding, and configurable RFC 4226 §4 minimum bit-length enforcement (`>= 128` bits strict).
  - Zero-allocation stack codecs (`base32_encode_into`, `base32_decode_into`) and validators (`is_valid_base32_secret`, `is_valid_base32_secret_strict`, `is_valid_base32_secret_bytes`) verified under `@budget(max_heap_allocs: 0)`.
- **RFC 4226 HOTP & RFC 6238 TOTP (`otp.blood`):**
  - `Algorithm` (`Sha1`, `Sha256`, `Sha512`) backed by pure zero-allocation `std.crypto.{hmac_sha1_into, hmac_sha256_into, hmac_sha512_into}` with RFC 4226 §5.3 dynamic truncation and stack zeroization.
  - Zero-allocation numeric cores (`hotp_truncate_zero_alloc`, `hotp_u32_zero_alloc`, `totp_u32_zero_alloc`, `hotp_code`, `totp_code`, `format_otp_digits_into`, `parse_otp_digits`) verified under `@budget(max_heap_allocs: 0)`.
  - `Hotp` (`generate`, `generate_u32`, `generate_current`, `next`, constant-time full-window `verify` returning next resync counter, `verify_and_advance`).
  - `Totp` (`generate_at`, `generate_u32_at`, constant-time full-window `verify_at`, `verify_at_step` returning signed `-skew..=+skew` delta, `verify_at_counter` returning absolute step for replay protection, `step_at`, `next_step_at`, `ttl_at`).
- **Steam Guard TOTP (`steam.blood`):**
  - Official 26-character Steam Guard alphabet (`23456789BCDFGHJKMNPQRTVWXY`), 5-character code generation (`steam_generate_into`, `steam_generate_at`), constant-time full-window verification with skew (`steam_verify_at`, `steam_verify_at_step`), and `SteamGuard` struct with `otpauth://steam/...` URI conversion.
- **`otpauth://` Key URI Format (`uri.blood`):**
  - Full `OtpAuthUri` parser (`parse_otpauth_uri`) and canonical lossless formatter (`to_otpauth_uri`) supporting `otpauth://totp/...`, `otpauth://hotp/...`, and `otpauth://steam/...`, single-pass label splitting before RFC 3986 percent-decoding (preventing double-decoding bugs), issuer prefix/query consistency checks, and `Totp`/`Hotp`/`SteamGuard` conversions.
- **Google Authenticator Batch Migration (`migration.blood`):**
  - Native zero-dependency Protobuf (proto3) wire-format encoder/decoder for `MigrationPayload` and `OtpParameters` (including 10-byte signed `int32`/`int64` two's-complement varints and forward-compatible unknown-field skipping) combined with Base64 and RFC 3986 percent-encoding for `otpauth-migration://offline?data=...`.
  - Bidirectional conversion between `OtpParameters` and `OtpAuthUri` (`to_otpauth_uri`, `from_otpauth_uri`, `MigrationPayload.to_otpauth_uris`).
- **Recovery / Backup Codes (`recovery.blood`):**
  - Canonical `"XXXX-XXXX"` normalization (`normalize_recovery_code`, zero-alloc `normalize_recovery_code_into`, `is_valid_recovery_code`), deterministic entropy formatting (`format_recovery_code_from_bytes`), SHA-256 hashing (`hash_recovery_code`, `hash_recovery_code_hex`), constant-time verification (`verify_recovery_code_hash`, `verify_recovery_code_hash_hex`, full-batch `verify_recovery_code_in_batch`), and batch parser/formatter (`parse_recovery_code_batch`, `format_recovery_code_batch`).
- **Verification Suite:** 22 Blood tests covering all 10 RFC 4226 Appendix D vectors, all 18 RFC 6238 Appendix B vectors, `constantoine/totp-rs` reference vectors, Steam Guard vectors, `otpauth://` URIs, real multi-account Google Authenticator migration payloads, SHA-256 recovery codes, `@budget(max_heap_allocs: 0)` proofs, and 6 `std.Tape` property/fuzz test suites (48 tape cases + 16 deterministic/budget tests).
