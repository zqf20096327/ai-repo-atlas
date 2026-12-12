# atomicstrata/llm-wiki-compiler

⭐ 2,324 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**面向开发者/研究者：把原始资料编译为可引用溯源的 markdown wiki**

实现 Karpathy 提出的 LLM Wiki 模式：将论文、笔记、PDF、网页等原始资料经两阶段 LLM 管线一次性编译为带类型、引用与溯源元数据的互链 wiki 页面，供 agent 与人检索、查询、审阅与导出。运行时强制执行信任门与生命周期配置（profile.json），支持 BM25+语义混合检索、审阅队列、新鲜度修复与 eval 评估。以 npm CLI、SDK、MCP server 与本地 viewer 提供；无 API key 时可用 `llmwiki proof` 演示检索但非完整编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 LLM 管线生成 concept/entity/comparison/overview 类型页面，段落与声明带源文件行级引用
- profile.json 声明实体 schema、状态机与信任门，由写入路径强制执行而非仅提示词约定
- 混合检索（语义块搜索+BM25 重排+wikilink 图扩展）构建证据包；`llmwiki serve` 暴露 MCP 工具
- 多种可移植导出：OKF、JSON、JSON-LD、GraphML、Marp、llms.txt；`llmwiki eval` 报告健康分与引用覆盖率

## 适用场景

- 把论文、笔记、转录稿编译成可审计的持久知识库
- 给 agent 提供带引用的稳定 context pack 而非散落文件
- 本地浏览与查询编译结果，或通过 MCP 暴露给兼容 agent
- 用 AutoSci/Newsroom 模板搭建科研或编辑工作流知识系统

## 场景标签

`知识库管理` `科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L75: llmwiki implements the LLM Wiki pattern: instead of re-discovering knowledge from raw files at query time, compile 
> L91: - **Compiled wiki, not chunks.** A two-phase LLM pipeline extracts concepts, then generates typed pages: `concept`,
> L101: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF 

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2249 --> 2324
    line [2255, 2259, 2260, 2264, 2266, 2270, 2273, 2276, 2274, 2275, 2276, 2277, 2279, 2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2318]
```

2026-11-13 2,255 → 2026-12-12 2,318（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1b35e0f38bee` · [字段定义](../../DATASET.md)*
