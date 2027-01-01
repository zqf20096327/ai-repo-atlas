# qdrant/page-search

⭐ 160 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/qdrant/page-search) · 组织维护

**为文档站点提供语义搜索服务与 MCP/Markdown 接口**

Qdrant 官网背后运行的语义搜索系统，由两部分组成：Rust 编写的查询服务（从 Qdrant 集合回答搜索请求）与 Python/Rust 索引器（每晚爬取 qdrant.tech 与 skills.qdrant.tech 并编码入库）。索引按夜间任务重建为新集合并通过别名切换，避免重建期间影响查询。对外提供 /api/search、面向 agent 的 Markdown 页面 /md、技能与代码示例搜索，以及 /mcp 文档 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 查询服务基于 Qdrant 集合响应搜索请求
- 索引器每晚爬取并重建集合，经别名原子切换
- 提供 /md Markdown 页面与 /mcp MCP 服务器接口
- 覆盖文档、页面章节、技能与代码片段四类搜索

## 适用场景

- 为文档站点接入语义搜索框
- 让 agent 通过 /md 或 MCP 服务器读取文档
- 搜索 Qdrant 技能与代码示例

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: # Speedy Semantic Search
> L9: - **The service**, in Rust, in `service`. It answers every
> L5: search, and a docs MCP server at `/mcp`. It runs at `https://search.qdrant.tech`.

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/page-search 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 159 --> 162
    line [160, 161, 160, 160]
```

2026-12-02 160 → 2027-01-01 160（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `069ff360ec86` · [字段定义](../../DATASET.md)*
