# omnirexflora-labs/omnicoreagent

⭐ 256 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 个人维护

**给开发者的治理式 Python agent 运行时：策略检查、崩溃恢复、全程留痕**

一个 Python agent 运行时，面向需要在无人值守场景下受控运行的 agent：每次工具调用前按 allow/ask/deny 策略检查，模型调用前冻结预算，每步落检查点，崩溃后可恢复且不自动重放非幂等调用。支持 MCP 工具目录、沙箱执行（Docker/E2B/Modal 等）、子 agent、后台任务、长期目标与遥测导出（ATIF v2.0/OTLP/LangSmith/Opik）。需要 LLM API key，Python 3.12–3.14；默认策略拒绝宿主机 shell 命令。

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

- 每次工具调用前经 allow/ask/deny 策略门控，决策带策略哈希
- 逐步检查点与崩溃恢复，中断的非幂等调用不自动重放
- 美元/令牌/调用/沙箱时长多维预算限额，调用前冻结估算成本
- 轨迹导出 ATIF v2.0、OTLP、LangSmith、Opik、JSONL

## 适用场景

- 无人值守 agent 涉及支付等敏感操作时强制人工审批
- 长周期任务按目标推进，崩溃后从检查点继续
- 生产环境中给 agent 设预算与沙箱并全程留痕

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: OmniCoreAgent is a Python agent runtime. When it resumes the run, it doesn't repeat that call on its own. It tells 
> L49: - **Checks each tool call before it runs:** allow it, ask a person, or deny it.
> L60:  How a run works: your app calls OmniCoreAgent, which checks every tool call against a policy, with budgets and san

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 253 --> 257
    line [254, 255, 256, 256]
```

2026-12-04 254 → 2027-01-02 256（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e3f614bbdea5` · [字段定义](../../DATASET.md)*
