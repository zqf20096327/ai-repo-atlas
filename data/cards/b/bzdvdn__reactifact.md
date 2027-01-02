# bzdvdn/reactifact

⭐ 94 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**面向 Python agent 开发者的类型化流程图运行时，内置溯源与确定性回放**

Reactifact 是一个 Python 库形态的 agent 图运行时：开发者声明类型化节点、类型化工件（artifacts）与可选 stage，运行时依据工件状态推导执行顺序。内置契约校验、ScenarioLab 场景测试、数据集评测、typed traces、可查询溯源与确定性回放，并提供库/CLI/HTTP 服务/守护进程/MCP 工具五种运行形态。核心仅三个依赖、离线运行、无需 API key；LLM 为可选注入的 provider，含 FakeLLM/ReplayLLM 用于无 key 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化 Flow 图：按工件状态推导派发，支持 stage、join、branch 与生命周期端口
- 每个答案携带输入链接与 context hash，已完成运行可确定性回放
- 契约、场景、评测、追踪与回放内置同一运行时，一条 CI 命令做门禁
- HITL 审批作为可恢复状态实现，确定性 yes/no 解析器加可选 LLM 兜底

## 适用场景

- 构建需要审计溯源与可复现运行的 agent 流水线
- 为 agent 项目做契约校验、场景测试与数据集评测的 CI 门禁
- 需要人工审批介入的 agent 流程（如退款审批）
- 以 CLI、HTTP 服务或 MCP 工具形式部署同一 pipeline

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: Reactifact is a Python runtime for **typed, reactive agent graphs**. A `Flow`
> L28: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis
> L284: |LangGraph-style imperative graph / CrewAI / LangChain|Reactifact|

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 98
    line [55, 54, 68, 69, 70, 82, 83, 94, 94]
```

2026-12-05 55 → 2027-01-02 94（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d5ccf0f8a45e` · [字段定义](../../DATASET.md)*
