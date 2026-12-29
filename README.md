> [!WARNING] **Deprecated** — This package has been retired and is no longer maintained. Please migrate to the official standard library modules **`std.crypto`** and **`std.hash`** shipped with Lin.

# crypto

Pure-Lin modern cryptography primitives library implementing **AES-GCM**, **ChaCha20-Poly1305**, **XChaCha20-Poly1305**, **X25519**, **Ed25519**, **SHA-256/384/512**, **HMAC**, **HKDF**, and **PBKDF2** with zero FFI (`[pure]`). Hot cryptographic kernels use hardware-accelerated reflected GHASH AES-GCM (`FastAesGcm` over `core.cpu`), radix-2^51 `U128` Curve25519/Ed25519 arithmetic (`curve25519_fe.lin`, `ed25519_sign.lin`), and `@NoGC` stack kernels over `Slice[U8]` and static `.rodata` tables; the pure-Lin `lin-community/hmac` (`>=0.2.0`) package remains the implementation of the legacy `String` hash entry points.

## Features & Standards

- **AES-128 / AES-192 / AES-256 & AES-GCM (NIST FIPS 197, SP 800-38A, SP 800-38D)** — `src/aes_block.lin`, `src/aes_gcm.lin`, `src/aes_gcm_fast.lin`
  - Hardware-accelerated zero-allocation `FastAesGcm` over `core.cpu` (AES-NI / ARMv8 AES + PCLMULQDQ / PMULL) with Gueron reflected GHASH (3 carry-less multiplies per block) for 12-byte nonces on AES-128/256
  - Static `.rodata` `Slice[U8]` forward/inverse S-box tables (zero per-lookup copies), with the algebraic `AesSboxByte` reference kept for FIPS verification tests
  - Stack key schedule (`Array[U32, 60]`) and `@NoGC` block/CTR/GCM kernels writing directly into one caller-owned output buffer
  - `AesCipher` (`New`, `EncryptBlock`, `DecryptBlock`, `Rounds`, `KeySize`, `EncryptBlockInto`, `DecryptBlockInto`)
  - `AesCtrCrypt` / `AesCtrXor` (128-bit big-endian counter mode)
  - `AesGcmSeal` / `AesGcmOpen` with branchless constant-time GF(2^128) GHASH, arbitrary non-empty nonce lengths (12-byte fast path), and constant-time tag verification
  - Reusable `AesGcmCipher` context (`New`, `Seal`, `Open`) with pre-expanded round keys and a 4-bit GHASH subkey table for stateful record layers (e.g. TLS 1.3)
  - Additive public GF(2^128)/GHASH helpers: `Gf128` / `GfTable` with `Gf128FromBytes`, `Gf128ToBytes`, `Gf128Mul` (branchless bitwise core), `GfTableFromH`, `Gf128MulTable`, `GhashUpdateTable`, and `GhashTable` for reuse by other SP 800-38D GCM constructions (e.g. SM4-GCM)
- **ChaCha20, Poly1305, ChaCha20-Poly1305 & XChaCha20-Poly1305 (RFC 8439 & draft-irtf-cfrg-xchacha)** — `src/chacha20.lin`, `src/poly1305.lin`
  - `@NoGC` stack-state ChaCha20 block/XOR cores and `HChaCha20`
  - `Poly1305Mac` (overflow-free 5×26-bit limb constant-time reduction mod 2^130 − 5) with streaming absorption for AEAD (no concatenated MAC buffer)
  - `ChaCha20Poly1305Seal` / `ChaCha20Poly1305Open` (12-byte nonce AEAD) and `XChaCha20Poly1305Seal` / `XChaCha20Poly1305Open` (24-byte extended-nonce AEAD) with single-buffer ciphertext||tag output and constant-time tag verification
