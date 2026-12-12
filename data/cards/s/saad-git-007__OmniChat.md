# saad-git-007/OmniChat

⭐ 4 · Kotlin · 推送 2026-11-08 · [GitHub](https://github.com/saad-git-007/OmniChat) · 个人维护

**Android 端完全离线的多模态 AI 助手：文本/照片/语音/文档本机处理**

在 Android 手机上本地运行 LFM3-Omni-2B（20 亿参数多模态模型）的助手应用，推理通过 llama.cpp 完成，针对骁龙 8 Gen 2 的 Hexagon NPU 调优（约 28 tokens/s），也可在其他 arm64 手机的 CPU/GPU 上运行。支持文本、照片、音频、文档混合对话，语音聊天与实时转写、会议纪要、OCR（Xiaomi-OCR-0）、长文档语义检索（至 400 万字符），并可调用手机工具（闹钟、日历、短信草稿、网页搜索等）。仅限侧载 APK，无 Play Store 渠道；网页搜索默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LFM3-Omni-2B 经 llama.cpp 在 Hexagon NPU 上本地推理，数据不出设备
- 支持 PDF/Excel/CSV 等文档读取，PDF 表格按版面重建，扫描页走端侧 OCR
- 语音聊天 19 种语言，模型自生成语音；长录音分段转写后作答
- 模型可调用闹钟/日历/短信草稿/网页搜索等手机工具，应用动作需确认

## 适用场景

- 在手机上私密地问答照片、收据和表格类文档
- 会议实时转写并生成行动项与摘要，导出 Markdown/SRT
- 语音免提对话并拍摄现场物体提问
- 通过对话设置闹钟、日历、起草短信

## 场景标签

`AI 助手` `语音识别` `OCR` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: **A private, on-device AI assistant for Android that sees, hears, reads and speaks, running entirely on the phone.**
> L5: OmniChat runs LFM3-Omni-2B, a 2-billion-parameter multimodal model, locally through llama.cpp. It takes text, photos

## 星数曲线

```mermaid
xychart-beta
    title "saad-git-007/OmniChat 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `89e1ba94730e` · [字段定义](../../DATASET.md)*
