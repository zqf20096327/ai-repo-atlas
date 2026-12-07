# alphasolutionsrepo/interakt

⭐ 41 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alphasolutionsrepo/interakt) · [官网](https://interakt.app) · 组织维护

**网站自托管的 AI 搜索与数据问答系统**

面向网站运营者的一站式搜索与 AI 问答平台：连接数据源建立索引后，通过管理后台配置搜索与聊天体验，以嵌入组件（Preact/Shadow DOM 单脚本）或 REST API 交付给终端用户。搜索支持关键词、语义与混合检索（RRF 融合），聊天走检索增强的确定性流水线或 agent 循环，带引用与话题护栏。运行依赖单个 Docker 镜像、Postgres+pgvector 与 Elasticsearch 9 或 Azure AI Search，MIT 许可，可完全本地推理（Ollama）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：关键词与向量结果经倒数排名融合，支持分面、同义词、自动补全
- 每个索引自带 search/lookup/inspect/enumerate 工具，支持自定义 HTTP 工具与 MCP 服务器（Streamable HTTP/SSE）
- 可插拔模型：OpenAI、OpenAI 兼容端点或 Ollama 本地推理，按体验选择
- 版本化提示模板，可编辑、可回滚；独立分析库记录事件、会话与执行链路

## 适用场景

- 给我的网站加一个基于自有数据的搜索框和 AI 问答窗口
- 电商站接入 Medusa 后做 AI 商品搜索和导购助手
- 内网环境用 Ollama 实现完全本地的文档问答

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: Interakt puts a search box and a chat window in front of your users without you assembling the pieces yourself. Poi
> L21: - **Chat that knows your data.** Answers are grounded in your indexes through tools, streamed, with optional citati
> L42:  🏠 Self-hosted One Docker image, Postgres with pgvector, and Elasticsearch or Azure AI Search. Runs wherever Docker

## 星数曲线

```mermaid
xychart-beta
    title "alphasolutionsrepo/interakt 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-12-05", "2026-12-07"]
    y-axis "stars" 14 --> 43
    line [16, 18, 22, 23, 25, 40, 41, 41]
```

2026-11-07 16 → 2026-12-07 41（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a0a7ac2c9b7f` · [字段定义](../../DATASET.md)*
