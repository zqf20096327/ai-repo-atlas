# assafelovic/gpt-researcher

⭐ 31,317 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/assafelovic/gpt-researcher) · [官网](https://gptr.dev) · 个人维护

**自主深度研究 Agent：对任意数据生成带引用的研究报告**

自主运行的深度研究 Agent：规划与执行两类 agent 将任务拆解为研究问题，抓取网页与本地文档并逐源摘要溯源，聚合为带引用的详细报告，支持 PDF/Word/Markdown 导出。默认路径不强制需要嵌入或 API key（Jev 过滤器可选、BM25 本地回退）。以 PyPI 包、Python 服务（uvicorn）与 Docker 方式运行，附 HTML/JS 与 NextJS 两种前端，并可通过 MCP Server 供 Claude Desktop 等应用接入。每次运行的成本有估算与追踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 7.4 天,年发版 13,252 位贡献者
- 涨星:近 1 天 **+19**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- planner/execution/publisher 多 agent 流水线生成带引用研究报告
- 支持网页与本地文档（PDF/CSV/Excel/Word/PPT/Markdown）两类研究源
- MCP Client 混合检索（web+MCP）与独立 MCP Server 供 Claude 集成
- 递归 Deep Research 树状探索，可配置深度与广度，成本约 $1.30/次

## 适用场景

- 对某个研究问题自动产出带引用的长篇研究报告
- 基于本地文档库（PDF/Excel 等）开展资料调研
- 把深度研究能力接入 Claude Desktop 等 AI 应用
- 面向特定领域定制专属研究 agent（任务专属 agent）

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L20: **GPT Researcher is the first open deep research agent designed for both web and local research on any given task.*
> L22: The agent produces detailed, factual, and unbiased research reports with citations. GPT Researcher provides a full 
> L53: The core idea is to utilize 'planner' and 'execution' agents. The planner generates research questions, while the e

## 星数曲线

```mermaid
xychart-beta
    title "assafelovic/gpt-researcher 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30837 --> 31348
    line [30879, 30908, 30934, 30965, 30970, 30986, 31008, 31031, 31049, 31066, 31076, 31083, 31099, 31126, 31141, 31150, 31159, 31169, 31184, 31197, 31217, 31233, 31247, 31259, 31277, 31288, 31306]
```

2026-11-25 30,879 → 2026-12-24 31,306（+427）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60560f068f94` · [字段定义](../../DATASET.md)*
