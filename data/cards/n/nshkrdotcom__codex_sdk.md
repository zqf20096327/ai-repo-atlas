# nshkrdotcom/codex_sdk

⭐ 28 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/codex_sdk) · 个人维护

**在 Elixir 应用中嵌入 OpenAI Codex agent 的 SDK**

面向 Elixir/BEAM 开发者的 SDK，封装已安装的 Codex CLI，将 Codex agent 线程嵌入应用与工作流。支持流式回合、会话恢复、exec JSONL 与 app-server JSON-RPC 两种传输通道，提供原生 OAuth 登录、审批钩子与沙箱策略、MCP 集成、Realtime API 语音与 STT→Workflow→TTS 管线、遥测与用量统计。模型目录与默认选择策略委托给共享核心 cli_subprocess_core；支持通过 Ollama 后端运行本地模型。要求 Elixir 1.19 与已安装的 codex CLI，构建需 Make 与 C++17 编译器。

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

- 封装 Codex CLI，支持流式回合与线程恢复
- exec JSONL 与 app-server JSON-RPC 双传输通道
- 原生 OAuth 浏览器/设备码登录与 auth.json 持久化
- 通过 Ollama 后端运行本地模型（如 llama3.2）

## 适用场景

- 在 Elixir 后端服务中嵌入 Codex agent 执行代码生成任务
- 通过 app-server 长连接管理有状态的 agent 会话
- 接入 Realtime API 实现双向语音交互
- 用本地 Ollama 模型跑通 SDK 示例套件

## 场景标签

`代码生成` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An Elixir SDK for embedding OpenAI's Codex agent in applications and workflows.
> L9: The SDK wraps the installed Codex CLI and supports streaming turns, session
> L72: You must have the `codex` CLI installed. Install it via npm or Homebrew:

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/codex_sdk 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-16", "2026-12-20"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-21 27 → 2026-12-20 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `39553a0bbc53` · [字段定义](../../DATASET.md)*
