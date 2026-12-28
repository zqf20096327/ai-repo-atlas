# omnirexflora-labs/omnicoreagent

⭐ 256 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 组织维护

**面向无人值守 agent 的 Python 运行时：策略检查+断点恢复**

OmniCoreAgent 是一个 Python agent 运行时，为无人值守运行的 agent 提供治理能力：每次工具调用前按 allow/ask/deny 规则检查，模型调用前预估并扣留预算成本，逐步记录检查点使运行可在 SIGKILL 后恢复且不自动重复非幂等调用。支持 MCP 服务器、沙箱执行（Docker/E2B/Modal 等）、子 agent、后台任务、会话记忆，并将轨迹导出为 ATIF v2.0、OTLP、LangSmith 等格式。通过 pip 安装，需 Python 3.12-3.14 与 LLM API key。维护者以两个参考应用（Repository Steward、Support Desk）做故障注入测试并列出 69 项问题记录。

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

- 工具调用前策略检查：allow/ask/deny，决策哈希随记录保存
- 逐步检查点使运行在 SIGKILL 后恢复，不自动重复非幂等调用
- 按美元/令牌/调用数/沙箱秒数设定预算，调用前扣留预估成本
- 轨迹导出 ATIF v2.0、OTLP、LangSmith、Opik、JSONL

## 适用场景

- 让 agent 执行退款等敏感操作，人工审批后再执行
- 服务器上无人值守运行后台 agent 并在崩溃后继续任务
- 按应用/会话/agent 维度限制模型调用成本
- 在 CI 中无头运行 agent 并产出可审计轨迹

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: OmniCoreAgent is a Python agent runtime. When it resumes the run, it doesn't repeat that call on its own. It tells 
> L47: It also does three things you would otherwise build yourself:
> L58:  How a run works: your app calls OmniCoreAgent, which checks every tool call against a policy, with budgets and san

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-26", "2026-12-28"]
    y-axis "stars" 253 --> 257
    line [254, 255, 256, 256]
```

2026-11-29 254 → 2026-12-28 256（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `612f2e0826e6` · [字段定义](../../DATASET.md)*
