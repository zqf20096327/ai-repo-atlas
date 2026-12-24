# atomicstrata/llm-wiki-compiler

⭐ 2,348 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) · [官网](https://llmwiki.atomicstrata.ai) · 个人维护

**知识编译器 CLI：把笔记/PDF/网页编译成可引用的本地 wiki**

基于 Karpathy 提出的 LLM Wiki 模式的命令行工具：对原始资料执行两阶段 LLM 流水线，先抽取概念，再生成 concept/entity/comparison/overview 四类 typed 页面，段落与声明引用源文件及行号范围，llmwiki lint 校验链接。提供混合检索（语义分块+BM25+wikilink 图扩展）、本地只读 viewer、页审队列与新鲜度修复、eval 健康度报告，并可通过 MCP server、TypeScript SDK、OKF/JSON-LD/GraphML/Marp 等导出与其他工具和 agent 交换知识。通过 Lifecycle Profiles（.llmwiki/profile.json）声明实体模式、关系、审核门与工作流，规则由运行时强制执行，无 profile 时使用内置默认配置。不支持作为通用静态站点生成器或本体数据库使用。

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

- 两阶段 LLM 流水线生成带引文溯源的 typed wiki 页面，lint 校验链接
- 混合检索：语义分块搜索、BM25 重排与 wikilink 图扩展生成证据包
- MCP server 暴露 ingest/compile/query/lint/eval/context-pack 等工具，另附 TypeScript SDK
- Lifecycle Profiles 以 fail-closed 方式声明实体模式、信任门与工作流，模板经 Ed25519 签名分发

## 适用场景

- 把论文、笔记、转录、PDF 编译成可长期积累引用的知识库
- 为 AI agent 提供带出处的稳定 context pack
- 团队知识需要审核队列、新鲜度检查与质量门控时使用
- 以 OKF/JSON-LD 等格式在不同工具间交换编译后的知识

## 场景标签

`知识库管理` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L84: llmwiki implements the LLM Wiki pattern: instead of re-discovering knowledge from raw files at query time, compile 
> L91: - Give agents a stable, citation-aware context pack instead of a pile of loose files.
> L100: - **Compiled wiki, not chunks.** A two-phase LLM pipeline extracts concepts, then generates typed pages: `concept`

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/llm-wiki-compiler 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2270 --> 2350
    line [2276, 2277, 2279, 2283, 2287, 2291, 2297, 2299, 2300, 2304, 2306, 2311, 2314, 2318, 2324, 2325, 2329, 2330, 2332, 2334, 2335, 2338, 2340, 2344]
```

2026-11-25 2,276 → 2026-12-24 2,344（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e19a73e0ec01` · [字段定义](../../DATASET.md)*
