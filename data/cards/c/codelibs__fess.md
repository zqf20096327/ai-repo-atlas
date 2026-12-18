# codelibs/fess

⭐ 1,166 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护

**自托管企业搜索服务器：多源爬取、REST API 与 AI/RAG 问答**

基于 OpenSearch 构建的企业搜索服务器，可运行在任何有 Java 运行时的平台，通过浏览器管理 UI 配置而无需 OpenSearch 知识。内置爬虫采集网站、文件系统（本地/SMB/FTP）、数据库、云存储与 SaaS 应用数据，支持 Office/PDF/ZIP 等格式与 20+ 语言文本分析，提供全文检索、权限过滤、REST API 与可嵌入网站的站点搜索。AI 功能（基于搜索结果的 RAG 聊天、语义向量检索）为实验性，默认关闭，需插件接入 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置爬虫覆盖网站、文件系统、数据库、云存储与 SaaS（Microsoft 365/Notion/Slack 等）
- AI 搜索模式：基于搜索结果的 RAG 聊天回答，接入 Ollama/OpenAI/Gemini/Bedrock（实验性，默认关闭）
- 语义搜索：内容分块 + 向量检索与关键词检索结合
- MCP 服务器插件供 AI agent 调用，并提供 v1 REST API

## 适用场景

- 为内网文档、数据库与 SaaS 数据搭建统一企业搜索
- 给企业网站嵌入免费站点搜索
- 基于自有内容构建 RAG 问答搜索
- 通过 MCP/REST API 向 agent 或应用提供搜索能力

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8: Fess is an enterprise search server that you can install and run on any platform with a Java runtime. It is built on
> L26: The following AI features are experimental and disabled by default:
> L28: - AI search mode: chat answers based on your search results (RAG), using Ollama, OpenAI, Google Gemini, or Amazon B

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fess 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1150 --> 1167
    line [1152, 1151, 1152, 1155, 1156, 1157, 1158, 1159, 1158, 1159, 1160, 1161, 1162, 1163, 1166]
```

2026-11-19 1,152 → 2026-12-18 1,166（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1ec96c233db2` · [字段定义](../../DATASET.md)*
