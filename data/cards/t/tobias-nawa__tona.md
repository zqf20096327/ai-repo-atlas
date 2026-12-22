# tobias-nawa/tona

⭐ 3 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tobias-nawa/tona) · [官网](https://tobiasnawa.com/tona) · 个人维护

**本地运行的 AI 助手与推理引擎，支持聊天/编码/语音转写**

面向 PC、Mac、iOS 和 Android 的本地 AI 助手与编码引擎，包含推理引擎、桌面工作区和移动端应用。推理引擎提供兼容 OpenAI 与 Anthropic 的本地 API，可启动 Claude Code、OpenCode、Junie、Pi 等编码 agent 并共享 prompt 缓存。桌面端提供聊天、笔记、文档管理、本地 OCR、任务、离线语音转写与加密备份；移动端通过 QR 配对实现离线优先同步。支持从 8 GB 显存 GPU 与 16 GB 内存 Mac 运行 30B–70B 模型，模型从 Hugging Face 下载并受各自许可约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Drop-in OpenAI 与 Anthropic 本地 API（http://127.0.0.1:8662）
- 并行运行 tona claude / opencode / junie / pi 并共享 prompt 缓存
- 本地语音转写（CPU 上最高 57x 实时）与本地文档 OCR
- 桌面前台保护：在 AMD/NVIDIA/Mac 上预留 GPU 显存与内存

## 适用场景

- 在本地 GPU 上运行 30B–70B 模型做聊天与编码
- 给编码 agent 提供本地 OpenAI/Anthropic 兼容 API
- 本地转写音频并对扫描文档做 OCR
- 桌面与手机间离线同步笔记与待办

## 场景标签

`AI 助手` `推理引擎` `语音识别` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L10: Local AI assistant and coding engine for PC, Mac, iOS, and Android.
> L18: |Drop-in OpenAI and Anthropic local API|Local chat, Canvas widgets, and Markdown notes|Native iOS/iPadOS and Androi
> L81: |`tona transcribe <file>`|transcribe audio to text locally (`--format`, `--language`, `--diarize`, `--out`)|

## 星数曲线

```mermaid
xychart-beta
    title "tobias-nawa/tona 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2bef82129804` · [字段定义](../../DATASET.md)*
