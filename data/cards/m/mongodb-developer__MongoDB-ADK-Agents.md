# mongodb-developer/MongoDB-ADK-Agents

⭐ 49 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/mongodb-developer/MongoDB-ADK-Agents) · 组织维护

**基于 Google ADK 与 MongoDB 的示例购物 Agent**

一个用 Google ADK 与 MongoDB Vector Search 构建的杂货购物 Agent 示例项目：以语义方式查找商品、回答商品相关问题并管理购物车（含数量）。使用 Gemini 生成嵌入与驱动 Agent，配套 27,555 条商品数据集、嵌入生成脚本、向量搜索索引创建脚本，以及 `adk web` 启动方式。README 同时面向教程场景提供 workshop 起始与解答文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Google ADK 与 MongoDB Vector Search 的商品语义搜索
- 按类别预过滤缩小搜索范围
- 嵌入脚本可断点重跑，已有向量的文档自动跳过
- 附带 instructor-led workshop 的起始与解答文件

## 适用场景

- 学习 Google ADK 构建购物类 Agent
- 演示 MongoDB Vector Search 与 Gemini 嵌入的组合用法
- 在免费 Atlas 集群上跑通语义搜索示例

## 场景标签

`语义搜索` `教程课程` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: An AI grocery-shopping agent built with Google ADK and MongoDB
> L11: - Semantic product search with MongoDB Vector Search and Gemini embeddings

## 星数曲线

```mermaid
xychart-beta
    title "mongodb-developer/MongoDB-ADK-Agents 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-04"]
    y-axis "stars" 46 --> 50
    line [47, 48, 47, 48, 49, 49]
```

2026-11-01 47 → 2026-12-04 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `64a1fb970dcd` · [字段定义](../../DATASET.md)*
