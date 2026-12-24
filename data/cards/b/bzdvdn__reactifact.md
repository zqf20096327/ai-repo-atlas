# bzdvdn/reactifact

⭐ 82 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**面向开发者的类型化 Flow 图 Python agent 运行时，内置可审计与确定性重放**

Reactifact 是用于构建可审计 Python agent 的运行时库：以类型化节点、类型化工件与生命周期端口声明 Flow 图，由工件状态推导执行顺序，内置契约校验、阶段编排、HITL 可恢复审批、ScenarioLab 场景测试、数据集评测、追踪与确定性重放。每次运行生成 context_hash 与溯源链接，答案引用来源且数值由 Python 计算而非模型给出。以 PyPI 包分发，核心仅三个依赖，可离线运行、无需 API key。面向需要可追溯、可测试 agent 流程的 Python 开发者。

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

- 类型化 Flow 图与生命周期端口，执行顺序由工件状态推导
- 版本化工件与溯源（provenance）链接，支持确定性重放与 context_hash 校验
- 契约、场景测试、数据集评测、追踪与 CI 门禁内置于同一运行时
- 同一 pipeline 以库、CLI、HTTP 服务、daemon 或 MCP 工具形式运行

## 适用场景

- 构建需要答案可溯源、运行可重放的知识助手
- 多步骤 agent 流程的契约校验与 CI 评测门禁
- 以 MCP 工具或 HTTP 服务形式暴露 agent 流程
- 带审批环节（HITL）的支持型 agent，如下单退款审批

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: Reactifact is a Python runtime for **typed, reactive agent graphs**. A `Flow`
> L104: The same typed pipeline runs as a library, CLI, HTTP service, daemon or MCP
> L28: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 52 --> 84
    line [55, 54, 68, 69, 70, 82, 82]
```

2026-12-05 55 → 2026-12-24 82（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `877bd73913c5` · [字段定义](../../DATASET.md)*
