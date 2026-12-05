# AntigmaLabs/ante

⭐ 2,059 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**零依赖的终端 coding agent 运行时：本地或云端多模型驱动**

Ante 是约 15 MB 的单文件 Rust 二进制 agent harness，无运行时依赖。提供交互 TUI、headless 一次性任务、stdio/Unix socket/WebSocket 服务器、编辑器 ACP（Zed/JetBrains）与 Slack/Discord gateway 五种运行模式。内置本地推理引擎，支持 GGUF 模型与自适应上下文（最小 32K）；也可接入 Anthropic、OpenAI、Gemini、DeepSeek、Grok、OpenRouter 等云 API。支持通过 profile 文件替换系统提示词、工具集与技能，`/term` 可编排其他 agent 会话，JSONL 输出与 Rust SDK 支持被程序化调用。macOS/Linux 安装，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、零运行时依赖，含本地推理引擎与离线模式
- 五种运行模式：TUI、headless、serve、ACP、gateway
- settings profile 可替换系统提示词、工具集与权限
- `/term` 编排 Claude Code/Codex 等其他 agent 会话

## 适用场景

- 无 API key 的本地离线 coding agent
- CI 或脚本中以 JSONL headless 模式运行 agent 任务
- 敏感文件用本地模型处理、不上传远端
- 在 Zed/JetBrains 中通过 ACP 驱动 agent

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L22: We care about **the harness, not a co-trained model or a secret prompt**. The harness and the model are a dynamic d

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2050 --> 2060
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059]
```

2026-11-26 2,051 → 2026-12-05 2,059（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `05020e7cf5ee` · [字段定义](../../DATASET.md)*
