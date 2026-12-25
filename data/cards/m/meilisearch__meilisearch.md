# meilisearch/meilisearch

⭐ 60,316 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/meilisearch/meilisearch) · [官网](https://www.meilisearch.com) · 组织维护

**给应用与网站提供快速全文、语义与混合搜索的开源引擎**

Meilisearch 是一个搜索引擎，提供全文、语义与混合搜索，通过 RESTful API 暴露索引与查询能力。支持容错拼写、过滤分面、排序、同义词、地理搜索、多租户与 API key 权限管理；提供会话式搜索（基于索引内容生成回答）与原生 MCP server 供 agent 检索。运行方式包括官方云服务或 MIT 许可的自托管（Docker、安装脚本、二进制等），企业版含分片等功能需商业协议；索引异步执行，默认采集可关闭的匿名遥测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.7 天,年发版 63,229 位贡献者
- 涨星:近 1 天 **+10**(自 20261016 起算)
- 平台:— · 协议:MCP

## 能力要点

- 全文、语义与混合搜索，毫秒级响应与拼写容错
- 原生 MCP server 与 LangChain vector store 集成
- 分面过滤、同义词、地理搜索、多租户与细粒度 API key
- MIT 许可自托管单二进制，另有云服务与企业版

## 适用场景

- 给电商或内容站加即时搜索与分面筛选
- 为 RAG 应用提供语义/混合检索与 vector store
- 让 AI agent 通过 MCP 检索自有索引数据
- SaaS 多租户应用按租户个性化搜索结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L27: Meilisearch is a search engine for fast, relevant full-text, semantic, and hybrid search. The easiest way to get st
> L92: - **Hybrid search:** Combine the best of both semantic & full-text search to get the most relevant results
> L109: - **AI-ready:** works out of the box with LangChain and MCP (see AI & LLM integrations)

## 星数曲线

```mermaid
xychart-beta
    title "meilisearch/meilisearch 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 59978 --> 60346
    line [60008, 60020, 60027, 60031, 60046, 60064, 60084, 60099, 60114, 60119, 60140, 60159, 60178, 60190, 60195, 60200, 60210, 60220, 60227, 60241, 60249, 60262, 60270, 60275, 60288, 60303, 60316]
```

2026-11-26 60,008 → 2026-12-25 60,316（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `787569af9cf2` · [字段定义](../../DATASET.md)*
