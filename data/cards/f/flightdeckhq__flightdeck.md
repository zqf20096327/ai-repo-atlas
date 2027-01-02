# flightdeckhq/flightdeck

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/flightdeckhq/flightdeck) · [官网](https://flightdeck-hq.com) · 组织维护

**AI agent 舰队的自托管可观测与控制平面**

以单个二进制提供的自托管观测与控制平面：agent 的每次 LLM、tool 与 MCP 调用实时流入一个 dashboard，可在其上设置 token 预算、放行或阻断 MCP server、下发 kill switch 停止单个或整类 agent。接入方式包括 Claude Code 插件（`flightdeck connect claude-code`）与 Python sensor（patch Anthropic/OpenAI/google-genai/litellm SDK），另支持 OpenTelemetry 上报与子 agent 会话拆分。数据存 SQLite（可选 Postgres），支持 Linux/macOS/Windows 的 amd64 与 arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 fleet 时间线：LLM/tool/MCP 调用与策略事件按 agent 展示
- 按 agent flavor 的 token 预算（警告/降级模型/阻断）与 MCP server 策略
- kill switch 与自定义 directives，从 dashboard 停止 agent
- Claude Code 插件与 Python sensor 两种接入，另支持 OpenTelemetry

## 适用场景

- 集中监控团队运行的多台机器上的 coding agent 与生产 agent
- 给 agent 设置 token 预算与成本上限并按模型统计费用
- 统一管控 agent 可访问的 MCP server 并在异常时一键停止

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L4:  An observability and control plane for AI agents: every LLM, tool and MCP call as it happens, with token budgets, M
> L120: Flightdeck is an observability and control plane for AI agents that you host yourself. Every LLM call, tool call a

## 星数曲线

```mermaid
xychart-beta
    title "flightdeckhq/flightdeck 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 37, 38, 40, 41, 41]
```

2026-12-04 34 → 2027-01-02 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a2db1a86740e` · [字段定义](../../DATASET.md)*
