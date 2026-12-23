# swirlai/swirl-search

⭐ 3,045 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/swirlai/swirl-search) · [官网](https://swirlaiconnect.com/) · 组织维护

**企业知识联邦 AI 搜索与 RAG 引擎：数据不动即取答案**

自托管的联邦搜索与 RAG 平台：向用户的 100+ 应用源发起实时查询，按用户权限取回结果，经余弦相似度重排（spaCy+NLTK）、去重与结果混合后，可用自己的 OpenAI key 生成带引用的回答。无需向量数据库与 ETL，数据留在原处；结果可存入 SQLite 或 Postgres。提供 Galaxy UI 与 REST API，Docker 约 2 分钟启动；默认 admin 密码公开，需自行替换。Docker 版关停后不保留配置。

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

- 联邦搜索+RAG 覆盖 100+ 连接器，数据留在原处，无需向量库与 ETL
- 按用户源端权限实时查询并重排（spaCy 余弦相似度+NLTK）
- 用自己的 OpenAI key 做带引用的实时 RAG
- Apache 2.0，提供 Galaxy UI、REST API 与可扩展的 Connector/Mixer

## 适用场景

- 跨 SharePoint、Confluence、Drive 做带来源链接的知识库搜索
- 搭建检索文档与工单并起草有据回复的客服助手
- 跨团队工具做统一搜索且沿用现有权限
- 基于 GitHub、Jira 与文档的开发者助手

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Ask a question. SWIRL searches your apps live, ranks the results, and returns an answer with sources you can click t
> L22: Most "AI search" asks you to copy everything into a vector database first, then govern that copy forever. SWIRL ski
> L68: - Federated search and RAG across 100+ connectors, with your data left in place.

## 星数曲线

```mermaid
xychart-beta
    title "swirlai/swirl-search 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 3043 --> 3049
    line [3047, 3048, 3047, 3046, 3045, 3046, 3045, 3046, 3045, 3046, 3045, 3044, 3045, 3045]
```

2026-11-24 3,047 → 2026-12-23 3,045（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b28dbdbbc0b9` · [字段定义](../../DATASET.md)*
