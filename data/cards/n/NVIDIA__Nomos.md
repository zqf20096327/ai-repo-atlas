# NVIDIA/Nomos

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NVIDIA/Nomos) · 组织维护

**给 AI Agent 的操作审批层：按上下文审查动作并签发执行凭证**

Nomos 位于 Agent 与工具之间：Agent 通过 council_authorize 提交待执行动作及其任务上下文，Nomos 校验身份与签名凭证，先按 OPA 规则判定，再由 LLM 主席设定阈值、委员会投票；批准则签发一次性签名执行凭证（Writ），由持有工具凭据的执行器按凭证内容执行并签署回执，拒绝则返回可执行的指导。决策记录入哈希链账本。提供 MCP/gRPC 接入与 NeMo Relay 插件，当前不接受外部贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OPA 规则先行 + LLM 委员会判断的分级审批机制
- 签名回执作为认证证据，未经核实的声明不足以支撑状态变更动作
- 批准动作获一次性签名 Writ，执行器核验后按内容执行
- 决策记录入哈希链账本

## 适用场景

- 限制编码类 IDE Agent 在 shell 中超出任务范围的操作
- 为 Agent 驱动的部署、迁移和基础设施变更设门禁
- 测试 LLM 审查者面对越狱与混淆命令的表现

## 场景标签

`Agent 框架` `网络安全` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L12: Keep your agent, its framework and its model. Nomos sits between the agent and
> L72: 1. **Decide (steps 1–7).** The agent calls `council_authorize` with the exact
> L194: Nomos is built for integration with NVIDIA NeMo Agent Toolkit and speaks MCP for

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Nomos 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 10 --> 34
    line [12, 20, 22, 24, 25, 26, 27, 28, 29, 32, 32]
```

2026-11-07 12 → 2026-12-08 32（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e1af6420540f` · [字段定义](../../DATASET.md)*
