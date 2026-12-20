# atomicstrata/llm-wiki-compiler

⭐ 2,335 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**把原始资料编译成可引用、可检索 wiki 的开发者 CLI/SDK 工具**

按 Karpathy 的 LLM Wiki 模式实现的知识编译器：将论文、笔记、PDF、网页等原始资料经两阶段 LLM 流水线编译为带类型页面与引用溯源的互链 markdown wiki，页面含来源行号引用并由 lint 校验；检索采用语义分块、BM25 重排与 wikilink 图扩展，生成供 agent 使用的证据包。通过 CLI、TypeScript SDK、MCP server 与本地只读查看器四类入口运行，生命周期由可验证的 profile.json 配置驱动并 fail-closed。要求 Node.js 24 及以上，LLM 调用需配置 provider，但 llmwiki proof 无需 API key 即可演示检索路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 LLM 流水线生成 concept/entity/comparison/overview 四类页面，段落与声明带来源行号引用
- 混合检索：语义分块 + BM25 重排 + wikilink 图扩展生成证据包
- MCP server（含 HTTP 模式与 --read-only）与 TypeScript SDK（createWiki）两种集成方式
- 生命周期规则由运行时强制执行（写路径信任门），lint/eval 提供健康分与引用覆盖率报告

## 适用场景

- 把论文、笔记、转录稿编译成带引用的知识库供 agent 检索
- 为 agent 准备带溯源与审查门禁的持久上下文包
- 科研团队用 AutoSci 模板管理论文、实验与稿件的知识沉淀
- 导出 OKF/JSON-LD/GraphML/Marp/llms.txt 供下游系统消费

## 场景标签

`知识库管理` `科研工具` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L101: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF 
> L102: - **SDK.** `createWiki({ root })` drives ingest, compile, query, context, status, export, eval, and OKF import/exp
> L75: llmwiki implements the LLM Wiki pattern: instead of re-discovering knowledge from raw files at query time, compile 

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2268 --> 2341
    line [2276, 2274, 2275, 2276, 2277, 2279, 2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2318, 2324, 2325, 2329, 2330, 2332, 2334, 2335]
```

2026-11-21 2,276 → 2026-12-20 2,335（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fc8b5dbc571e` · [字段定义](../../DATASET.md)*
