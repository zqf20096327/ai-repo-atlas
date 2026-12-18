# qdrant/demo-food-discovery

⭐ 52 · JavaScript · 推送 2026-11-19 · [GitHub](https://github.com/qdrant/demo-food-discovery) · 组织维护

**基于 Qdrant 的菜品图片发现搜索演示应用**

面向 Qdrant 向量搜索引擎的演示项目：基于 Wolt 数据集约 170 万张菜品图片，用 CLIP 模型向量化后存入 Qdrant，用户通过选择喜欢/不喜欢的图片进行以图发现式搜索，内部使用 Qdrant Recommendation API 检索相似并排除不相似的条目，另支持以文本查询做语义过滤。技术栈为 FastAPI 后端 + React/Vite 前端，全部组件封装在 Docker Compose 中，支持本地 Qdrant 或 Qdrant Cloud 两种部署，并提供预导出的数据快照导入流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选择喜欢/不喜欢图片的发现式搜索范式，基于 Qdrant Recommendation API
- 图像用 CLIP（clip-ViT-B-32，512 维向量）索引，搜索时无需重新向量化图像
- 支持文本查询语义过滤，嵌入模型可替换为任意多模态嵌入
- Docker Compose 单命令启动全部组件，提供数据快照导入

## 适用场景

- 浏览 Wolt 菜品数据集并按图片偏好发现餐厅菜品
- 学习 Qdrant Recommendation API 的推荐式搜索用法
- 作为向量搜索应用的参考架构（FastAPI+React+Qdrant）
- 本地或 Qdrant Cloud 上复现完整的图像语义搜索流程

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: This is a demo project for the Qdrant vector search engine. It
> L19: about 1.7M images of dishes from different restaurants. The images are vectorized with
> L20: the CLIP model and indexed in Qdrant. For the
> L33: On top of the positive and negative examples based search, you can also use a text query
> L34: to filter the results based on the names of the dishes. The text query is vectorized

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/demo-food-discovery 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 50 --> 53
    line [52, 51, 52, 52]
```

2026-11-19 52 → 2026-12-18 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `63405693ca2b` · [字段定义](../../DATASET.md)*
