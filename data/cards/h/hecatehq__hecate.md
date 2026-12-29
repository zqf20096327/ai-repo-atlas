# hecatehq/hecate

⭐ 25 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hecatehq/hecate) · [官网](https://hecate.sh) · 组织维护

**个人 agent 工作的本地控制台：网关路由、审批与监督**

面向需要统一管理 agent 工作的开发者/运维者，提供模型网关（OpenAI 兼容 Chat Completions 与 Anthropic 形状 Messages）、React 操作台、原生 agent_loop 任务运行时、外部编码 agent CLI 的 ACP 会话监督、审批与 Git diff 检查，以及 OpenTelemetry 观测。状态为 pre-1.0，自带 report-only QA 工作流，沙箱非容器级隔离；桌面端 macOS Apple Silicon 经启动测试，Linux/Windows 仍为实验性。MIT 许可，可桌面应用、源码或 Docker 运行。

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

- 本地模型网关：OpenAI 兼容与 Anthropic 形状 Messages、failover、用量可见
- 外部 agent 监督：Codex、Claude Code、Grok Build、Cursor Agent 的 ACP 会话与审批
- ACP stdio 端点让兼容编辑器使用原生任务运行时
- OpenTelemetry 追踪/指标/日志与本地 trace 视图

## 适用场景

- 在本机统一管理多个模型 provider 与聊天路由
- 监督外部编码 agent CLI 的审批与 diff 回看
- 为个人与项目级 agent 工作保留证据与用量记录

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22:  AI workspace and runtime for projects, chats, providers, and supervised agents.
> L58: - **Gateway:** one local API for OpenAI-compatible Chat Completions,
> L63: - **Native runtime:** queued task runs, tool-calling `agent_loop`, approvals,

## 星数曲线

```mermaid
xychart-beta
    title "hecatehq/hecate 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-29"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-30 24 → 2026-12-29 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `36772d6ca073` · [字段定义](../../DATASET.md)*
