# belingud/yaicli

⭐ 19 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/belingud/yaicli) · [官网](https://belingud.github.io/yaicli/) · 个人维护

**终端里的命令行 AI 助手：对话、执行 shell 命令与代理任务**

YAICLI 是一个基于 Python 的命令行 AI 助手，通过 pip 安装后在终端内提供多种交互模式：持久对话、生成并执行 shell 命令、快速提问，以及只读规划模式。内置 12 个工具（文件读写/搜索、shell 执行、网页抓取/搜索、图像读取等）构成代理循环，模型可多步调用工具完成任务；每次工具调用需用户确认，并带风险分级、审计日志与工作区写入限制。支持 MCP 扩展工具、函数调用、图像输入、JSON 输出与脚本化使用，通过兼容层接入 30+ LLM 提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理循环：12 个内置工具开箱即用，模型多步规划并调用工具
- 安全机制：工具调用确认、shell 命令风险分级、审计日志、工作区写入限制与 /undo
- 脚本化支持：-p 模式、json/stream-json 输出、确定性退出码、非交互式审批
- 兼容层接入 OpenAI、Anthropic、Gemini、Ollama 等 30+ 提供商

## 适用场景

- 在终端不离开工作流的情况下向 AI 提问
- 用自然语言生成并执行 shell 命令
- 让代理多步完成仓库内文件分析、报告生成等任务
- 在脚本和 CI 中以 JSON 输出集成 AI 调用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: YAICLI is a powerful yet lightweight command-line AI assistant that brings the capabilities of Large Language Model
> L16: - **Tools out of the box** — 12 built-in tools load straight from the installed package; there is
> L86: - **Multi-step tasks**: the model plans, calls tools, reads results and continues — no manual

## 星数曲线

```mermaid
xychart-beta
    title "belingud/yaicli 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d52d8e5890c5` · [字段定义](../../DATASET.md)*
