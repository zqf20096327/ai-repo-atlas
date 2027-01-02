# hecatehq/hecate

⭐ 25 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hecatehq/hecate) · [官网](https://hecate.sh) · 组织维护

**本地优先的项目工作 AI 助手：集中管理编码代理与云/本地模型**

桌面应用形态的本地优先 AI 助手，围绕项目工作组织对话与任务。核心机制：三类后端接入（已安装编码代理、云模型 API、本地模型服务器），统一在 Inbox 中处理审批请求，在 Workspace changes 中查看文件 diff；原生任务受 Work policy 约束，编码代理在沙箱外运行需另行授权。提供模型网关（OpenAI/Anthropic 兼容格式、流式、failover、重试）、OpenTelemetry 可观测性、MCP 工具集成、bwrap/sandbox-exec 包装的沙箱策略。作者自述为 pre-1.0，文档提示阅读已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三类后端：编码代理（Claude Code、Codex、Gemini CLI 等）、云模型（OpenRouter、Fireworks AI 等）、本地模型（Ollama、LM Studio）
- 模型网关支持 OpenAI-compatible 与 Anthropic-shaped 两种格式、failover、重试与用量统计
- 审批收件箱与 Git diff 审查，编码代理可在浏览器关闭后继续在主机运行
- 可选 Docker 部署，桌面包覆盖 macOS Apple Silicon/Linux/Windows

## 适用场景

- 在一个界面里审查多个 AI 助手的文件改动与权限申请
- 让本地模型或云模型按只读策略执行项目任务
- 用两个并行 teammate 各自持有独立 Git checkout 对比两种实现方案
- 通过 hecate mcp bot 让本地机器人检查待办交接

## 场景标签

`AI 助手` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L145: |**Model gateway**|OpenAI-compatible Chat Completions, Anthropic-shaped Messages, streaming, vision, model discove
> L149: |**Tasks**|Native `agent_loop` Runs, globally reusable Work policies, one-time and cron Schedules with durable occ

## 星数曲线

```mermaid
xychart-beta
    title "hecatehq/hecate 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8cc798500c09` · [字段定义](../../DATASET.md)*
