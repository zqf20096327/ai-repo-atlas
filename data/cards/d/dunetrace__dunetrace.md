# dunetrace/dunetrace

⭐ 75 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/dunetrace/dunetrace) · [官网](https://dunetrace.com/) · 组织维护

**给 AI agent 加运行时可靠性层：实时检测并阻断故障**

面向运行 AI agent 的开发者，在请求路径中用确定性、零 LLM 的检查捕获故障：37 个检测器识别工具循环、重试风暴、成本飙升、记忆污染、委托死循环等信号，策略可在动作执行前阻断、切换模型或升级处理；并支持根因分析、自动策略修复与草稿 PR。提供 Python/TypeScript SDK、仪表盘、Slack/Webhook 告警、MCP server 与可选的 LLM 语义评估。需 Docker 部署本地服务，核心管线无需 LLM key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个零 LLM 结构检测器，其中 33 个在请求路径内、单次钩子低于 500μs
- 运行时策略可在 run 进行中停止/重定向/降级执行
- 根因分析自动应用策略修复或生成草稿 PR
- 支持 Claude Code/Cursor/Codex 的 MCP server，31 个查询工具

## 适用场景

- 生产环境中实时发现并阻断 agent 工具循环与重试风暴
- 检测写入 agent 记忆的注入指令（记忆污染）
- 为多 agent 协作排查委托死循环与交接信息丢失
- 通过 Slack/PagerDuty 接收 agent 故障告警与周报

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L20: **"is something breaking right now?"** with deterministic, zero-LLM checks on every run,
> L109: |1|**Sessions & Events**|Every run, every tool call, every LLM exchange: the raw data everything else is built on|
> L112: |4|**Runtime Prevention**|Policies that stop, redirect, or downgrade a run *while it's happening*, which no tracer

## 星数曲线

```mermaid
xychart-beta
    title "dunetrace/dunetrace 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-17", "2026-12-18"]
    y-axis "stars" 70 --> 76
    line [71, 73, 72, 73, 75, 75]
```

2026-11-19 71 → 2026-12-18 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `79f9425b5793` · [字段定义](../../DATASET.md)*
