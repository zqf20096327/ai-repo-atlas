# atomicstrata/llm-wiki-compiler

⭐ 2,306 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**知识编译器 CLI：把原始资料编译成可引用溯源的 wiki**

以 CLI、SDK 与 MCP 服务器形式提供的知识编译工具：将论文、笔记、PDF、网页等原始资料经两阶段 LLM 流水线提取概念并生成带类型（concept/entity/comparison/overview）的互链 markdown 页面，每段声明引用源文件与行号。检索采用语义块搜索加 BM25 重排与 wikilink 图扩展；写入路径强制执行信任门与审查队列，`llmwiki eval` 输出健康度与引用覆盖率。通过 profile.json 可定义实体模式、生命周期状态机与工作流，并提供 AutoSci、Newsroom 等模板。要求 Node.js 24+，npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两阶段 LLM 流水线生成带类型页面，声明级源引用与 lint 校验
- 混合检索：语义块搜索 + BM25 重排 + wikilink 图扩展
- 运行时信任门与审查队列，规则由运行时强制而非提示词约定
- MCP server 暴露 ingest/compile/query/lint/eval 等工具给兼容 agent

## 适用场景

- 把一批论文和笔记编译成可检索、可审计的持久知识库
- 为 agent 提供带引用的上下文包而非散乱原始文件
- 检测并修复过时、孤立的已编译页面
- 以 OKF/JSON/GraphML/Marp 等格式导出编译知识供下游使用

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L66: ## What llmwiki does
> L86: - **Compiled wiki, not chunks.** A two-phase LLM pipeline extracts concepts, then generates typed pages: `concept`,
> L96: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF e

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2239 --> 2312
    line [2245, 2250, 2252, 2254, 2255, 2259, 2260, 2264, 2266, 2270, 2273, 2276, 2274, 2275, 2276, 2277, 2279, 2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2306]
```

2026-11-08 2,245 → 2026-12-08 2,306（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `451cb0d67c81` · [字段定义](../../DATASET.md)*
