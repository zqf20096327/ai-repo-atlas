# manurueda/dardo

⭐ 223 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**语音操控 Mac 的开源桌面 agent，可复用已有 Claude/ChatGPT 订阅**

Rust 编写的 macOS 语音控制 agent：监听语音并本地转录（Cohere Transcribe Nano，481 MB 语音模型），将指令交给所选模型执行打开应用、点击输入、查日历、定时任务等操作，支持 14 种语言与二次 Esc 急停。默认通过用户自己的 Claude Code（Claude 订阅）完成推理，也可换用 ChatGPT 计划、API key 或本地模型（Ollama/vLLM 等）。要求 Apple silicon Mac 与 macOS 14+；Windows/Linux 为预览版且只支持键盘输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令驱动真实点击与按键，支持 14 种语言，二次 Esc 可在 50ms 内停止
- 推理复用用户已有 Claude/ChatGPT 订阅（经 Claude Code/Codex CLI），语音在本地转录
- 支持切换 OpenAI/Anthropic/Gemini 等按 key 接入，或 Ollama/vLLM 本地视觉模型
- 单一 Rust 程序（57 MB），无服务器、无账户、无开放端口

## 适用场景

- 通过语音让 Mac 打开应用、回复邮件、查日历、执行多步任务
- 复用已有的 Claude 或 ChatGPT 订阅驱动桌面 agent，不另付积分费用
- 要求语音数据不出本机的本地语音控制场景
- 用本地小模型（如 qwen3-vl）执行打字输入的单步指令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Dardo is an agent for your computer that you control by talking.
> L34:  It thinks with the Claude or ChatGPT plan you already have, an API key, or a model of your own.
> L191: Claude Code with Sonnet 5.6 does the thinking, and Cohere Transcribe Nano writes down what you say, on your Mac. A

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 242
    line [32, 158, 172, 187, 203, 216, 220, 223, 223]
```

2026-12-24 32 → 2027-01-02 223（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `be7d51eda3c9` · [字段定义](../../DATASET.md)*
