# CHUNKS_MANIFEST · givegpt.rar · base64 分块（5 块）

**目标文件**：`givegpt.rar`，29598 字节，SHA-256 `723039a647fbabd5bb3e2fc00c1820bac819bc0cf67f9c77d346d621c1391d97`。
**拼法**：按 part01 → part05 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 39464 个字符的 base64 串；`base64.b64decode(...)` 后应为 29598 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `88658f962eebc33492d149ac66d27292ac0a64373d4437d8c34d877dab19aff1` | 6000 | `8a6a7dec2cf7af8dc301f237050675a1eb15e61bb3b269abff3f6963e26fb924` |
| `part02.txt` | 8000 | `e3f68a6d133f4793c4eeff5decd4572eb2c1a4591fa3368595db86bf9a4de86a` | 6000 | `59b8f5b2fc7ae312b0b563da38a6149d2971fcd46d5bc7c3f4725d6928d6c345` |
| `part03.txt` | 8000 | `5101ee4c746ac86db72c771de852a0e66c85932eea4c28b305e4e4e1bd4a7884` | 6000 | `12075189e120c652c21ef522c5a05041e9cba9b8e75a34c6d0baa6ea18ba30c7` |
| `part04.txt` | 8000 | `e2a967bde6970fd87826a67a392205f1c58dbd3aec35125be5449c8aa2103b7e` | 6000 | `66450372b0e54efba66b95fdbf06230b874725afa5f6074f76a404dbb9991b34` |
| `part05.txt` | 7464 | `8fa4b4688b53b82d76cb4207e365ca45eb4417e018ea08a9ef9626c5e7c1ee74` | 5598 | `5dd86959c3aa9ba51d1c9ddaedc22515dae223f05b3dac4d250f0fa8f1f6f9b3` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "88658f962eebc33492d149ac66d27292ac0a64373d4437d8c34d877dab19aff1", "decoded_bytes": 6000, "decoded_sha256": "8a6a7dec2cf7af8dc301f237050675a1eb15e61bb3b269abff3f6963e26fb924"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "e3f68a6d133f4793c4eeff5decd4572eb2c1a4591fa3368595db86bf9a4de86a", "decoded_bytes": 6000, "decoded_sha256": "59b8f5b2fc7ae312b0b563da38a6149d2971fcd46d5bc7c3f4725d6928d6c345"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "5101ee4c746ac86db72c771de852a0e66c85932eea4c28b305e4e4e1bd4a7884", "decoded_bytes": 6000, "decoded_sha256": "12075189e120c652c21ef522c5a05041e9cba9b8e75a34c6d0baa6ea18ba30c7"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "e2a967bde6970fd87826a67a392205f1c58dbd3aec35125be5449c8aa2103b7e", "decoded_bytes": 6000, "decoded_sha256": "66450372b0e54efba66b95fdbf06230b874725afa5f6074f76a404dbb9991b34"}, {"part": "part05.txt", "chars": 7464, "text_sha256": "8fa4b4688b53b82d76cb4207e365ca45eb4417e018ea08a9ef9626c5e7c1ee74", "decoded_bytes": 5598, "decoded_sha256": "5dd86959c3aa9ba51d1c9ddaedc22515dae223f05b3dac4d250f0fa8f1f6f9b3"}]
```

