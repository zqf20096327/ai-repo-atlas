# Nzxt20/altron

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Nzxt20/altron) · [官网](https://github.com/Nzxt20/altron/releases/tag/v3.0.0) · 个人维护

**macOS 刘海处的语音 AI 助手，可离线控制 Mac**

运行在 MacBook 刘海（notch）处的语音 AI 助手，通过唤醒词「Altron, …」监听并执行系统操作：设置、应用、窗口、文件、提醒、邮件、日历、Telegram、网页搜索等。语音识别在本机运行（MLX Whisper），LLM 后端可选 Anthropic/OpenAI 云端或 Ollama 本地离线（qwen3:8b）。内置 4153 条分步技能、记忆存储、删除操作需 Touch ID 确认。支持俄语/乌兹别克语/英语，提供一键安装脚本与配置文件。要求 Apple Silicon、macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词触发的语音助手，控制 Mac 系统设置、应用与窗口
- MLX Whisper 本地语音识别 + Ollama qwen3:8b 完全离线运行
- 4153 条分步技能，Stack Exchange 回答与央行汇率
- 删除操作需 Touch ID 确认，风险步骤先语音 yes/no 询问

## 适用场景

- 语音控制 Mac 执行系统设置和文件操作
- 无网络环境下使用本地模型保持语音助手可用
- 通过 Telegram 机器人或菜单栏小聊天窗交互

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Your personal voice AI for Mac. Say it — Altron understands and does it, right in your MacBook's notch. Open source
> L50: - **Own brain, offline.** Speech recognition runs on your Mac (MLX Whisper). With Ollama and `qwen3:8b`
> L51:  Altron keeps answering with no internet at all — private by design.

## 星数曲线

```mermaid
xychart-beta
    title "Nzxt20/altron 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8765c899cbb1` · [字段定义](../../DATASET.md)*
