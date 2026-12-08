# tiptreesystems/lacuna-research-mcp

⭐ 101 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**给编码 agent 提供 ML 研究知识图谱检索的 MCP 服务器**

Tiptree Systems 开发的 MCP 服务器，把 Lacuna（机器学习研究图谱）暴露给编码 agent：可检索研究方向、论文、作者、机构、会议及 AI 生成的研究提案，每条派生对象带回到原始论文页码的来源链。图谱来自 OpenAlex、OpenReview、DBLP、arXiv 的对齐管道，覆盖 229 万+论文、21.5 万+作者档案、2.8 万+研究方向与 2.5 万+提案。支持托管 HTTP 连接或经 uvx/PyPI 本地运行，兼容 Cursor、VS Code、Claude、Codex、Antigravity 等客户端；语料仅覆盖 ML/AI 研究内容。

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

- 暴露 search_lacuna/get_resource/get_paper 等工具，支持方向/论文/作者/会议/提案/资源六类检索
- 研究提案由 The Alien Space of Science 生成，并注明非已发表结论
- 每个派生对象带回到论文具体页码的来源轨迹
- 提供两个可选 research skills（查先行工作、代码溯源到论文）

## 适用场景

- 实现某方法前让 agent 检索最接近的先行工作与基线
- 追溯某个 GitHub 仓库对应的原始论文及其记录关系
- 查找代码库、数据集、模型等与论文关联的研究资源
- 生成某研究方向的候选提案作为调研起点

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L4:  MCP server
> L9: Lacuna, built by Tiptree Systems, is a research map of machine learning: a heterogeneous knowledge graph linking pap
> L302: Lacuna's pipeline reconciles scholarly records from OpenAlex, OpenReview, DBLP, and arXiv; extracts concept elemen

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 58 --> 102
    line [61, 63, 65, 67, 68, 69, 70, 72, 74, 76, 77, 80, 83, 85, 87, 91, 94, 96, 97, 98, 99, 99]
```

2026-11-08 61 → 2026-12-08 99（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8799f7fc4a5e` · [字段定义](../../DATASET.md)*
