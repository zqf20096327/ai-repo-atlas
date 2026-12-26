# codelibs/fess

⭐ 1,167 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护

**自托管企业搜索服务器：爬取多源数据，提供全文/语义搜索与 RAG 问答**

基于 OpenSearch 构建的开源自托管搜索服务器，通过内置爬虫采集网站、文件系统（本地/SMB/FTP）、数据库与 SaaS 数据源，支持 Office/PDF 等多格式解析与 20+ 语言。检索通过 Web UI 与 REST API 交付，含分面、排序、建议与基于角色/权限的结果过滤。AI 功能（基于检索结果的 RAG 聊天回答、语义向量搜索）为实验性且默认关闭，需另行配置 LLM 提供商。提供 Docker、ZIP/RPM/DEB 包安装，需 Java 21 与独立部署的 OpenSearch。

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

- 内置爬虫覆盖网站、文件系统、数据库、云存储与 18+ 种数据源插件
- REST API 与浏览器管理 UI，配置无需 OpenSearch 基础知识
- AI 搜索模式：基于搜索结果的 RAG 聊天回答（实验性，默认关闭）
- MCP server 插件供 AI agent 调用，支持 20+ 语言

## 适用场景

- 为企业内网网站、文件服务器和数据库搭建统一搜索入口
- 在自有网站中嵌入站内搜索
- 给搜索结果接上 LLM 生成聊天式回答
- 通过 MCP 让 AI agent 查询企业内容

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9b18e534287e` · [字段定义](../../DATASET.md)*
