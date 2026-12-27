# hecatehq/hecate

⭐ 25 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hecatehq/hecate) · [官网](https://hecate.sh) · 组织维护

**面向操作者的本地 AI 工作区与运行时：统一管理模型、代理与审批**

用 Go 编写的开源 AI 工作区与运行时，可在桌面应用、源码或 Docker 中运行，作为个人代理工作的控制平面。核心子系统包括：模型网关（OpenAI 兼容 Chat Completions 与 Anthropic 形态 Messages、故障转移、限速、用量可见性）、React 操作台 UI、原生任务运行时（agent_loop、审批、沙箱策略、工件）、外部代理 CLI 的 ACP 会话监督（含 Git diff 审查），以及 OpenTelemetry 可观测性。状态默认本地存储、网关绑定 loopback。README 声明为 pre-1.0，尚非生产级稳定基础设施。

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

- 模型网关：OpenAI 兼容与 Anthropic 形态接口、failover、限速、provider 健康检查
- 外部代理监督：通过 ACP 会话管理 Codex/Claude Code/Cursor Agent/Grok Build 等本地 CLI，含审批与 Git diff 审查
- 原生任务运行时：agent_loop、Work 策略、阻断式审批、重试/恢复、MCP 工具集成
- OpenTelemetry 轨迹/指标/日志与路由报告

## 适用场景

- 在本机集中管理多个模型 provider 与 API 路由
- 监督外部编码代理 CLI 的运行并审批高风险操作
- 为项目建立代理任务队列、策略与证据追踪

## 场景标签

`模型网关` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22:  AI workspace and runtime for projects, chats, providers, and supervised agents.
> L58: - **Gateway:** one local API for OpenAI-compatible Chat Completions,
> L65: - **External Agent supervision:** long-lived local ACP sessions for coding-agent

## 星数曲线

```mermaid
xychart-beta
    title "hecatehq/hecate 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-17", "2026-12-27"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-28 24 → 2026-12-27 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1f958fdfa13a` · [字段定义](../../DATASET.md)*
