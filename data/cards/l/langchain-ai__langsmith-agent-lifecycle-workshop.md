# langchain-ai/langsmith-agent-lifecycle-workshop

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/langchain-ai/langsmith-agent-lifecycle-workshop) · 组织维护

**教开发者用 LangChain/LangGraph/LangSmith 走完 agent 工程全流程的教程**

面向企业开发者的系列 workshop，以虚构电商 TechHub 的客服 agent 为案例，覆盖 7 个模块：从多 agent（Supervisor + Database/Documents 专用 agent）与 HITL 构建，到离线评测驱动的改进，再到部署 LangSmith 后的在线评测、监控与治理。内置合成数据集（50 客户、250 订单、SQLite 库、30 篇 RAG 文档），模型接入支持直连 API key 或 LangSmith LLM Gateway 两条路径，并将评测接入 GitHub Actions 作为合并阻断回归门。需 Python 3.10+、uv 与相应 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 模块双学习路径：supervisor 多 agent 与 deep agent 各一条
- 评测接入 GitHub Actions 作为合并阻断回归测试（evals/run_ci_eval.py）
- 模型接入双路径：直连 key 或 LangSmith LLM Gateway（含花费上限与策略）
- 默认使用本地 HuggingFace embeddings，无需 API key

## 适用场景

- 系统性学习 agent 开发、评测到部署的完整工程流程
- 在团队 workshop 中演练 HITL、eval-driven development 等实践
- 为 agent 项目搭建 CI 评测回归门

## 场景标签

`Agent 框架` `多智能体` `模型评测` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Enterprise workshop series teaching the complete AI engineering lifecycle using LangChain, LangGraph, and LangSmith—
> L92: This workshop consists of three modules that take you from manual tool calling to production deployment:
> L121: ├── workshop_modules/        # Interactive Jupyter notebooks

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-agent-lifecycle-workshop 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-18"]
    y-axis "stars" 53 --> 59
    line [54, 55, 56, 57, 58, 58]
```

2026-11-19 54 → 2026-12-18 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b841a43c20e1` · [字段定义](../../DATASET.md)*
