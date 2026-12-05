# qdrant/page-search

⭐ 160 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/qdrant/page-search) · 组织维护

**驱动 qdrant.tech 文档站的语义搜索服务与索引器**

Qdrant 官网背后运行的开源搜索系统（https://search.qdrant.tech），提供文档搜索框、面向 agent 的 Markdown 页面接口 /md、技能与代码示例搜索，以及 /mcp 的 docs MCP server。分为两部分：Rust 编写的 service 从 Qdrant collections 应答请求；Python/Rust 混合的 indexer 每晚抓取 qdrant.tech 与 skills.qdrant.tech 并填充多个 collection。通过按日期新建 collection 再切换 -live 别名的方式完成夜间重建，避免搜索期间读到未完成的索引。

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

- Rust service + Python 索引器的两段式架构，读取 Qdrant collections
- 提供 /md Markdown 接口、/skills 技能搜索与 /mcp docs MCP server
- 夜间重建新 collection 并切换 -live 别名，搜索不感知重建过程
- GitHub Actions 工作流每晚跑索引、每次 push 到 master 部署

## 适用场景

- 为 qdrant.tech 的文档和技能站点提供站内语义搜索
- 让 agent 通过 /md 和 MCP server 读取 Qdrant 文档内容
- 参考 collection 别名切换方案实现零感知的索引夜间重建

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: The search behind qdrant.tech: the search box of the
> L9: - **The service**, in Rust, in `service`. It answers every
> L12: - **The indexers**, which crawl qdrant.tech and skills.qdrant.tech every night and

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/page-search 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-12-05"]
    y-axis "stars" 158 --> 161
    line [159, 160, 159, 160, 160]
```

2026-11-02 159 → 2026-12-05 160（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c994e3c23a01` · [字段定义](../../DATASET.md)*
