# atomicstrata/llm-wiki-compiler

⭐ 2,318 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**面向开发者的 LLM 知识编译 CLI：原始资料编译为带引用的 wiki**

实现 Karpathy 的 LLM Wiki 模式的 CLI/SDK 工具：通过两阶段 LLM 流水线把论文、笔记、PDF、网页、转录等原始资料编译为互链、引用可溯源的 markdown wiki 页面（concept/entity/comparison/overview 类型）。配混合检索（语义分块+BM25+wikilink 图扩展）、评审队列与信任门、新鲜度修复、eval 健康度报告。可通过 CLI 查询、MCP 服务器供 agent 使用、TypeScript SDK 嵌入，并用 CLP 配置文件定制领域生命周期与工作流，支持签名模板分发。需 Node.js 24+，以 npm 全局安装。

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

- 两阶段编译生成带引用溯源（文件+行区间）的类型化 wiki 页面
- 混合检索：语义分块、BM25 重排与 wikilink 图扩展构建证据包
- MCP 服务器暴露 ingest/compile/query/lint/eval 等工具，SDK 支持 TypeScript 嵌入
- CLP 配置文件由运行时强制执行信任门与评审工作流，支持签名领域模板

## 适用场景

- 把论文、实验笔记编译成可持续积累、可审计的研究知识库
- 给 agent 提供带出处的稳定上下文包而非散落文件
- 用评审队列和 lint 对生成知识做质量与新鲜度维护
- 通过 OKF/JSON-LD/GraphML 等格式与下游工具交换知识

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L73: Compile raw sources into an interlinked, citation-traceable markdown wiki that agents and humans can browse, query,
> L75: llmwiki implements the LLM Wiki pattern: instead of re-discovering knowledge from raw files at query time, compile 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `dc20bfb75d45` · [字段定义](../../DATASET.md)*
