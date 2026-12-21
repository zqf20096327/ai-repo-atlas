# hecatehq/hecate

⭐ 25 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hecatehq/hecate) · [官网](https://hecate.sh) · 组织维护

**面向个人操作者的 AI 工作区与运行时：统一管理模型、代理与审批**

用 Go 编写的开源 AI 工作区与运行时，以本地控制平面形式运行：提供模型网关（OpenAI 兼容 Chat Completions 与 Anthropic 形状 Messages、故障转移、用量统计）、React 操作台、原生任务 agent_loop、外部编码代理 CLI 的 ACP 监督会话、审批与 Git diff 审查、OpenTelemetry 可观测性。可通过桌面应用、源码或 Docker 运行，状态默认存本地、网关绑定回环地址。声明处于 pre-1.0，尚非生产稳定基础设施。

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

- 本地模型网关：OpenAI 兼容与 Anthropic 形状 API、故障转移、限流与用量可见性
- 外部代理监督：Codex、Claude Code、Cursor Agent、Grok Build 的本地 ACP 会话与审批
- 原生任务运行时：agent_loop、Work policy、定时调度、审批与重试/恢复
- OpenTelemetry 追踪/指标/日志与本地 trace 视图

## 适用场景

- 在一台机器上统一路由多个模型提供商并查看用量
- 监督本地编码代理 CLI 的执行并审批风险操作
- 为 ACP 兼容编辑器提供带策略与证据链的任务运行时
- 以项目为单位组织代理工作并留存 diff 与 trace 证据

## 场景标签

`模型网关` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L41: Hecate is an AI workspace and runtime for people who want one place for
> L58: - **Gateway:** one local API for OpenAI-compatible Chat Completions,
> L95: |**Is Hecate a model gateway?**|Yes, but the gateway is one subsystem. It exists so chats, tasks, external tools, a

## 星数曲线

```mermaid
xychart-beta
    title "hecatehq/hecate 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-17", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c08301430c84` · [字段定义](../../DATASET.md)*
