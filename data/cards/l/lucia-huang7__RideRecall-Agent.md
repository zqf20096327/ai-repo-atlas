# lucia-huang7/RideRecall-Agent

⭐ 40 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/lucia-huang7/RideRecall-Agent) · 个人维护

**网约车客服有状态 Agent：带证据溯源的行程争议处理**

基于 FastAPI + Vue + SQLite + Chroma + MCP 的有状态客服 Agent，处理网约车行程扣费争议。核心机制：持久记忆保存会话与申索修订版本、策略 RAG 与只读 MCP 工具提供证据、本地 Qwen3 生成结构化更正与回复计划；案例操作带专家转交、用户确认与原子写入等防护。作者给出本地 Qwen3 4B 在 100 合成对话上的评测结果，并注明数据为模拟、评测范围与部署要求另见文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久记忆：恢复会话与申索修订，区分乘客陈述与行程事实
- 证据溯源：策略 RAG + 只读 MCP 工具，回复附来源审计
- 防护式案例操作：专家转交、显式确认、原子 SQLite 写入
- 附带行为契约与上下文保持的评测协议与基准

## 适用场景

- 构建需要跨轮记忆与版本化状态的服务型 Agent
- 参考证据溯源（RAG+MCP）客服系统的实现方式
- 复用其合成对话评测协议评估 Agent 行为契约

## 场景标签

`RAG` `模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: A stateful ride-support agent with durable memory, versioned claims and evidence-grounded replies. Python · FastAPI 
> L18: - **Evidence-grounded analysis:** policy RAG and read-only MCP supply evidence; local Qwen3 produces structured cor

## 星数曲线

```mermaid
xychart-beta
    title "lucia-huang7/RideRecall-Agent 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-12-06"]
    y-axis "stars" 14 --> 42
    line [16, 19, 40, 40]
```

2026-11-01 16 → 2026-12-06 40（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `99e138ded47c` · [字段定义](../../DATASET.md)*
