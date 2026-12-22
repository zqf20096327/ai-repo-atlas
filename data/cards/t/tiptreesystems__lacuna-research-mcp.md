# tiptreesystems/lacuna-research-mcp

⭐ 105 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**面向 coding agent 的 ML 研究知识图谱 MCP server**

Tiptree Systems 开发的 MCP server，将 Lacuna（机器学习研究知识图谱）接入编码 agent：通过 search_lacuna、get_resource、get_paper、get_hypothesis 等工具检索论文、研究方向、作者、会议与 AI 生成的研究提案，每个派生对象带回到原文与页码的 source trail。图谱来自 OpenAlex、OpenReview、DBLP、arXiv 的调和，覆盖 229 万+ 论文、21.5 万+ 作者档案、2.8 万+ 研究方向。支持 Cursor、VS Code、Claude 等客户端的托管连接或本地 uvx 运行。范围仅限 ML/AI 研究内容，不含传记或新闻。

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

- 将 229 万+ 论文、21.5 万+ 作者档案的 ML 研究图谱通过 MCP 工具暴露给 agent
- 每个派生对象提供回到论文与页码的 source trail
- 支持托管 HTTP server 与本地 uvx 运行两种接入方式
- 提供 repo→论文溯源、文献检索、读前调研等研究技能（skills）

## 适用场景

- 实现某个方法前让 agent 检索最近相关工作和基线
- 从 GitHub 仓库追溯到其对应的原始论文与来源
- 为长上下文注意力等主题生成阅读清单
- 对比会议、机构的发表活动与研究人员分布

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L9: Lacuna, built by Tiptree Systems, is a research map of machine learning: a heterogeneous knowledge graph linking pap
> L11: Lacuna Research MCP gives AI researchers' coding agents:
> L302: Lacuna's pipeline reconciles scholarly records from OpenAlex, OpenReview, DBLP, and arXiv; extracts concept elemen

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 75 --> 108
    line [77, 80, 83, 85, 87, 91, 94, 96, 97, 98, 99, 101, 103, 104, 105, 104, 105, 106, 105, 105]
```

2026-11-23 77 → 2026-12-22 105（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `131c09f0165f` · [字段定义](../../DATASET.md)*
