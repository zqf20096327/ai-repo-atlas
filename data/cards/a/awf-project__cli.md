# awf-project/cli

⭐ 50 · Go · EUPL-1.2 · 推送 2026-12-08 · [GitHub](https://github.com/awf-project/cli) · [官网](https://docs.awf-project.ai/cli) · 组织维护

**以 YAML 工作流编排 AI Agent 的 Go CLI 工具**

通过 YAML 定义状态机工作流来编排多个 AI Agent（Claude、Gemini、Codex、GitHub Copilot、Mistral Vibe、OpenCode）及 OpenAI 兼容 HTTP 端点的命令行框架。提供条件转移、并行执行、循环、子工作流、重试退避、会话恢复与 token 跟踪；带 MCP 代理审计工具调用、gRPC 插件系统、OTel 分布式追踪、JSONL 审计日志与 TUI 面板。README 含安全免责声明：默认无沙箱、以用户权限执行 shell 命令，需审计 YAML 后方可运行。安装支持脚本、go install 与源码构建。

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

- YAML 状态机工作流：条件转移、并行、循环、子工作流与重试退避
- 7 种 Agent 接入：CLI 工具（Claude/Codex/Gemini 等）与 HTTP（OpenAI/Ollama/vLLM/Groq）
- MCP 代理拦截并审计 Agent 工具调用，带 OTel 追踪与 JSONL 审计日志
- gRPC 插件系统、工作流包分发、REST API 服务与 TUI 面板

## 适用场景

- 把多步骤 AI 任务定义为可复现的 YAML 工作流自动执行
- 对 Agent 的工具调用做拦截、审计与可观测追踪
- 通过 OpenAI 兼容 API 接入自建模型服务编排任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: A Go CLI tool for orchestrating AI agents (Claude, Gemini, Codex, GitHub Copilot, Mistral Vibe, OpenCode, OpenAI-Com
> L10: - **State Machine Execution** - Define workflows as state machines with conditional transitions based on exit codes
> L12: - **Agent Steps** - Invoke AI agents via CLI tools (Claude, Codex, Gemini, GitHub Copilot, Mistral Vibe, OpenCode) 

## 星数曲线

```mermaid
xychart-beta
    title "awf-project/cli 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-20", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-08 47 → 2026-12-08 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ca5ca124b9f0` · [字段定义](../../DATASET.md)*
