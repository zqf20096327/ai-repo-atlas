# bxljoy/permitnav

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/bxljoy/permitnav) · 个人维护

**瑞典工作许可规则的 RAG 问答助手，逐条引用出处**

面向需要查询瑞典工作许可、居留与公民身份规则的用户，从瑞典法律（Riksdag API）、移民局页面与移民上诉法院判例中检索并生成带引用的答案：每个声明附出处、生效日期、瑞典语原文与翻译。检索采用向量搜索加 BM25 融合，按 as-of 日期过滤措辞版本；答案仅基于编号来源生成。项目采用评估优先流程，CI 中运行检索评估门禁，公开开发集与留出集的差距。明确声明不构成法律建议，庇护与驱逐议题不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索（向量+BM25+RRF 融合）与按日期版本的法规检索
- 每个声明附带出处、生效日期与精确瑞典语引文
- 评估优先：CI 检索评估门禁，调优集与留出集结果并列报告
- OpenTelemetry 追踪接入 Langfuse（EU），记录每次模型调用的成本

## 适用场景

- 查询瑞典工作许可、欧盟蓝卡、永久居留等规则的适用条件
- 用英语或瑞典语询问并需要规则出处与生效日期
- 研究 RAG 系统的评估方法与 CI 评估流水线实践

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A retrieval-augmented assistant for Swedish work-permit, residence and citizenship rules.** It answers in English 
> L35: - **Hybrid retrieval:** vector search and BM25, fused with Reciprocal Rank Fusion, with English questions translate
> L71: - **Evaluation in CI, without models or keys:** every pull request runs the retrieval eval against a published corp

## 星数曲线

```mermaid
xychart-beta
    title "bxljoy/permitnav 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `aba603feed93` · [字段定义](../../DATASET.md)*
