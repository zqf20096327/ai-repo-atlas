# nshkrdotcom/codex_sdk

⭐ 28 · Elixir · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nshkrdotcom/codex_sdk) · 个人维护

**Elixir 开发者嵌入 OpenAI Codex agent 的 SDK**

面向 Elixir/BEAM 应用开发者的 SDK，通过封装本机安装的 Codex CLI，将 Codex agent 嵌入应用与工作流。提供线程的生命周期管理（启动/恢复/管理）、exec JSONL 与 app-server JSON-RPC 双传输、流式事件与结构化输出、OAuth 登录、审批钩子与沙箱策略、MCP 集成、实时语音与 STT→工作流→TTS 语音管线，以及遥测与用量统计。要求 Elixir 1.19 且必须预先安装 codex CLI，构建时需 Make 与 C++17 编译器。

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

- 封装本机 codex CLI，支持流式回合、会话恢复与 app-server 请求
- exec JSONL 与 app-server JSON-RPC 双传输，含本地 stdio 与远程 websocket
- SDK 管理的 OAuth 浏览器/设备码登录与 auth.json 持久化
- 通过共享核心注册表路由本地 Ollama OSS 后端

## 适用场景

- 在 Elixir 应用中嵌入 Codex agent 完成代码生成任务
- 为 Codex 会话构建审批流、沙箱策略与遥测观测
- 通过本地 Ollama 运行 OSS 模型配合 SDK 示例

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An Elixir SDK for embedding OpenAI's Codex agent in applications and workflows.
> L9: The SDK wraps the installed Codex CLI and supports streaming turns, session
> L73: You must have the `codex` CLI installed. Install it via npm or Homebrew:

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/codex_sdk 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-30"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-01 27 → 2026-12-30 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c6793e04ecbc` · [字段定义](../../DATASET.md)*
