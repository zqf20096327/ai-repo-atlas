# tiptreesystems/lacuna-research-mcp

⭐ 110 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**面向编码代理与终端用户的 2.3M ML 论文知识图谱 MCP 服务**

由 Tiptree Systems 构建的机器学习研究知识图谱，以 MCP 服务器（stdio 与 Streamable HTTP）和 CLI 形式提供：链接 2.3M 篇 ML/AI 论文（arXiv、OpenReview 及多个会议）、基准排行榜与 SOTA 表、GitHub 代码、Hugging Face 数据集与模型、28,000+ 研究方向与 25,000+ 生成式研究提案，并带回到原始论文与页面的来源追踪。面向编码代理（Cursor、Claude Code、Codex、Google Antigravity 等）与终端用户，无需 API key；提供九个可选研究技能与 MCP Apps 交互卡片；托管与本地/自托管部署均可。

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

- 基准排行榜查询，支持参数规模与 regime 过滤及逐字来源引文
- 代码/模型/数据集到论文的关系追踪（official_code_for、dataset_for）
- 无需 API key，托管 MCP 服务器或 uvx 本地运行均可
- 九个可选研究技能（novelty 检查、文献综述、SOTA 表构建等）

## 适用场景

- 让编码代理在实现前检索相关论文与基线
- 构建带逐字来源引文的 SOTA 对比表
- 把 GitHub 实现追溯到其原始论文
- 查找某方向的研究者、机构与会议日程

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L12: Lacuna, built by Tiptree Systems, is a research map of machine learning: a heterogeneous knowledge graph linking 2.
> L14: Lacuna Research MCP gives coding agents and terminal users:
> L286: The MCP server provides tools. These nine optional skills teach your agent how to

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 81 --> 108
    line [83, 85, 87, 91, 94, 96, 97, 98, 99, 101, 103, 104, 105, 104, 105, 106, 105, 105]
```

2026-11-27 83 → 2026-12-26 105（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a009c4c820b5` · [字段定义](../../DATASET.md)*
