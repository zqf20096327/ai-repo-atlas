# Aryan-Pardeshi/CiteProof-AI-MCP

⭐ 107 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/Aryan-Pardeshi/CiteProof-AI-MCP) · [官网](https://citeproof.top/) · 个人维护

**为 AI 文献综述做引文与证据核查的 MCP 审计工具集**

由两部分组成：MCP server 提供 40 个证据与审计工具，对 agent 产出的引文做逐条核查——引文与原文匹配、DOI 经 Crossref/doi.org 查询、引用与参考文献列表匹配、PRISMA 计数守恒校验、Cohen's kappa 评分者一致性、RoB 2/ROBINS-I 偏倚判定规则；server 本身不含语言模型，仅审计执行搜索的 agent。另有 CiteProof Research 网页应用，含 24-agent 流水线、3 个人工质量门，依赖 OpenAI 兼容端点，输出 PDF/DOCX 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 含 40 个证据与审计工具，内部无语言模型、无需 API key
- 引文核查：原文匹配、DOI 与撤稿查询、参考文献匹配、PRISMA 计数校验
- 支持 Claude Science/Claude Desktop/Claude Code 等本地 stdio MCP 客户端
- Research 应用提供 24-agent 流水线与 3 个人工审批质量门

## 适用场景

- 系统综述中为 AI agent 的引文留存可导出的审计轨迹
- 核查 AI 生成的引文是否真实存在于原文
- 跟踪 PRISMA 流程计数与筛选记录
- 生成带证据溯源的完整研究论文草稿

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Anti-hallucination checks for AI literature reviews.** CiteProof checks recorded quotes and numbers against the so
> L29: |**What it is**|An MCP server with 40 evidence and audit tools|A web app with a 24-agent research pipeline|
> L41: The server has no language model inside. The agent searches, reads, decides and writes. The server stores each deci

## 星数曲线

```mermaid
xychart-beta
    title "Aryan-Pardeshi/CiteProof-AI-MCP 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 86 --> 114
    line [92, 104, 106, 108, 109, 88, 104, 105, 108, 110, 111, 112, 111, 110, 111, 107, 107]
```

2026-10-27 92 → 2026-11-29 107（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `e656f60fe412` · [字段定义](../../DATASET.md)*
