# metarank/metarank

⭐ 2,473 · Scala · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/metarank/metarank) · [官网](https://metarank.ai) · 组织维护

**为搜索与推荐提供实时个性化排序的 Learn-to-Rank 服务**

开源排序服务，面向文章、列表、搜索结果与推荐场景，将点击、购买等用户行为信号接入排序流程，提供基于 LambdaMART 的二次重排、协同过滤与相似物品推荐，以及自动特征生成与模型重训练、多模型 A/B 测试。以无状态云原生服务运行（状态由 Redis 管理），内置 CTR、referer、User-Agent 等常见排序信号，宣称可在 10-20ms 内完成大结果集重排，提供 Kubernetes 部署指南与 Elasticsearch/OpenSearch 集成文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LambdaMART 二次重排与协同过滤（MF ALS）推荐
- AutoML 自动特征生成与模型重训练，支持多模型 A/B 测试
- 内置 CTR/referer/User-Agent/时间等常见排序信号
- standalone 模式一条命令完成导入、训练与启动 API

## 适用场景

- 给电商搜索结果接入点击/购买信号做个性化重排
- 为内容站生成『你可能也喜欢』推荐组件
- 在现有 Elasticsearch/OpenSearch 之上构建 Learning-to-Rank
- 基于 LLM 双编码器/交叉编码器构建语义搜索

## 场景标签

`推荐系统` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: Metarank is an open-source ranking service. It can help you to build a personalized semantic/neural search and reco
> L63: * AutoML: automatic feature generation and model re-training

## 星数曲线

```mermaid
xychart-beta
    title "metarank/metarank 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2459 --> 2474
    line [2460, 2462, 2463, 2464, 2465, 2468, 2469, 2470, 2472, 2473, 2473]
```

2026-12-02 2,460 → 2027-01-01 2,473（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `11a9df0b649c` · [字段定义](../../DATASET.md)*
