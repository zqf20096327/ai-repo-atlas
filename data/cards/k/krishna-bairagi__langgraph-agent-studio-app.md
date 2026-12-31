# krishna-bairagi/langgraph-agent-studio-app

⭐ 18 · Python · 推送 2026-12-19 · [GitHub](https://github.com/krishna-bairagi/langgraph-agent-studio-app) · [官网](https://langgraph-agent-studio-app.vercel.app) · 个人维护

**面向开发者的多智能体工作流调试器：检查点回溯与护栏评测**

GraphFlow AI 是一个全栈交互式调试器，针对按 LangGraph StateGraph 模式建模的有状态循环多智能体工作流。内置 7 节点循环图引擎，在每个节点转换处保存不可变类型化检查点；提供自校正自适应 RAG（BM25+语义概念重叠+RRF 混合检索，内置 14 篇文档语料）、输入/输出护栏（提示注入拦截、PII 脱敏）、HITL 中断门，以及逐检查点擦洗、状态变更后 Fork & Replay 的分支对比。附带 10 场景可靠性与护栏压力评测套件，报告通过率、护栏准确率与 P50/P95 延迟。后端 FastAPI，前端 React+TypeScript，可部署至 Vercel serverless。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 节点循环图引擎，每个节点转换保存不可变检查点快照
- 时间旅行检查点擦洗与状态变更后 Fork & Replay 分支对比
- 输入护栏拦截提示注入/越狱，输出端确定性 PII 脱敏
- 10 场景可靠性与护栏压力评测套件，输出 P50/P95 延迟

## 适用场景

- 逐检查点调试多智能体 RAG 工作流并重放状态分支
- 对 agent 工作流做越狱、PII、幻觉等对抗场景评测
- 在合成前插入人工审批门并检查状态差异

## 场景标签

`多智能体` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L8: **GraphFlow AI** is a full-stack interactive debugger for **stateful cyclic multi-agent workflows** modeled after La
> L24: ### 3. 10-Scenario Reliability & Guardrail Stress Suite (`POST /api/graph/benchmark`)
> L42: |`POST`|`/api/graph/run`|Execute `StateGraph`, returning checkpoints, state diffs, citations & guardrails|

## 星数曲线

```mermaid
xychart-beta
    title "krishna-bairagi/langgraph-agent-studio-app 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-21 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4a7369c119ce` · [字段定义](../../DATASET.md)*
