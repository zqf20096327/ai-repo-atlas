# omnirexflora-labs/omnicoreagent

⭐ 256 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 个人维护

**给开发者治理无人值守 agent 的 Python 运行时**

面向开发者的 Python agent 运行时，围绕无人值守场景提供治理机制：每次工具调用前按 allow/ask/deny 策略检查，按步与按调用做检查点使运行可在 SIGKILL 后恢复且不自动重放非幂等调用，所有步骤留痕并可导出 ATIF v2.0、OTLP、LangSmith、Opik、JSONL。支持预算限额（美元/令牌/调用/沙箱秒）、Docker/E2B/Modal 等沙箱执行、MCP 服务器接入、子代理、目标型长任务、OmniServe REST/SSE 服务。需 Python 3.12-3.14。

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

- 每次工具调用前经策略检查（allow/ask/deny），决策记录策略哈希
- 按步检查点使运行可在崩溃后恢复，不自动重放非幂等调用
- 美元/令牌/调用数/沙箱秒多级预算，模型调用前预扣估算成本
- Python 函数与 MCP 服务器（stdio/SSE/HTTP/OAuth）统一工具目录

## 适用场景

- 让 agent 执行涉及付款/退款等敏感操作并要求人工审批
- 在 CI 中以 headless 模式跑修复测试类任务并留轨迹
- 构建需在崩溃后从检查点续跑的后台 agent
- 为团队提供带鉴权与预算的 agent REST/SSE 服务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: OmniCoreAgent is a Python agent runtime. When it resumes the run, it doesn't repeat that call on its own. It tells 
> L118: |**Tools & MCP**|Python functions and MCP servers (stdio, SSE, streamable HTTP, OAuth) in one catalog; parallel ba
> L130: |**OmniServe**|`omniserve run --agent agent.py` exposes REST and SSE endpoints for runs, approvals, budgets, backg

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-26", "2026-12-31"]
    y-axis "stars" 253 --> 257
    line [254, 255, 256, 256]
```

2026-12-02 254 → 2026-12-31 256（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1b40d18da6b2` · [字段定义](../../DATASET.md)*
