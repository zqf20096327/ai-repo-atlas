# awf-project/cli

⭐ 50 · Go · EUPL-1.2 · 推送 2026-12-18 · [GitHub](https://github.com/awf-project/cli) · [官网](https://docs.awf-project.ai/cli) · 组织维护

**用 YAML 状态机编排多个 AI Agent 的 Go CLI 工具**

AI Workflow Framework 的 CLI：把多步骤 Agent 任务定义为 YAML 状态机工作流，支持条件跳转、循环、并行、子工作流、重试与超时。Agent 步骤可通过 CLI 工具（Claude、Codex、Gemini 等）或 HTTP（OpenAI 兼容 API、Ollama、vLLM、Groq）调用，附 token 跟踪、会话续传、MCP 代理审计、JSONL 审计日志与 OTel 追踪，并提供 TUI、REST API 服务器与 ACP Agent 服务器。面向需要确定性编排 AI Agent 的开发者，README 警示无沙箱、命令以用户权限直接执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | EUPL-1.2 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 状态机工作流：条件跳转、并行、循环、子工作流、重试与超时
- 多 Provider 调用：CLI 工具（Claude/Codex/Gemini 等）与 OpenAI 兼容 HTTP（Ollama/vLLM/Groq）
- MCP 代理拦截与审计 Agent 工具调用，附 JSONL 审计日志与 OpenTelemetry 追踪
- 提供 TUI、HTTP REST API 服务器与 ACP Agent 服务器多种运行形态

## 适用场景

- 把多步骤 Agent 任务写成可复现的 YAML 工作流
- 审计和追踪 Agent 对系统 shell 与工具的调用
- 通过 REST API 或 ACP 编辑器集成触发工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: A Go CLI tool for orchestrating AI agents (Claude, Gemini, Codex, GitHub Copilot, Mistral Vibe, OpenCode, OpenAI-Com
> L12: - **Agent Steps** - Invoke AI agents via CLI tools (Claude, Codex, Gemini, GitHub Copilot, Mistral Vibe, OpenCode) 

## 星数曲线

```mermaid
xychart-beta
    title "awf-project/cli 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-03", "2026-12-07", "2026-12-18"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-19 47 → 2026-12-18 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82e5c0cc4b7c` · [字段定义](../../DATASET.md)*
