# flightdeckhq/flightdeck

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/flightdeckhq/flightdeck) · [官网](https://flightdeck-hq.com) · 组织维护

**自托管单二进制的 AI agent 可观测与控制面板**

一个自托管的 AI agent 可观测性与控制平面：通过 Claude Code 插件或 Python sensor（patch Anthropic/OpenAI/litellm 调用）把 LLM 调用、工具与 MCP 调用实时汇聚到一个 fleet 时间线面板，支持按 agent 设 token 预算、放行/阻断 MCP 服务器、仪表盘上直接停止单个或全部 agent。数据存 SQLite，支持 Postgres。面向运行多个 coding 与生产 agent 的开发者与团队。覆盖 LangChain、LangGraph、CrewAI、LlamaIndex 等框架的 LLM 调用与子 agent 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制自托管，Linux/macOS/Windows amd64/arm64 多渠道安装
- fleet 时间线实时展示 LLM/工具/MCP 调用与策略事件
- token 预算、MCP 服务器策略与 kill switch 在 agent 内强制执行
- 按 agent/模型/框架/主机的用量与成本分析

## 适用场景

- 在仪表盘上集中查看团队所有 agent 的调用、token 与成本
- 为 agent 设置 token 预算并在超限时降级或阻断
- 按策略放行或阻断全队或单类 agent 的 MCP 服务器
- 紧急停止失控或异常的 agent 运行

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  See and control every AI agent you run, from one self-hosted binary.
> L118: Flightdeck is an observability and control plane for AI agents that you host yourself. Every LLM call, tool call a
> L145: The sensor meters every LLM call a framework makes through the Anthropic, OpenAI or google-genai SDK or litellm, l

## 星数曲线

```mermaid
xychart-beta
    title "flightdeckhq/flightdeck 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 32 --> 42
    line [33, 34, 35, 36, 37, 38, 40, 41]
```

2026-12-02 33 → 2026-12-31 41（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6fa356f066f1` · [字段定义](../../DATASET.md)*
