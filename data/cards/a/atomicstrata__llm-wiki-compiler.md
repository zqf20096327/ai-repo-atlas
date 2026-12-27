# atomicstrata/llm-wiki-compiler

⭐ 2,352 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**把笔记/PDF/网页编译成可溯源 Markdown wiki 的 CLI**

llmwiki 是一个 Node.js CLI/SDK/MCP 服务器：把笔记、PDF、转录、网页等原始资料经两阶段 LLM 流水线编译为互相链接、带来源引用的本地 Markdown wiki。提供混合检索（语义分块 + BM25 重排 + wikilink 图扩展）、审查队列、lint 校验、新鲜度修复与 eval 评测；通过 profile.json 定义实体、关系与生命周期门禁，由运行时强制执行而非提示约定。支持 Windows/macOS/Linux，通过 MCP 向 agent 暴露工具，并支持多种导出格式。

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

- 两阶段流水线生成 concept/entity/comparison/overview 四类页面，段落与声明引用来源文件及行号
- 混合检索：语义分块搜索、BM25 重排、wikilink 图扩展生成证据包
- MCP 服务器暴露 ingest/compile/query/lint/eval/context-pack 等工具
- Lifecycle Profiles 以 profile.json 声明实体模式与信任门禁，违规写入 fail-closed

## 适用场景

- 把论文和实验记录编译成带引用的可查询研究知识库
- 给 AI agent 提供稳定的引用感知 context pack
- 需要来源可审计、带审查队列的知识生产流程
- 通过 MCP 让 agent 读写和查询已编译的 wiki

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L12: llmwiki turns your notes, PDFs, transcripts, and web pages into a local Markdown wiki. It links related topics and 
> L100: - **Compiled wiki, not chunks.** A two-phase LLM pipeline extracts concepts, then generates typed pages: `concept`
> L110: - **MCP server.** `llmwiki serve` exposes ingest, compile, query, lint, read, status, eval, context-pack, and OKF 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `29ed325406f4` · [字段定义](../../DATASET.md)*
