# codelibs/fess

⭐ 1,167 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护

**自托管企业搜索服务器：抓取多源内容并提供 RAG 语义搜索**

基于 OpenSearch 的自托管搜索服务器，内置爬虫收集网站、文件系统（SMB/FTP）、数据库与 SaaS 数据源，通过浏览器管理 UI 与 REST API 提供全文搜索，支持 20+ 语言分析。AI 功能（默认关闭、实验性）：基于搜索结果的 RAG 对话式回答与分块向量语义搜索；另提供面向 AI agent 的 MCP 服务器插件。部署提供 Docker Compose 脚本与 ZIP/DEB/RPM 包，ZIP 包需 Java 21；评估用 setup 脚本会关闭 OpenSearch 安全功能。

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

- 内置爬虫覆盖 web、文件系统、数据库及 19+ 数据源插件（S3/GCS、M365、Salesforce 等）
- AI 搜索模式（RAG 聊天回答）与语义向量搜索，支持 Ollama/OpenAI/Gemini/Bedrock
- 提供 MCP 服务器插件供 AI agent 调用
- 基于角色的结果过滤、LDAP/SSO 认证、REST API

## 适用场景

- 为企业内网网站、文件服务器与数据库搭建统一搜索入口
- 在自己的站点嵌入站内搜索
- 对爬取的企业内容做 RAG 问答与语义搜索
- 通过 MCP 让 AI agent 检索企业数据

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Fess is an open-source search server you run yourself. It crawls web sites, file servers, databases and SaaS applica
> L45: The following AI features are experimental and disabled by default:
> L47: - AI search mode: chat answers based on your search results (RAG), using Ollama, OpenAI, Google Gemini, or Amazon B

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fess 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1155 --> 1168
    line [1156, 1157, 1158, 1159, 1158, 1159, 1160, 1161, 1162, 1163, 1166, 1167, 1166, 1167, 1167]
```

2026-11-27 1,156 → 2026-12-26 1,167（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d9bc03e758aa` · [字段定义](../../DATASET.md)*
