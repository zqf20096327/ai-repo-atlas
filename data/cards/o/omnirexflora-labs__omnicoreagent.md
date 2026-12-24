# omnirexflora-labs/omnicoreagent

⭐ 255 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 组织维护

**Python agent 运行时：策略门控、可恢复、带全链路记录的无人值守 agent**

面向需要在应用中无人值守运行 agent 的 Python 运行时，包含 harness（循环、工具、MCP 接入、上下文与记忆、子 agent、代码模式）以及治理层：每个动作前按 allow/ask/deny 策略检查，支持审批暂停与人工恢复、美元/令牌分层预算、沙箱执行（Docker/E2B/Modal/Daytona 等），进程崩溃后从 checkpoint 恢复且不静默重放非幂等调用，每次运行产出可读 trace 并导出至 OTLP/LangSmith/Opik/JSONL。可通过 Python、CLI 或 OmniServe HTTP 服务使用。要求 Python 3.12–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次动作前的策略门控（allow/ask/deny）与人工审批暂停恢复
- 崩溃恢复与幂等保护，中断调用不静默重放
- 每 run 一条完整 trace，导出 OTLP/LangSmith/Opik/JSONL
- 美元/令牌/调用/沙箱时长的分层预算控制

## 适用场景

- 把 agent 作为后台受控 worker，危险操作前人工审批
- 在 CI 中无头运行 agent 修复失败测试
- 对 agent 运行做成本与令牌预算控制
- 审计每次 agent 运行的轨迹、结果与训练记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L28: OmniCoreAgent is an **agent runtime** for Python. It includes the **harness**,
> L39: |**Control**|decided before every action|a policy (allow, ask a person, or refuse), approvals, budgets, a sandbox t
> L167: |**Serving**|`omniserve run --agent agent.py`: REST and SSE for runs, approvals, budgets, background tasks, traces

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-24"]
    y-axis "stars" 253 --> 256
    line [254, 255, 255]
```

2026-11-25 254 → 2026-12-24 255（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a5f0c2d9f451` · [字段定义](../../DATASET.md)*
