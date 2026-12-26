# langchain-ai/lca-engine

⭐ 22 · Python · 推送 2026-11-24 · [GitHub](https://github.com/langchain-ai/lca-engine) · 组织维护

**招聘 agent 课程工程：配 LangSmith 评测与 CI 工作流**

LangChain Academy 课程配套仓库，实现一个招聘助理 agent（职位查询、构建候选人画像、候选人评分、向候选人发送邮件），并配套 LangSmith 评测框架（eval.py）与 GitHub Actions 工作流（PR 打 run_evals 标签即运行实验）。依赖 Python>=3.11 与 uv 管理；运行需自备 LangSmith API key、数据集与模型凭据，模型默认直接接入 OpenAI，也可选配 LangSmith LLM Gateway；数据集不随仓库提供，需在工作区自建。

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

- 招聘 agent 覆盖职位查询、候选人画像构建、评分与邮件发送
- LangSmith evaluate() 评测框架，支持本地与 CI 运行实验
- GitHub Actions 工作流：PR 打 run_evals 标签即触发评测
- 可选 LangSmith LLM Gateway 作为模型调用通道

## 适用场景

- 为 agent 搭建可复现的评测与实验对比流程
- 在 PR 流程中以 CI 自动运行 agent 评测
- 学习 LangSmith tracing 与 eval 的工程化接线方式

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L1: # Recruiting Agent + LangSmith Evals
> L3: A recruiting assistant agent (job lookup, building candidate profiles, scoring candidates, and
> L10: - LangChain / LangGraph agent (`recruiting_agent/` package)

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/lca-engine 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4544010bf7ba` · [字段定义](../../DATASET.md)*
