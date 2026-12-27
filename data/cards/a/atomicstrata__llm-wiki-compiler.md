# atomicstrata/llm-wiki-compiler

⭐ 2,353 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**CLI 知识编译器：将笔记/PDF/网页编译为带引用的本地 Markdown wiki**

llmwiki 实现 Karpathy 的 LLM Wiki 模式：原始资料在编译阶段经两阶段 LLM 流水线抽取概念，生成 concept/entity/comparison/overview 四类带引用的 wiki 页面，查询时直接使用编译产物而非临时检索。支持混合检索（语义分块+BM25+wikilink 图扩展）、页审队列、新鲜度修复与 eval 健康度评估；通过 CLI、SDK、MCP server 与本地只读 viewer 暴露能力，可导出 OKF/JSON/GraphML/Marp。不可用作通用静态站点生成器或重型本体数据库。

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

- 编译期生成带段落级源引用的互链 wiki 页面，llmwiki lint 校验链接
- MCP server 暴露 ingest/compile/query/lint/eval/context-pack 等工具给兼容 agent
- Configurable Lifecycle Profiles 以 fail-closed 的 profile.json 声明实体 schema、关系与信任门
- 跨 17 类 provider 可移植（Anthropic、OpenAI 兼容服务器、Ollama 等）

## 适用场景

- 把论文、笔记、转录稿和网页编译成可审计的持久知识库
- 给 agent 提供带引用的稳定上下文包而非一堆散文件
- 通过 MCP 让本地 agent 查询和续编团队知识库
- 用 AutoSci/Newsroom 模板搭建研究或编辑部知识工作流

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L12: llmwiki turns your notes, PDFs, transcripts, and web pages into a local Markdown wiki. It links related topics and 
> L110: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF 
> L147: The key shift is moving work from query time to compile time. Traditional RAG repeatedly retrieves raw chunks and 

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2277 --> 2358
    line [2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2318, 2324, 2325, 2329, 2330, 2332, 2334, 2335, 2338, 2340, 2344, 2348, 2352, 2352]
```

2026-11-28 2,283 → 2026-12-27 2,352（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `228866d8267c` · [字段定义](../../DATASET.md)*
