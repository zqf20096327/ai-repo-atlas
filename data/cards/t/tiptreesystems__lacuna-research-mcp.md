# tiptreesystems/lacuna-research-mcp

⭐ 110 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**面向编程 Agent 的 ML 论文/基准知识图谱检索 MCP 服务**

由 Tiptree Systems 构建的 MCP 服务器：将 230 万篇 ML/AI 论文（arXiv、OpenReview 及主要会议）、基准排行榜、GitHub 代码、Hugging Face 数据集与模型、研究方向、作者与会议日程组织为知识图谱，并提供回溯到原始论文的来源链。供编码 Agent 与终端用户通过 MCP（stdio 或 Streamable HTTP）接入，支持托管服务器与本地安装两种方式，无需 API key；附带 CLI 可直接查询，并提供九个可选的 agent 研究技能。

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

- 2.3M 论文 + 28,000+ 研究方向 + 25,000+ 生成研究提案的知识图谱
- 基准排行榜查询，支持参数规模过滤与逐字原文引用
- GitHub 仓库/数据集/模型到论文的 official_code_for、dataset_for 关系追踪
- 支持 MCP Apps 的宿主可内联渲染交互式卡片

## 适用场景

- 让编码 Agent 在对话中查询 SOTA 排行榜与论文原文摘录
- 从一个 GitHub 实现回溯到其原始论文与许可文本
- 查阅作者产出、机构名单与会议日程（如 NeurIPS 2026）

## 场景标签

`编码 Agent` `知识图谱` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L13: Lacuna, built by Tiptree Systems, is a research map of machine learning: a heterogeneous knowledge graph linking 2.
> L15: Lacuna Research MCP gives coding agents and terminal users:

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2027-01-02"]
    y-axis "stars" 93 --> 111
    line [94, 96, 97, 98, 99, 101, 103, 104, 105, 104, 105, 106, 105, 110, 110]
```

2026-12-03 94 → 2027-01-02 110（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `72765ffc6567` · [字段定义](../../DATASET.md)*
