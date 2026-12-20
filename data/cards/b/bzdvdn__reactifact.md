# bzdvdn/reactifact

⭐ 70 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**给 Python 开发者的类型化流程图 agent 运行时，强调可审计与可重放**

Reactifact 是一个 Python 库形式的 agent 运行时：用户声明类型化节点、类型化工件（artifacts）和可选的阶段（stages），运行时根据工件状态推导执行顺序，而非手工连线。内置契约校验、场景测试（ScenarioLab）、数据集评估、追踪与确定性重放，每个派生工件记录溯源并携带 context_hash。核心仅依赖 pydantic、httpx、python-dotenv，本地运行、无需 API key；同一管道可作为库、CLI、HTTP 服务、daemon 或 MCP 工具运行。LLM 调用通过 LLMProvider 注入，可选、不强制。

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

- 类型化 Flow 图：节点按类型声明输入/输出，运行时从工件状态推导调度
- 内置契约、场景测试、数据集评估、追踪与确定性重放（context_hash）
- 一个管道四种表面：CLI / HTTP(SSE+OpenAPI) / daemon / MCP
- HITL 以 PendingQuestion 可恢复状态实现，作为下一轮聊天继续

## 适用场景

- 跨多数据源的知识助手，回答需引用来源且可重放验证
- 多步骤 agent 组合搜索、验证、计算与人工审批
- 在 CI 中用一条命令跑契约、场景与数据集评估门禁

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: Reactifact is a Python runtime for **typed, reactive agent graphs**. A `Flow`
> L28: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis
> L104: The same typed pipeline runs as a library, CLI, HTTP service, daemon or MCP

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 53 --> 71
    line [55, 54, 68, 69, 70, 70]
```

2026-12-05 55 → 2026-12-20 70（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b0de68df186e` · [字段定义](../../DATASET.md)*