- **X25519 (RFC 7748) & Ed25519 (RFC 8032)** — `src/field25519.lin`, `src/curve25519_fe.lin`, `src/x25519.lin`, `src/ed25519.lin`, `src/ed25519_sign.lin`
  - Radix-2^51 (`U64` × 5 with `U128` products) fast field arithmetic with addition-chain inversion (`X25519BaseFe51`) and constant-time 4-bit windowed fixed-base scalar multiplication (`Ed25519PublicKeyFe51`, `Ed25519SignFe51`), alongside radix-2^25.5 reference field arithmetic for strict verification
  - Constant-time Montgomery ladder `X25519`, `X25519Base`, `X25519SharedSecret` (rejects all-zero low-order shared secrets), `X25519IsAllZero`, and `X25519GenerateKey` (`std.rand`)
  - Extended twisted Edwards coordinates `(X, Y, Z, T)` with complete unified addition, constant-time scalar multiplication, and `.rodata` curve constants
  - `Ed25519KeyPairFromSeed`, `Ed25519GenerateKey`, `Ed25519Sign` (32-byte seed or 64-byte private key), and `Ed25519Verify` / `Ed25519VerifyStrict` (strict canonical `S < L` and `y < p` checks preventing malleability, plus small-order torsion rejection)
- **Structured Errors** — `src/error.lin`
  - All fallible public functions return structured `! CryptoError` (`CryptoErrorKind` + `message`, both implementing `Eq` and `ToString`), replacing bare `! String` returns as of `0.3.0`.
  - `AesGcmSealChecked` and `AesGcmOpenChecked` remain available as aliases.
- **Hashes, MACs, KDFs & Utilities (FIPS 180-4, RFC 6234, RFC 2104, RFC 5869, RFC 8018)** — `src/kdf.lin`, `src/kdf_sha256.lin`, `src/kdf_sha512.lin`
  - Local `@NoGC` SHA-256/SHA-384/SHA-512 stack cores with `.rodata` `Slice` round constants; streaming hashers support incremental `Write`/`WriteString`, non-destructive `Finalize`/`FinalizeHex`, and `Reset`
  - `Sha256` / `Sha256Hex` / `Sha256String` / streaming `Sha256Hasher`
  - `Sha384` / `Sha384Hex` / `Sha384String` / streaming `Sha384Hasher`
  - `Sha512` / `Sha512Hex` / `Sha512String` / streaming `Sha512Hasher`
  - `HmacSha256` / `HmacSha384` (`HmacSha384Bytes`) / `HmacSha512` over stack key contexts with zeroed key-derived pads
  - `HkdfSha256Extract` / `HkdfSha256Expand` / `HkdfSha256`, `HkdfSha384Extract` / `HkdfSha384Expand` / `HkdfSha384`, and `HkdfSha512Extract` / `HkdfSha512Expand` / `HkdfSha512`
  - `Pbkdf2HmacSha256` (local RFC 8018 loop reusing a pre-expanded HMAC key context, preserving iteration/dkLen validation, output, and zeroization)
  - `ConstantTimeEqual`, `Zeroize`, `StringToBytes`, `BytesToString`, `BytesToHex`, `HexToBytes`
  - `Sha256String`/`Sha384String`/`Sha512String` delegate to `lin-community/hmac` (`>=0.2.0`) for API parity; all byte-oriented hot paths use the local `@NoGC` kernels

## Installation

Add `crypto` to your `lin.toml`:

```toml
[dependencies]
"lin-community/crypto" = "0.3.0"
```

## Quick Start

```lin
import crypto

// 1. AES-256-GCM authenticated encryption
let key = try crypto.HexToBytes("000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f")
let nonce = try crypto.HexToBytes("cafebabefacedbaddecaf888")
let aad = crypto.StringToBytes("header")
let sealed = try crypto.AesGcmSeal(key, nonce, crypto.StringToBytes("secret payload"), aad)
let plain = try crypto.AesGcmOpen(key, nonce, sealed, aad)

// 2. XChaCha20-Poly1305 with a 24-byte nonce
let xNonce = try crypto.HexToBytes("404142434445464748494a4b4c4d4e4f5051525354555657")
let xSealed = try crypto.XChaCha20Poly1305Seal(key, xNonce, crypto.StringToBytes("hello"), aad)
let xPlain = try crypto.XChaCha20Poly1305Open(key, xNonce, xSealed, aad)

// 3. X25519 key agreement (RFC 7748)
let alice = try crypto.X25519GenerateKey()
let bob = try crypto.X25519GenerateKey()
let sharedA = try alice.SharedSecret(bob.publicKey)
let sharedB = try bob.SharedSecret(alice.publicKey)

// 4. Ed25519 signing and verification (RFC 8032)
let signer = try crypto.Ed25519GenerateKey()
let msg = crypto.StringToBytes("authenticated message")
let sig = try signer.Sign(msg)
let valid = crypto.Ed25519Verify(signer.publicKey, msg, sig)

// 5. HKDF-SHA256 key derivation (RFC 5869)
let derived = try crypto.HkdfSha256(sharedA, crypto.StringToBytes("salt"), crypto.StringToBytes("app-key"), 32)
```

