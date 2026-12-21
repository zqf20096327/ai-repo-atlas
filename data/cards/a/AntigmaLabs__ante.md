# AntigmaLabs/ante

⭐ 2,414 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**给终端用户的离线优先编码 agent 运行时（Rust 单二进制）**

约 15 MB 的自包含 Rust 二进制 agent harness，零运行时依赖。接入云 API（BYO API key）或使用内置本地推理引擎运行 GGUF 模型，无需 API key；支持交互 TUI、headless JSONL、server 守护进程、编辑器 ACP（Zed/JetBrains）与 Slack/Discord 网关等运行方式。行为通过 settings profile 定义（可替换系统提示词），`/term` 可编排 Claude Code/Codex 等其他 agent 会话。安装用 curl 脚本，macOS/Linux 支持，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置本地推理引擎，支持 GGUF 模型与自适应上下文（低至 32K），无需 API key
- 单二进制多模式运行：TUI、headless JSONL、server、ACP、Gateway
- settings profile 可替换系统提示词、工具集与权限，`--profile` 按运行切换
- `/term` 编排其他 agent CLI 的持久交互会话

## 适用场景

- 在终端或 CI 中以 headless 模式运行编码任务
- 无网络/API key 环境下用本地模型跑完整 agent 循环
- 在本地模型上处理敏感文件而不外发内容
- 用同一二进制按 profile 切换不同用途的 agent 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L48: - **Self-contained.** Ante installs and runs a hardware-matched inference engine itself, finds models on disk, esti

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2015 --> 2450
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059, 2068, 2106, 2119, 2176, 2191, 2223, 2250, 2269, 2247, 2262, 2302, 2344, 2377, 2414]
```

2026-11-26 2,051 → 2026-12-21 2,414（+363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `61f68d7fe673` · [字段定义](../../DATASET.md)*
