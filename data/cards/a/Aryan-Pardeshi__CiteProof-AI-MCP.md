# Aryan-Pardeshi/CiteProof-AI-MCP

⭐ 107 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Aryan-Pardeshi/CiteProof-AI-MCP) · [官网](https://citeproof.top/) · 个人维护

**为 AI 文献综述提供引用核验与 PRISMA 审计的 MCP 工具**

面向系统综述场景的反幻觉核查工具，分两部分：MCP 服务器内置 40 个证据审计工具，逐一比对引文与原文、经 Crossref/doi.org 查 DOI 与撤稿、核对 PRISMA 计数与审阅者一致性，自身不含语言模型、无需 API key；配套研究应用以 24 个 agent 的 LangGraph 流水线写出带出处的论文，设 3 个人工审批门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个 MCP 审计工具：引文比对、DOI/撤稿核查、PRISMA 计数校验
- MCP 服务器不含语言模型，无需 API key，本地运行
- 24 agent 研究流水线，3 个人工质量门与确定性证据存储
- 支持 Claude Science/Desktop/Code 及任意 stdio MCP 客户端接入

## 适用场景

- 系统综述中核验 AI agent 给出的引文与数字是否有据
- 生成带证据溯源和 PRISMA 流程图的学术论文
- 记录综述检索、筛选与偏倚评估的审计轨迹

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Anti-hallucination checks for AI literature reviews.** CiteProof checks recorded quotes and numbers against the so
> L29: |**What it is**|An MCP server with 40 evidence and audit tools|A web app with a 24-agent research pipeline|
> L133: An AI-powered multi-agent research workspace with **two modes**: fast web research that returns a cited report, an

## 星数曲线

```mermaid
xychart-beta
    title "Aryan-Pardeshi/CiteProof-AI-MCP 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 86 --> 114
    line [104, 106, 108, 109, 88, 104, 105, 108, 110, 111, 112, 111, 110, 111, 107, 107]
```

2026-10-28 104 → 2026-11-30 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `2759deb82bf1` · [字段定义](../../DATASET.md)*
