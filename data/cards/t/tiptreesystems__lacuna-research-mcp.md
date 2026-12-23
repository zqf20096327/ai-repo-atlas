# tiptreesystems/lacuna-research-mcp

⭐ 105 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tiptreesystems/lacuna-research-mcp) · [官网](https://lacuna.tiptreesystems.com) · 组织维护

**面向编码 agent 的机器学习研究图谱 MCP 服务器**

由 Tiptree Systems 构建的 MCP 服务器，把 Lacuna（机器学习研究知识图谱）暴露给编码 agent：检索论文、研究方向、作者、机构、venue 及 AI 生成的研究提案，每个派生对象带回到原始论文页面的来源链。图谱覆盖 229 万论文、21.5 万作者档案、2.8 万研究方向、2.5 万提案。支持托管 HTTP 端点或本地 uvx 运行，提供 Cursor/VS Code/Claude Code/Codex 等客户端配置方式，需 Python 3.11+。仅覆盖 ML/AI 学术内容，不含传记或新闻。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 工具（search_lacuna/get_resource/get_paper 等）向 agent 暴露研究图谱
- 来源追踪：每个派生对象可回溯到具体论文与页面
- 图谱规模 229 万论文、21.5 万作者、2.8 万研究方向、2.5 万生成提案
- 托管端点与本地 stdio/streamable-http 两种部署方式

## 适用场景

- 实现前让 agent 检索最接近的已有工作与基线
- 从 GitHub 仓库追溯到其实现的原始论文与来源
- 比较 venue、机构与研究者产出，绘制领域版图
- 检索 AI 生成的研究提案作为选题线索

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L4:  MCP server
> L11: Lacuna Research MCP gives AI researchers' coding agents:
> L302: Lacuna's pipeline reconciles scholarly records from OpenAlex, OpenReview, DBLP, and arXiv; extracts concept elemen

## 星数曲线

```mermaid
xychart-beta
    title "tiptreesystems/lacuna-research-mcp 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 75 --> 108
    line [77, 80, 83, 85, 87, 91, 94, 96, 97, 98, 99, 101, 103, 104, 105, 104, 105, 106, 105, 105]
```

2026-11-24 77 → 2026-12-23 105（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9d2ef2b85fc0` · [字段定义](../../DATASET.md)*
