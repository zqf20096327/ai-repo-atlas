# atomicstrata/llm-wiki-compiler

⭐ 2,314 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**开发者知识编译器：原始资料编译为带引用的关联 wiki**

实现 Karpathy 提出的 LLM Wiki 模式的 CLI/SDK/MCP 工具：将论文、笔记、PDF、网页等原始资料经两阶段 LLM 流水线编译为概念、实体、对比、概览类型的互链 markdown 页面，段落与声明附带源文件与行号引用，lint 校验链接。检索采用语义分块、BM25 重排与 wikilink 图扩展。支持生命周期配置文件（profile.json）定义实体模式、状态机与信任门，运行时强制执行而非依赖提示约定。提供本地只读查看器、eval 评测、OKF 格式导入导出，以及通过 MCP 向 agent 暴露查询工具。需 API key 进行编译，但 llmwiki proof 演示无需凭据。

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

- 两阶段 LLM 流水线生成带源引用的 typed wiki 页面
- MCP server 向 agent 暴露 ingest/compile/query/context-pack 等工具
- 混合检索：语义分块 + BM25 重排 + wikilink 图扩展
- OKF/JSON/JSON-LD/GraphML/Marp/llms.txt 多格式导出

## 适用场景

- 把论文、笔记、转录稿编译成可审计的持久知识库
- 给 agent 提供带引用的稳定上下文包
- 用签名模板分发领域知识系统（autosci/newsroom）
- 团队知识需要新鲜度检查与人工审核门时使用

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L75: llmwiki implements the LLM Wiki pattern: instead of re-discovering knowledge from raw files at query time, compile 
> L101: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF 
> L102: - **SDK.** `createWiki({ root })` drives ingest, compile, query, context, status, export, eval, and OKF import/exp

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2248 --> 2320
    line [2254, 2255, 2259, 2260, 2264, 2266, 2270, 2273, 2276, 2274, 2275, 2276, 2277, 2279, 2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2314]
```

2026-11-12 2,254 → 2026-12-11 2,314（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `014abdd89076` · [字段定义](../../DATASET.md)*
