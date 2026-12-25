# codelibs/fess

⭐ 1,167 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护 · 中文 README

**给企业自托管全文/站内搜索服务器，支持爬取与 RAG 检索**

基于 OpenSearch 构建的企业搜索服务器，通过浏览器管理 UI 配置，无需 OpenSearch 使用经验。内置爬虫采集网站、文件系统（本地/SMB/FTP）与数据存储插件（数据库、云存储、SaaS），支持 Microsoft Office、PDF 等多格式解析，提供分面排序的全文搜索、REST API、基于角色/权限的结果过滤、LDAP 与多种单点登录，界面与分析支持 20+ 语言。实验性 AI 功能（默认关闭）包括基于搜索结果的 RAG 聊天回答与语义向量搜索，需另行配置 LLM。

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

- 内置爬虫采集 web/文件系统（本地、SMB、FTP）及数据库、云存储、SaaS 数据源
- 实验性 AI 搜索模式：基于检索结果的 RAG 聊天回答与语义向量搜索（默认关闭）
- MCP server 插件供 AI agent 调用（fess-webapp-mcp）
- 数据存储、LLM、单点登录、存储、Web API 等方向可插件扩展

## 适用场景

- 为网站嵌入站内搜索（Fess Site Search 替代方案）
- 爬取公司内网页面、文件系统、数据库与 SaaS 建统一搜索入口
- 基于企业文档配置 RAG 聊天回答与语义搜索
- 通过 MCP server 让 AI agent 查询企业索引

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8: Fess is an enterprise search server that you can install and run on any platform with a Java runtime. It is built on
> L26: The following AI features are experimental and disabled by default:
> L28: - AI search mode: chat answers based on your search results (RAG), using Ollama, OpenAI, Google Gemini, or Amazon B

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fess 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1154 --> 1168
    line [1155, 1156, 1157, 1158, 1159, 1158, 1159, 1160, 1161, 1162, 1163, 1166, 1167, 1166, 1167, 1167]
```

2026-11-26 1,155 → 2026-12-25 1,167（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `97430470c219` · [字段定义](../../DATASET.md)*