## Security Notes

- **Nonce uniqueness**: Never reuse a `(key, nonce)` pair with `AesGcmSeal`, `AesCtrCrypt`, `ChaCha20Xor`, or `ChaCha20Poly1305Seal`. On platforms with OS CSPRNG support, prefer `AesGcmSealRandom` / `ChaCha20Poly1305SealRandom` / `XChaCha20Poly1305SealRandom` (paired with `*OpenRandom`) or `XChaCha20Poly1305Seal` with 192-bit random nonces.
- **Key zeroization**: Sensitive scratch buffers inside PBKDF2, ChaCha20-Poly1305, XChaCha20-Poly1305, X25519, and Ed25519 are overwritten with `Zeroize`/`mem.Zero`; local HMAC key-derived pads are cleared after absorption; callers can also invoke `Zeroize(buf)` or `keyPair.Zeroize()` when done with key material.
- **Key pair fields (0.1.x compatibility)**: `X25519KeyPair.privateKey` and `Ed25519KeyPair.seed`/`privateKey` remain `pub` fields so existing callers keep compiling; `PrivateKey()`/`Seed()`/`PublicKey()` return defensive copies, and callers should avoid retaining or printing raw key fields and call `Zeroize()` when finished.
- **X25519 low-order points**: Use `X25519SharedSecret` (or check `!X25519IsAllZero(out)`) when deriving shared secrets from untrusted peer public keys.
- **Ed25519 strict verification**: `Ed25519Verify` and `Ed25519VerifyStrict` reject non-canonical `S >= L`, non-canonical `y >= 2^255 − 19`, non-canonical `-0` encodings, and all 8 small-order (torsion) points for both the public key and `R`, and check the exact group equation `[S]B == R + [k]A`.
- **Input limits**: `HkdfSha256Expand`/`HkdfSha384Expand`/`HkdfSha512Expand` require PRK lengths `>= HashLen` (RFC 5869 §2.3), `Pbkdf2HmacSha256` enforces `keyLen <= (2^32 - 1) * 32` (RFC 8018 §5.2), `ChaCha20Xor` rejects 32-bit block counter wraparound, and `AesGcmSeal`/`AesGcmOpen` enforce the NIST SP 800-38D `(2^32 - 2) * 16` byte plaintext limit.
- **Side-channel scope**: Tag verification (`ConstantTimeEqual`), GHASH multiplication, Poly1305 final reduction, the X25519 Montgomery ladder, and Ed25519 scalar multiplication / `ScReduceWords` avoid secret-dependent control flow. However, table-based AES S-box lookups and pure-Lin arithmetic are not formally audited against hardware microarchitectural side channels (cache timing or power analysis).

## Supported Targets

- **Full support (native & WASI)**: Linux, macOS, Windows, FreeBSD, Android, OpenHarmony, iOS, and `wasm32-wasi` (includes OS CSPRNG helpers `X25519GenerateKey`, `Ed25519GenerateKey`, and `*SealRandom`).
- **Deterministic primitives (`js-none`, `wasm32-none`)**: All deterministic cryptographic primitives compile cleanly for `js-none` and `wasm32-none`; OS CSPRNG helpers in `src/rand_ops.lin` are conditionally excluded via `@file:When(...)`.
- **Bare-metal (`--bare` / `@NoGC`)**: Not supported because the public API operates on GC-managed `List[U8]` and `String`; the internal computational kernels are nevertheless `@NoGC`-clean stack/Slice code.

## Verification & Testing

Run all quality gates locally:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

Tests cross-verify bit-for-bit against official test vectors from NIST FIPS 180-4 / FIPS 197, NIST SP 800-38A/D, RFC 8439, draft-irtf-cfrg-xchacha, RFC 7748, RFC 8032, RFC 6234, RFC 4231, RFC 5869, and RFC 8018. `src/crypto_bench_test.lin` benchmarks SHA-256/384/512, HMAC, HKDF, PBKDF2, AES block/CTR/GCM (seal/open + reusable context + CSPRNG helper), ChaCha20/Poly1305/XChaCha AEAD, X25519, and Ed25519 keygen/sign/verify.

## License

Apache-2.0 — see `LICENSE`.
