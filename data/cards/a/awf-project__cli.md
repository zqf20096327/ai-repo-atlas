# awf-project/cli

⭐ 50 · Go · EUPL-1.2 · 推送 2026-12-31 · [GitHub](https://github.com/awf-project/cli) · [官网](https://docs.awf-project.ai/cli) · 组织维护

**编排 AI agent 与传统自动化任务的 Go CLI 工作流框架**

AWF 是一个用 Go 编写的 CLI 工具，通过 YAML 配置的工作流以状态机方式编排 AI agent 与传统自动化步骤，支持按退出码、命令输出或表达式进行条件转移、并行执行、循环、子工作流、重试与超时控制。Agent 步骤可通过 CLI 工具（Claude、Codex、Gemini、GitHub Copilot、Mistral Vibe、OpenCode）或 HTTP（OpenAI 兼容 API，含 Ollama、vLLM、Groq）调用，并提供 token 跟踪、MCP 代理审计、OTel 分布式追踪、JSONL 审计日志、gRPC 插件系统、TUI 与 HTTP REST API 服务。安装提供脚本、go install 与源码构建三种方式。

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

- YAML 状态机工作流：条件转移、并行、循环、子工作流、重试退避
- 多 provider 接入：CLI agent 工具与 OpenAI 兼容 HTTP 端点（Ollama/vLLM/Groq）
- MCP 代理拦截审计 agent 工具调用，OTel 追踪与 JSONL 审计日志
- gRPC 插件系统、Workflow Packs 分发、TUI 与 REST API 服务

## 适用场景

- 将多步 AI agent 调用编排为可复现、可审计的自动化流程
- 在团队内以 YAML 模板与 Workflow Packs 共享标准化工作流
- 通过 OpenTelemetry 与审计日志监控 agent 工作流执行
- 通过 ACP 将工作流暴露为编辑器可用的 agent 服务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: A Go CLI tool for orchestrating AI agents (Claude, Gemini, Codex, GitHub Copilot, Mistral Vibe, OpenCode, OpenAI-Com
> L12: - **Agent Steps** - Invoke AI agents via CLI tools (Claude, Codex, Gemini, GitHub Copilot, Mistral Vibe, OpenCode) 

## 星数曲线

```mermaid
xychart-beta
    title "awf-project/cli 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-07", "2027-01-02"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-04 49 → 2027-01-02 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `14408ce7e9d1` · [字段定义](../../DATASET.md)*
