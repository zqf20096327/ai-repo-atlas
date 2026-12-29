# LearningCircuit/local-deep-research

⭐ 9,901 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 个人维护

**本地运行的 AI 深度研究助手，多 LLM 多搜索引擎生成带引用报告**

面向需要隐私控制的用户：输入复杂问题后自动搜索网络、学术论文与本地文档，综合生成带引用的研究报告。支持本地与云端 LLM（Ollama、llama.cpp 及 OpenAI 兼容端点），内置 arXiv、PubMed 等 10+ 搜索引擎。核心机制包括 LangGraph agent 研究策略、下载源构建加密个人知识库（SQLCipher AES-256、按用户隔离）、以及按 Public/Private/Strict 划分的 egress 范围控制。提供 Docker、docker compose 与 pip 三种安装方式，需 AVX 能力 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LLM 与 10+ 搜索引擎的 agentic 深度研究，输出带引用报告
- 本地单卡 RTX 3090（Qwen3.6-27B）报告 ~95% SimpleQA（n=500）
- 研究源下载入加密知识库，本地文档与实时网络联合检索
- 每用户隔离 SQLCipher 加密数据库与 egress 范围控制

## 适用场景

- 在本地硬件上隐私优先地做深度研究与文献调研
- 把 arXiv/PubMed/网页源沉淀为可检索的个人知识库
- 研究过程强制限定只走本地模型与本地数据源

## 场景标签

`RAG` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9673 --> 9921
    line [9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892, 9895, 9901, 9901]
```

2026-11-30 9,693 → 2026-12-29 9,901（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c5249a5538ea` · [字段定义](../../DATASET.md)*
