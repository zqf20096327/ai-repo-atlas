# codelibs/fess

⭐ 1,163 · Java · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/codelibs/fess) · [官网](https://fess.codelibs.org) · 组织维护 · 中文 README

**自托管企业搜索服务器：爬取多源数据提供全文与站内搜索**

基于 OpenSearch 构建的企业/站点搜索服务器，任何有 Java 运行时的平台均可安装，通过浏览器管理界面配置而无需 OpenSearch 知识。内置爬虫从网站、文件系统、数据库、CSV 及云存储（S3、SharePoint、Salesforce 等 15+ 数据源）收集文档，支持 Office、PDF、ZIP 等格式，提供分面/排序/建议的全文检索、基于角色权限的结果过滤、LDAP/OIDC/SAML 单点登录、REST API 与 20+ 语言界面。仓库描述提及 AI/RAG 与语义搜索能力。提供 ZIP/RPM/DEB 包与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置爬虫覆盖 Web、文件系统、数据库及 15+ 云/SaaS 数据源
- 基于角色的权限过滤与 LDAP/OIDC/SAML 等单点登录
- 浏览器管理界面配置，无需 OpenSearch 先验知识
- REST API 与 20+ 语言的界面和文本分析

## 适用场景

- 为企业内网文档、数据库、云存储搭建统一搜索入口
- 在自己的网站上嵌入站内搜索（Fess Site Search）
- 按用户角色和权限过滤企业搜索结果
- 从 Confluence、SharePoint、S3 等来源采集文档建索引

## 场景标签

`网页抓取` `语义搜索` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Fess: Enterprise Search Server
> L8: Fess is an enterprise search server that you can install and run on any platform with a Java runtime. It is built on
> L19: - Browser-based administration UI and a REST API

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fess 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 1150 --> 1163
    line [1151, 1152, 1151, 1152, 1155, 1156, 1157, 1158, 1159, 1158, 1159, 1160, 1161, 1162, 1162]
```

2026-11-17 1,151 → 2026-12-16 1,162（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `dc0a51ac8d42` · [字段定义](../../DATASET.md)*
