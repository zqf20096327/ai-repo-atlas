# tiptreesystems/lacuna-research-mcp

⭐ 110 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**面向 coding agent 的 ML 论文/基准知识图谱 MCP 服务器**

由 Tiptree Systems 构建的机器学习研究知识图谱接口：链接 2.3M 篇 ML/AI 论文（arXiv、OpenReview、各会议）、基准排行榜、GitHub 代码、Hugging Face 数据集与模型、2.8 万+研究方向、作者/机构与会议日程，并保留回溯到原始论文与页面的 source trail。以 MCP 服务器（stdio 与 Streamable HTTP）和 CLI 形式提供，无需 API key，支持 Cursor、VS Code、Claude 系列、Codex、Google Antigravity 等客户端接入，另附 9 个可选研究技能供 agent 组合工具使用。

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

- 2.3M ML/AI 论文 + 基准排行榜 + 代码/数据集关联，含 source trail 溯源
- MCP stdio 与 Streamable HTTP 双传输，提供托管服务器 URL，无需 API key
- CLI 子命令支持 search/benchmarks/leaderboard/paper/schedule 等直接查询
- 9 个研究技能（查 SOTA、查 prior work、写综述等）经 npx skills 安装

## 适用场景

- 让 coding agent 在实现前检索相关论文与 baseline
- 查询带参数规模过滤和可复现性元数据的基准排行榜
- 追溯某个 GitHub 实现对应的原始论文
- 按机构/会议查找研究者产出与日程

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: Lacuna, built by Tiptree Systems, is a research map of machine learning: a heterogeneous knowledge graph linking 2.
> L15: Lacuna Research MCP gives coding agents and terminal users:
> L287: The MCP server provides tools. These nine optional skills teach your agent how to

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 83 --> 112
    line [85, 87, 91, 94, 96, 97, 98, 99, 101, 103, 104, 105, 104, 105, 106, 105, 110, 110]
```

2026-11-29 85 → 2026-12-28 110（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7704e91c95b6` · [字段定义](../../DATASET.md)*
