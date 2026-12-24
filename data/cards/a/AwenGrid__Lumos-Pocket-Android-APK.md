# AwenGrid/Lumos-Pocket-Android-APK

⭐ 3 · Kotlin · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/AwenGrid/Lumos-Pocket-Android-APK) · [官网](https://doi.org/10.5281/zenodo.25140711) · 个人维护

**8GB 安卓手机上的离线 air-gapped 本地 AI 应用（APK+Termux）**

面向 8GB 内存 Android 手机的本地推理应用：内嵌 llama.cpp JNI（arm64-v8a）加载 1B–3B GGUF 模型完全离线运行，捆绑 SQLite 3.47 FTS5 做 BM25 词汇检索记忆，支持导入自定义 .md/.txt 系统提示，可通过 RFC 1918 局域网桥接桌面 LM Studio/Ollama 并强制 SSRF 锁定。APK 通过 GitHub Actions 或本地 Gradle 构建（需 JDK 17、Android SDK/NDK），另附纯 Python 标准库的 Termux CLI。许可证为 PolyForm Noncommercial 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 llama.cpp JNI，离线加载 1B–3B GGUF 模型
- 捆绑 SQLite FTS5 引擎实现本地 BM25 词汇检索
- LAN 桥接桌面 LM Studio/Ollama，仅允许 RFC 1918 私网地址
- ChaCha20-Poly1305 加密笔记与 SHA-256 Merkle 包校验

## 适用场景

- 在无网络环境下于手机上运行本地大模型对话
- 把本地文档构建成 FTS5 记忆包供检索引用
- 通过家庭 Wi-Fi 局域网借用桌面端更强模型推理

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: **Sovereign, Air-Gapped Local AI Mobile Harness for 8 GB Android Phones — Zero PyTorch, Zero FAISS, Zero Cloud.**
> L12: - **Embedded `llama.cpp` JNI (`arm64-v8a`):** Native C++17 NDK bridge loads 1B–3B `.gguf` models (`gemma-2b`, `tiny
> L14: - **Sovereign LAN Bridge (`OFFLINE` / `LAN` Toggle):** Optionally connect over home Wi-Fi to your desktop LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "AwenGrid/Lumos-Pocket-Android-APK 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `329a15928ee6` · [字段定义](../../DATASET.md)*
