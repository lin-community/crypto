# crypto

纯 Lin 现代密码学原语库，覆盖 AES-128/192/256-GCM、ChaCha20-Poly1305、XChaCha20-Poly1305、X25519、Ed25519、SHA-256/384/512、HMAC、HKDF 与 PBKDF2。

## 特性（0.3.0）

- **纯 Lin（`[pure]`）**：全部 `unsafe` 块逐处附带 `// SAFETY:` 契约注释（0 `SAFE003`）。
- **高性能热路径回移**：
  - `src/aes_gcm_fast.lin`：基于 `core.cpu`（AES-NI / ARMv8 AES + PCLMULQDQ / PMULL）与 Gueron 反射 GHASH 的零分配 `FastAesGcm`。
  - `src/curve25519_fe.lin` / `src/ed25519_sign.lin`：radix-2^51 `U128` 域算术、加法链求逆与常量时间 4-bit 窗口固定基标量乘（`X25519BaseFe51`、`Ed25519PublicKeyFe51`、`Ed25519SignFe51`）。
  - `Ed25519Verify` / `Ed25519VerifyStrict` 严格保留小阶/挠点（torsion）拒绝与规范编码校验。
- **结构化错误（破坏性升级）**：全部可失败 `pub fun` 统一返回 `! CryptoError`（`CryptoErrorKind` 与 `CryptoError` 均实现 `Eq, ToString`），移除裸 `! String`（0 `API001`）。`AesGcmSealChecked` / `AesGcmOpenChecked` 作为别名保留。
- **模块化结构（非测试 `.lin` 全文件 `<= 600L`）**：`aes_block.lin` / `aes_gcm.lin` / `aes_gcm_fast.lin`、`chacha20.lin` / `poly1305.lin`、`field25519.lin` / `curve25519_fe.lin` / `ed25519.lin` / `ed25519_sign.lin` / `x25519.lin`、`kdf_sha256.lin` / `kdf_sha512.lin` / `kdf.lin`。
- **依赖升级**：适配 `"lin-community/hmac" = ">=0.2.0"`。

## 安装与验证

```bash
lin add lin-community/crypto
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v . && lin test --no-cache --race -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
