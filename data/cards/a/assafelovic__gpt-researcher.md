# assafelovic/gpt-researcher

⭐ 31,351 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/assafelovic/gpt-researcher) · [官网](https://gptr.dev) · 个人维护

**自主深度研究代理：任意任务生成带引用的研究报告**

开源深度研究代理，由规划与执行两类 agent 协作：规划器生成研究问题，执行 agent 抓取并汇总信息，发布器聚合为带引用的研究报告。支持网络与本地文档（PDF/CSV/Excel/Word 等）检索，提供 MCP 客户端接入 GitHub、数据库等数据源，MCP 服务器移至独立仓库 gptr-mcp 供 Claude 等应用调用。通过 pip 包、源码或 Docker 运行，需配置 OpenAI 与 Tavily API key；上下文过滤默认用 Jev，无 key 时回退到本地 BM25 关键词排序。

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

- planner/execution/publisher 多 agent 协作生成超 2000 词报告并聚合 20+ 来源
- MCP 客户端混合检索 + 独立 MCP 服务器供 Claude Desktop 集成
- 上下文过滤默认 Jev 模型，无 key 时回退本地 BM25，embeddings 可选
- 支持 Gemini 内联插图生成、本地文档研究与 LangSmith 追踪

## 适用场景

- 把一个研究问题变成带引用的深度调研报告
- 基于本地文档库做研究并导出 PDF/Word/Markdown
- 给 Claude 等 AI 助手接入深度研究能力

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L20: **GPT Researcher is the first open deep research agent designed for both web and local research on any given task.*
> L53: The core idea is to utilize 'planner' and 'execution' agents. The planner generates research questions, while the e

## 星数曲线

```mermaid
xychart-beta
    title "assafelovic/gpt-researcher 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 30927 --> 31389
    line [30965, 30970, 30986, 31008, 31031, 31049, 31066, 31076, 31083, 31099, 31126, 31141, 31150, 31159, 31169, 31184, 31197, 31217, 31233, 31247, 31259, 31277, 31288, 31306, 31317, 31332, 31351]
```

2026-11-28 30,965 → 2026-12-27 31,351（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d927a2b15b4c` · [字段定义](../../DATASET.md)*
