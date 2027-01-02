# jinxojin/essencia

⭐ 7 · Kotlin · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jinxojin/essencia) · 个人维护

**本地优先 Android 捕获应用：离线 AI 提取摘要与任务**

面向 Android 12+ 的本地优先应用，从任意应用覆盖层捕获截图、语音、文字与链接，全部数据存于手机本地 SQLite vault。端侧 AI 离线生成标题、摘要、标签、OCR 文本与日期任务，运行 llama.cpp + whisper.cpp 或 LiteRT-LM 引擎，模型按需下载并校验 SHA-256。其他能力：Essential Key 重映射、FTS5 + 可选向量嵌入的混合搜索与 Ask Vault 问答、加密 P2P 同步、以及通过 MCP/REST 将 vault 暴露给桌面 AI 代理。GPL-3.0，提供签名 APK 或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧 AI 离线提取标题、摘要、标签、OCR 文本与日期任务，零云端调用
- 双引擎：llama.cpp + whisper.cpp 或 LiteRT-LM（GPU + MTP），支持导入自定义 gguf/litertlm/Whisper 文件
- MCP Local API（默认只读，可选写/更/删 scope，Bearer 鉴权）接入桌面 AI 代理
- Essential Key 重映射与加密 iroh QUIC P2P 同步，无中心服务器

## 适用场景

- 在手机上离线捕获截图与语音并自动生成摘要与任务清单
- 对本地捕获库做混合搜索和多轮问答并查看编号来源引用
- 通过 MCP 让桌面编码代理读取手机上的捕获库

## 场景标签

`语音识别` `OCR` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  Capture screenshots, voice, text, and links. Run AI on-device.
> L77: |**On-device AI**|Extracts titles, summaries, tags, OCR text, and dated tasks completely offline. Runs `llama.cpp` 
> L81: |**Local API & MCP**|Expose your phone's vault to desktop AI agents (`OpenCode`, `Claude Code`, `Codex`, `ChatGPT`,

## 星数曲线

```mermaid
xychart-beta
    title "jinxojin/essencia 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-28 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5133ba4a9c2e` · [字段定义](../../DATASET.md)*
