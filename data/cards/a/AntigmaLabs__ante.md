# AntigmaLabs/ante

⭐ 2,262 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**自带推理引擎的 Rust 单二进制终端编码 agent 运行时**

一个约 15 MB 的 Rust 编译二进制、零运行时依赖的 agent harness，可在终端交互、headless CI、编辑器（ACP）、Slack/Discord 网关或作为 SDK 驱动。支持 BYO API key（多家云模型端点）或内置本地 GGUF 推理，无需联网。机制上以 settings profile 定义整个 agent（含替换 system prompt），支持 MCP 服务器、JSONL headless 输出、会话恢复、/term 终端编排其他 agent CLI。安装用 curl 脚本（macOS/Linux，Windows 走 WSL），/term 功能依赖 tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 15 MB 单二进制，内置 Grep/git 等原语，零运行时依赖
- 内置本地推理引擎，自动下载模型与引擎，上下文自适应最低 32K
- 支持 Anthropic/OpenAI/Gemini/DeepSeek 等云 API 或自定义端点
- JSONL headless/daemon 输出、会话恢复、SDK（ante-sdk/ante-llm）

## 适用场景

- 在终端用本地模型离线跑编码任务且不上传敏感文件
- 在 CI 管道或脚本中 headless 调用编码 agent
- 用同一二进制按 profile 切换不同 agent 行为
- 编排并对比 Claude Code/Codex 等已有 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L145: Start a session by running `ante` in your project directory. If prompted, open `/providers` to sign in or paste an

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2030 --> 2290
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059, 2068, 2106, 2119, 2176, 2191, 2223, 2250, 2269, 2247]
```

2026-11-26 2,051 → 2026-12-16 2,247（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1d9ed321a9ac` · [字段定义](../../DATASET.md)*
