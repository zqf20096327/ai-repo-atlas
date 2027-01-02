# feast-dev/feast

⭐ 7,423 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/feast-dev/feast) · [官网](https://feast.dev) · 组织维护

**为 ML 团队提供训练与在线推理的特征存储基础设施**

开源特征存储（Feature Store），帮助 ML 平台团队把分析数据生产化为模型训练与在线推理可用：管理离线存储（历史数据批处理/训练）、低延迟在线存储（实时预测）与特征服务器；生成 point-in-time correct 特征集以防数据泄露，并以单一数据访问层解耦 ML 与数据基础设施。支持 17+ 数据源、20+ 在线/离线存储后端、流式摄取、Kubernetes/AWS Lambda 部署，提供 Python SDK、Python/Java/Go 特征服务器、Web UI、特征质量监控与数据治理集成（Amundsen/DataHub）。通过 pip 安装，CLI 初始化仓库后 apply 即可注册特征定义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线/在线存储与特征服务器一体化管理，训练与服务特征一致可用
- point-in-time correct 数据集生成，避免训练数据泄露
- 多种存储后端插件（Redis/DynamoDB/BigQuery/Snowflake/Qdrant/Milvus 等）与自定义扩展
- 向量检索（Alpha）支持 NLP/嵌入场景，带特征质量监控与 Web UI

## 适用场景

- 为模型训练批量构建 point-in-time 正确的训练数据集
- 为在线实时预测提供低延迟特征读取
- 团队统一特征定义、发现与质量监控治理
- 从批处理迁移到实时模型时保持特征层可移植

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: Feast (**Fea**ture **St**ore) is an open source feature store for machine learning. Feast is the fastest path to ma
> L27: * **Make features consistently available for training and serving** by managing an _offline store_ (to process hist
> L29: * **Decouple ML from data infrastructure** by providing a single data access layer that abstracts feature storage f

## 星数曲线

```mermaid
xychart-beta
    title "feast-dev/feast 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7369 --> 7426
    line [7373, 7374, 7375, 7378, 7381, 7386, 7391, 7392, 7393, 7394, 7395, 7398, 7400, 7402, 7404, 7405, 7407, 7408, 7411, 7410, 7413, 7415, 7414, 7420, 7422, 7422]
```

2026-12-03 7,373 → 2027-01-02 7,422（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c79035a7a2e5` · [字段定义](../../DATASET.md)*
