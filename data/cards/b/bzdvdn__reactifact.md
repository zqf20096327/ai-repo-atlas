# bzdvdn/reactifact

⭐ 70 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**Python 响应式 agent 运行时：typed artifacts 为状态，免画图**

Reactifact 是一个 Python 库形式的 agent 运行时：用户声明 typed artifacts 与 @step，运行时根据已有 artifacts 推导执行路径，无需手工连线图。内置 contracts、scenarios、dataset 评测、traces 与确定性 replay，本地优先，仅需 3 个核心依赖（pydantic/httpx/python-dotenv），无 API key 也可运行。同一 pipeline 可作为库、CLI、HTTP 服务、daemon 或 MCP 工具运行；审批（HITL）以 PendingQuestion 形式作为下一轮对话实现。LLM 负责表述而数值由 Python 计算核验。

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

- typed artifacts + @step 声明式编程，运行时从状态推导执行路径
- 每个产物带 provenance 链接与 context hash，run 可确定性 replay
- contracts/scenarios/evals/traces/replay 内置同一运行时，reactifact check 一条 CI 命令
- 同一 pipeline 支持 CLI/HTTP/daemon/MCP 四种形态

## 适用场景

- 构建跨多来源检索并带引用与可复现凭证的知识助手
- 实现不适合单一固定图的多步骤 agent（检索、核验、计算、人工审批组合）
- 为需要审计与回归门禁的团队提供 trace/provenance/评测闭环

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: Reactifact is a Python runtime for
> L7: path — no graph to wire. Contracts, scenarios, evals, traces and replay are
> L255: |Traditional agent (LangGraph / CrewAI / LangChain)|Reactifact|

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 53 --> 71
    line [55, 54, 68, 69, 70]
```

2026-12-05 55 → 2026-12-19 70（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `f1f419987e3c` · [字段定义](../../DATASET.md)*
