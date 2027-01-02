# MHKhan50/agentic-rag-router

⭐ 10 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/agentic-rag-router) · 个人维护

**为多 Agent RAG 系统训练低成本查询路由器并评估收益**

研究型项目：针对多 Agent RAG 中“所有查询都走最强流水线浪费算力、难题走弱流水线损失精度”的问题，训练一个读取查询嵌入的路由器，将查询分发给能正确回答的最便宜 Agent，并对比固定混合、规则路由与答案级级联。附带一个仅用标准库的 payoff 检查工具，让用户在训练前估算路由能否带来收益。模型权重发布在 Hugging Face，复现流程基于 Kaggle GPU notebook，完整运行需 13–18 GPU 小时；结果基于公开 QA 基准，企业文档场景可能表现不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可学习路由器按“最便宜且能答对”原则分发查询
- payoff 检查工具（仅标准库）在训练前估算路由收益空间
- 2000 问 Oracle 数据集、5 个 Agent（Qwen2.5 1.5B/7B × 检索策略）
- 五折交叉验证与完整成本核算（按实测 FLOPs 计）

## 适用场景

- 在训练路由器前评估我的多 Agent RAG 系统是否值得做路由
- 复现多 Agent RAG 路由与级联的对比实验
- 获取训练好的路由器权重用于自己的基准测试

## 场景标签

`RAG` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Cost-aware neural routing of queries to specialist retrieval-augmented agents.**
> L16: > **Status:** the oracle dataset (2,000 questions, five agents), router training and answer-level
> L122: **Kaggle (recommended).** Import `notebooks/01_build_oracle_dataset.ipynb`

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agentic-rag-router 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `c94366f69932` · [字段定义](../../DATASET.md)*
