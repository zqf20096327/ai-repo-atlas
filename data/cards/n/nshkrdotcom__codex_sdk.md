# nshkrdotcom/codex_sdk

⭐ 28 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/codex_sdk) · 个人维护

**在 Elixir 应用中嵌入 OpenAI Codex agent 的 SDK**

Elixir 编写的 SDK，通过包装本机安装的 Codex CLI，将 Codex agent 嵌入 Elixir 应用与工作流。支持流式回合、会话恢复、app-server JSON-RPC 传输、原生 OAuth 登录、审批钩子与沙箱策略、MCP 工具集成、Realtime API 双向语音及 STT→Workflow→TTS 语音管线。依赖系统已安装的 codex CLI 与 ChatGPT 账号或 API key 认证；构建需要 Make 与 C++17 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包装 Codex CLI，支持流式回合与会话恢复
- 提供 exec JSONL 与 app-server JSON-RPC 双传输通道
- 原生 OAuth 登录（浏览器/设备码，适配 WSL/SSH/CI 环境）
- 支持 Realtime API 双向语音与非实时 STT→TTS 语音管线

## 适用场景

- 在 Elixir/BEAM 应用中嵌入 Codex agent 执行代码生成任务
- 通过 app-server 传输维护有状态的多回合会话
- 用本地 Ollama 模型运行示例与 OSS 路由
- 接入 Realtime API 构建语音交互应用

## 场景标签

`编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An Elixir SDK for embedding OpenAI's Codex agent in applications and workflows.
> L9: The SDK wraps the installed Codex CLI and supports streaming turns, session
> L72: You must have the `codex` CLI installed. Install it via npm or Homebrew:

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/codex_sdk 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-25 27 → 2026-12-24 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `bf53b1869fbe` · [字段定义](../../DATASET.md)*
