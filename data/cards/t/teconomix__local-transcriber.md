# teconomix/local-transcriber

⭐ 13 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/teconomix/local-transcriber) · [官网](https://transcriber.teconomix.net/en/?k=gh-home) · 组织维护

**macOS 菜单栏工具：本地转录会议/通话/口述并识别说话人**

面向 macOS 的菜单栏应用，录制会议与通话（麦克风与系统音频分轨），用 mlx-whisper 在 Apple Silicon GPU 上转录，用 pyannote 做说话人识别并可学习已命名的声音，支持全局按键口述输入。可选本地模型（Ollama、LM Studio）或云端模型生成纪要与摘要，人名以占位符替换。附 MCP 服务器供 Claude 等 AI agent 调用转录、检索与纪要功能。要求 Apple Silicon 与 macOS 14+，转录输出纯文本/Markdown/JSON/SRT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mlx-whisper 本地转录，一小时音频含说话人识别约三到四分钟
- pyannote 声纹学习：命名一次即可在后续录音中识别
- MCP 服务器 transcriber-mcp 供 AI agent 调用转录与纪要功能
- 检测结果集/评测基准/教程等本地知识库

## 适用场景

- 会后生成带行动项的会议纪要与摘要
- 研究访谈与新闻采访的本地转录与说话人区分
- 咨询等保密对话的离线记录
- 将录音转成 Obsidian 笔记库中的文稿

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: conversations, transcribes them, recognizes who spoke, and lets you dictate anywhere at the press of a key. Everythi
> L30: - **Transcribe** – Whisper large-v3-turbo on the Apple Silicon GPU (MLX): one hour of audio including speaker recog
> L60: The installation includes an MCP server, `transcriber-mcp`. Your agent can then transcribe files, find and read

## 星数曲线

```mermaid
xychart-beta
    title "teconomix/local-transcriber 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b6a2e80f2e07` · [字段定义](../../DATASET.md)*
