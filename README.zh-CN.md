# crypto

纯 Lin 现代密码学原语库，覆盖 AES-128/192/256-GCM、ChaCha20-Poly1305、XChaCha20-Poly1305、X25519、Ed25519、SHA-256/384/512、HMAC、HKDF 与 PBKDF2。

## 特性

- **纯 Lin（`[pure]`）**：`Lin 0.21.0` 起主要 AEAD/Hash/HMAC 热路径委托原生硬件加速 `std.crypto`；剩余 `mem.Uninit` / `SetLen` 逐处附 `// SAFETY:` 契约注释。
- **模块化结构（全文件 `<= 590L`）**：已拆分 `aes_block.lin` / `aes_gcm.lin`、`kdf_sha256.lin` / `kdf_sha512.lin` / `kdf.lin`。
- **结构化错误（增量兼容）**：新增 `CryptoErrorKind` / `CryptoError` 与 `AesGcmSealChecked` / `AesGcmOpenChecked`（区分参数错误与认证失败），保留全部既有 `! String` 接口 100% 兼容。
- **SemVer 安全**：依赖已放宽为 `"lin-community/hmac" = ">=0.1.4"`，避免 `PKG007` 冲突。

## 安装与验证

```bash
lin add lin-community/crypto
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
