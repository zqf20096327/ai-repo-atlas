# awf-project/cli

⭐ 50 · Go · EUPL-1.2 · 推送 2026-12-22 · [GitHub](https://github.com/awf-project/cli) · [官网](https://docs.awf-project.ai/cli) · 组织维护

**用 YAML 状态机编排 AI agent 工作流的 Go CLI**

以状态机方式编排 AI agent 的命令行工具：工作流用 YAML 定义，按退出码、命令输出或表达式做条件转移；通过 CLI 工具或 HTTP 直连方式调用 Claude、Codex、Gemini、GitHub Copilot、Mistral Vibe、OpenCode 等 agent，以及 OpenAI 兼容 API（Ollama、vLLM、Groq）。提供技能与角色注入、多轮会话、MCP 代理审计、并行/循环/子工作流、重试与超时、JSONL 审计日志、OTel 分布式追踪、gRPC 插件系统、TUI 与 REST API 服务。通过安装脚本、go install 或源码构建安装。README 附带安全声明：默认无沙箱，命令以用户权限执行。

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

- YAML 状态机工作流：条件转移、并行、循环、子工作流、重试与超时
- 多 provider 接入：CLI 方式（Claude/Codex/Gemini 等 6 种）与 OpenAI 兼容 HTTP 直连
- MCP 代理拦截与审计 agent 工具调用，OTel 追踪与 JSONL 审计日志
- gRPC 插件系统与工作流包分发（GitHub Releases + 校验和验证）

## 适用场景

- 把多步 AI agent 任务写成可复现的 YAML 工作流来运行
- 需要对 agent 工具调用做审计与追踪的自动化流水线
- 用本地推理后端（Ollama/vLLM）以 OpenAI 兼容接口驱动工作流
- 在编辑器（Zed、acp.nvim）中通过 ACP 协议调用工作流 agent

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: A Go CLI tool for orchestrating AI agents (Claude, Gemini, Codex, GitHub Copilot, Mistral Vibe, OpenCode, OpenAI-Com
> L12: - **Agent Steps** - Invoke AI agents via CLI tools (Claude, Codex, Gemini, GitHub Copilot, Mistral Vibe, OpenCode) 

## 星数曲线

```mermaid
xychart-beta
    title "awf-project/cli 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-07", "2026-12-23"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-24 48 → 2026-12-23 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `096aeceeb98e` · [字段定义](../../DATASET.md)*
