# meilisearch/meilisearch-dotnet

⭐ 345 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/meilisearch/meilisearch-dotnet) · [官网](https://meilisearch.com) · 组织维护

**Meilisearch 搜索引擎的 .NET/C# API 客户端**

由 Meilisearch 官方维护的 .NET Standard 2.1 客户端，供 C# 开发者接入 Meilisearch 搜索引擎。提供索引与文档管理（创建/列出/删除索引，增删改查文档）、任务状态查询，以及全文检索（基础搜索、过滤、排序、分页、limit/offset）。声明兼容 Meilisearch v1.x。支持自定义 HttpClient 注入与请求压缩（Gzip/Deflate/Brotli，按 1400 字节阈值触发），另附 llms.txt 供 LLM 与编码代理读取文档。使用前需自建或以 Cloud 方式获得 Meilisearch 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引/文档/任务全生命周期 API（创建、增删改查、任务状态查询）
- 过滤、排序、分页等自定义搜索参数
- 自动 HTTP 请求压缩（Gzip/Deflate/Brotli，1400 字节阈值）
- 可替换自定义 HttpClient

## 适用场景

- 在 .NET/C# 应用中接入 Meilisearch 全文与混合搜索
- 向搜索索引批量写入或更新文档
- 为搜索结果实现过滤、排序与分页

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L17:  ⚡ The Meilisearch API client written for .NET
> L19: **Meilisearch .NET** is the Meilisearch API client for C# developers.

## 星数曲线

```mermaid
xychart-beta
    title "meilisearch/meilisearch-dotnet 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 343 --> 346
    line [344, 345, 344, 345, 345]
```

2026-12-02 344 → 2027-01-01 345（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `599c66650a8d` · [字段定义](../../DATASET.md)*
