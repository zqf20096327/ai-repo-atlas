# awf-project/cli

⭐ 50 · Go · EUPL-1.2 · 推送 2026-12-24 · [GitHub](https://github.com/awf-project/cli) · [官网](https://docs.awf-project.ai/cli) · 组织维护

**用 YAML 状态机编排 AI agent 工作流的 Go CLI**

以 Go 编写的 CLI 工具，将 AI agent 调用编排为 YAML 定义的状态机工作流，支持基于退出码、命令输出或表达式的条件转移。可通过 CLI 工具（Claude、Codex、Gemini、GitHub Copilot、Mistral Vibe、OpenCode）或 HTTP（OpenAI 兼容 API、Ollama、vLLM、Groq）调用 agent，提供会话恢复、token 追踪、MCP 代理审计、gRPC 插件系统、OpenTelemetry 追踪、JSONL 审计日志与 TUI 面板。README 含安全免责声明：工作流直接执行 shell 命令且默认无沙箱，不应运行来自不受信来源的 YAML。安装支持安装脚本、go install 与源码构建。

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
- 多 agent 接入：CLI 工具与 OpenAI 兼容 HTTP 双通道，带 prompt 模板与 token 追踪
- MCP 代理拦截并审计 agent 工具调用，含 OTel span 与结构化日志
- gRPC 插件系统、GitHub Releases 分发的 workflow packs、JSONL 审计与交换记录

## 适用场景

- 把多步 AI agent 任务定义成可复现、可审计的工作流
- 统一编排多个 agent CLI 工具与自建模型服务
- 需要对 agent 工具调用做拦截审计与分布式追踪的自动化流水线
- 在 Zed 等 ACP 兼容编辑器中以 agent 形式调用工作流

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: A Go CLI tool for orchestrating AI agents (Claude, Gemini, Codex, GitHub Copilot, Mistral Vibe, OpenCode, OpenAI-Com
> L12: - **Agent Steps** - Invoke AI agents via CLI tools (Claude, Codex, Gemini, GitHub Copilot, Mistral Vibe, OpenCode) 

## 星数曲线

```mermaid
xychart-beta
    title "awf-project/cli 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07", "2026-12-26"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-27 48 → 2026-12-26 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2c94bf6bc341` · [字段定义](../../DATASET.md)*
