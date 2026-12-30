# atomicstrata/llm-wiki-compiler

⭐ 2,361 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**把笔记/PDF/网页编译成带引证的本地 Markdown wiki**

实现 LLM Wiki 模式的知识编译器：对原始材料执行两阶段 LLM 流水线，生成带类型、含来源引证与行号范围的互链 wiki 页面；提供 CLI、SDK、本地只读查看器与 MCP server，支持混合检索（语义分块+BM25 重排+wikilink 图扩展）、审核队列、新鲜度检查与 eval 健康评分。支持 Windows/macOS/Linux，npm 安装。不具备通用静态站点生成器或重型本体数据库用途（README 自述限制）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 LLM 流水线生成 concept/entity/comparison/overview 四类页面
- 引证可溯源：段落与声明标注来源文件与行号，lint 校验链接
- MCP server 与 SDK，将 ingest/compile/query/lint/eval 暴露给 agent
- Open Knowledge Format（OKF）及 JSON/JSON-LD/GraphML/Marp/llms.txt 导出

## 适用场景

- 把论文、笔记、转录稿、PDF 编译成可查询的持久知识库
- 给 AI agent 提供稳定、带引证的上下文包
- 生成页面需经审核队列与质量门禁后才可发布
- 通过 MCP 让 agent 调用 ingest/compile/query/eval 等工具

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12: llmwiki turns your notes, PDFs, transcripts, and web pages into a local Markdown wiki. It links related topics and 
> L94: Compile raw sources into an interlinked, citation-traceable markdown wiki that agents and humans can browse, query,
> L112: - **Compiled wiki, not chunks.** A two-phase LLM pipeline extracts concepts, then generates typed pages: `concept`

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2280 --> 2368
    line [2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2318, 2324, 2325, 2329, 2330, 2332, 2334, 2335, 2338, 2340, 2344, 2348, 2352, 2353, 2361]
```

2026-12-01 2,287 → 2026-12-30 2,361（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f5c9299369f8` · [字段定义](../../DATASET.md)*
