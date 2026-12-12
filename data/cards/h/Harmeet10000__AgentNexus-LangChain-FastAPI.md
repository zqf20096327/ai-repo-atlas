# Harmeet10000/AgentNexus-LangChain-FastAPI

⭐ 53 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Harmeet10000/AgentNexus-LangChain-FastAPI) · 个人维护

**面向法务场景的多智能体合同分析服务器（LangGraph+FastAPI）**

基于 LangGraph 与 FastAPI 的租户隔离、人在回路的法律合同分析服务：将上传合同经 Celery 管道切为带版本信息的规范化分块，在服务端授权范围内做 BM25+pgvector 混合检索，风险/合规/深度研究子智能体产出带证据句柄的结论，并经引用校验门与人工审查。设计上强调可重放的状态管理、TTL 证据句柄与防注入的评测语料（105 案例，CI 门禁）。面向印度场景的创业者、个人与中小企业，未完成部分在 README 中明示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划审批与报告审查为 LangGraph 中断，人在回路内恢复执行
- 服务端派发 TTL 证据句柄，每次读取重新鉴权
- 带出处门禁的评测语料（105 案例、双标注、κ 0.815）纳入 CI
- AG-UI 运行 API 与可选前端控制台（默认关闭）

## 适用场景

- 审查供应商合同中的单边条款与无上限责任
- 跟踪合同期限与印花税、管辖权等印度法域检查
- 对合同检索问答系统做证据可溯源评测

## 场景标签

`多智能体` `RAG` `模型评测` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L3: Tenant-aware, human-in-the-loop legal contract analysis on LangGraph. Saul ingests
> L52: - **Grounded specialist analysis** — risk, compliance and deep-research sub-agents
> L120: review are **LangGraph interrupts** — humans sit inside the loop, not on top of it.

## 星数曲线

```mermaid
xychart-beta
    title "Harmeet10000/AgentNexus-LangChain-FastAPI 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-29", "2026-12-09", "2026-12-12"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-13 51 → 2026-12-12 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c49cc35672d8` · [字段定义](../../DATASET.md)*
