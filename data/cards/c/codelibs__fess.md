# codelibs/fess

⭐ 1,174 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护

**自托管企业搜索服务器：抓取多源内容并提供网页/REST 检索**

基于 OpenSearch 构建的开源自托管搜索服务器，内置爬虫采集网页、文件系统（本地/SMB/FTP）及通过数据存储插件接入数据库、云存储与 SaaS 应用，支持 Office/PDF 等多种文档格式，提供浏览器管理界面、REST API、基于角色权限的结果过滤、LDAP 与多种单点登录、20+ 语言的界面与分析。AI 功能（RAG 聊天式搜索、语义/向量搜索）为实验性且默认关闭，需通过插件配置 LLM 提供商。任何有 Java 运行时的平台可安装运行。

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

- 内置爬虫采集网页、文件系统与数据库/云/SaaS 等数据源
- 浏览器管理界面与 REST API，无需 OpenSearch 前置知识
- 角色权限过滤、LDAP 与 OpenID Connect/SAML 等单点登录
- 实验性 AI 功能：RAG 搜索模式与语义/向量搜索（默认关闭）

## 适用场景

- 给企业内部网站/文档库搭建自托管搜索
- 聚合网页、文件服务器、数据库与 SaaS 内容做统一检索
- 在自己的网站中嵌入站内搜索功能

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Fess is an open-source search server you run yourself. It crawls web sites, file servers, databases and SaaS applica
> L27: Fess is an enterprise search server that you can install and run on any platform with a Java runtime. It is built o
> L45: The following AI features are experimental and disabled by default:

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fess 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1157 --> 1175
    line [1158, 1159, 1160, 1161, 1162, 1163, 1166, 1167, 1166, 1167, 1168, 1172, 1173, 1174, 1174]
```

2026-12-04 1,158 → 2027-01-02 1,174（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e80c73ed2bcc` · [字段定义](../../DATASET.md)*
