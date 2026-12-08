# flightdeckhq/flightdeck

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/flightdeckhq/flightdeck) · [官网](https://flightdeck-hq.com) · 组织维护

**自托管二进制的 AI agent 可观测与控制平台**

以单个自托管二进制运行的 AI agent 观测与控制平面：将 agent 的每次 LLM 调用、工具调用与 MCP 调用实时汇总到一个仪表盘，并支持按 agent 设置 token 预算、MCP 服务器准入策略和 kill switch。接入方式包括 Claude Code 插件、Python sensor（pip 安装，patch Anthropic/OpenAI/litellm SDK）与 OpenTelemetry 上报；数据存 SQLite（可选 Postgres），提供集群视图、运行检查、成本估算与按 flavor 分组的分析。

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

- 单二进制自托管，仪表盘默认 http://localhost:4000，数据存 SQLite
- Python sensor 两行代码接入，拦截 Anthropic/OpenAI/google-genai/litellm 调用
- token 预算与 MCP 服务器准入/拦截策略在 agent 内执行
- kill switch 与自定义 directives，可停止单个或一类 agent

## 适用场景

- 在同一仪表盘实时查看团队所有 coding agent 与生产 agent 的调用
- 为各 agent 设置 token 预算并在超限时降级或拦截
- 统一允许或封锁某些 MCP 服务器
- 按 agent、模型、框架统计 token、延迟与估算成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L4:  An observability and control plane for AI agents: every LLM, tool and MCP call as it happens, with token budgets, M
> L118: Flightdeck is an observability and control plane for AI agents that you host yourself. Every LLM call, tool call a

## 星数曲线

```mermaid
xychart-beta
    title "flightdeckhq/flightdeck 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-08 27 → 2026-12-08 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f3f51140b44d` · [字段定义](../../DATASET.md)*
