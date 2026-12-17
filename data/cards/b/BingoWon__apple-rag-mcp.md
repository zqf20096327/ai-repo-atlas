# BingoWon/apple-rag-mcp

⭐ 117 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/BingoWon/apple-rag-mcp) · [官网](https://apple-rag.com) · 组织维护 · 中文 README

**给 AI agent 提供 Apple 开发者文档检索的 MCP/CLI 服务**

托管服务，将 37.6 万+ Apple 文档页与 1400+ WWDC 转写稿建立索引（39.5 万+ 索引块，每 5 分钟增量采集），通过 MCP（Streamable HTTP）或 npm CLI 向 agent 暴露 search/browse/fetch 三个工具：混合关键词与语义检索、按主题浏览 SwiftUI/UIKit 文档树、读取带来源元数据的原始页面。匿名试用每周 30 次调用，登录后可获 MCP token 与更高配额，Pro 计划 $1/周。仓库开源 Cloudflare Worker + React 前端完整源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search/browse/fetch 三工具统一接口，MCP 与 CLI 一致
- 混合检索：pgvector 语义召回 + Jev 决策模型排序
- Docs Pulse 每 5 分钟监测框架页 diff 与弃用通知
- 4 级 fetch 容错链（索引→缓存→DocC JSON→实时提取）

## 适用场景

- 让 Claude Code/Cursor 等 agent 直接查询 Apple 官方文档
- 写 SwiftUI/UIKit 代码时让 agent 拉取 API 约束与平台版本信息
- 跟踪 Apple 文档更新、弃用与 beta 标记变化

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Apple developer documentation and WWDC transcripts for AI agents — via MCP or CLI.**
> L107: - **Hybrid Retrieval + Decision Model Ranking** — Combines exact symbol/lexical matching with 2560-dim `pgvector` 
> L25: |`376,000+`|`1,400+`|`395,000+`|`Every 5 min`|

## 星数曲线

```mermaid
xychart-beta
    title "BingoWon/apple-rag-mcp 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 115 --> 119
    line [117, 116, 117, 118, 117, 117]
```

2026-11-18 117 → 2026-12-17 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72276c3ef1dd` · [字段定义](../../DATASET.md)*
