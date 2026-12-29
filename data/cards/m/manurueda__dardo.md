# manurueda/dardo

⭐ 203 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**用语音操控 Mac 的桌面 agent，复用你已有的 Claude/ChatGPT 计划**

用 Rust 编写的桌面 agent：用户通过语音指挥它操作 Mac——打开应用、查日历、写邮件、点击按钮、执行多步任务、定时轮询，付款类操作需口头确认。语音在本地用 Cohere Transcribe Nano 转录，决策通过用户自有的 Claude Code（Sonnet 5.6）完成，也可配置 ChatGPT 计划（Codex CLI）或本地/API 模型。理解 14 种语言，支持 Esc 双击中断、任务清单面板与 token 用量显示。macOS 提供 DMG 下载，Windows/Linux 为仅文字输入的预览版；macOS 需 Apple silicon、macOS 14+ 与付费 Claude 计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音驱动的多步桌面任务执行，含定时轮询与付款前确认
- 语音经 Cohere Transcribe Nano 在本地转录，声音不上传
- 复用已有 Claude Code/ChatGPT 计划，也可配置 ollama/vllm 等本地或 API 模型
- Esc 双击 50 毫秒内停止全部操作

## 适用场景

- 语音指令下完成打开应用、查日历、发邮件等日常操作
- 让 agent 依次执行跨应用的多步任务（订票、记日历、通知他人）
- 本地模型用户在不依赖云服务的情况下操控桌面

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Dardo is an agent for your computer that you control by talking.
> L168: Claude Code with Sonnet 5.6 does the thinking, and Cohere Transcribe Nano writes down what you say, on your Mac. O
> L186: |A model of your own|`ollama:`, `lmstudio:`, `vllm:`, `openai-compatible:`|A model that sees pictures|

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 15 --> 220
    line [32, 158, 172, 187, 203, 203]
```

2026-12-24 32 → 2026-12-29 203（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `15e51f7d82ba` · [字段定义](../../DATASET.md)*
