# LearningCircuit/local-deep-research

⭐ 9,885 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，聚合多搜索引擎并生成带引用报告**

自托管的 agentic 研究助手：接收复杂问题后自动跨网页、学术论文（arXiv、PubMed 等 10+ 引擎）与用户私有文档检索，由 LLM 决定搜索策略并合成带引用报告。支持本地与云端 LLM（Ollama、llama.cpp、OpenAI 兼容端点等）。研究来源可下载进 AES-256 加密的个人知识库，嵌入索引后可检索。提供 egress scope 五档出站控制。安装方式含 Docker、Docker Compose、pip，支持 Linux/macOS/Windows；要求支持 AVX 指令集的 CPU（2011 年后 x86-64 或 ARM64）。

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

- 多引擎检索（arXiv、PubMed、Semantic Scholar、SearXNG、私有文档）并合成带引用报告
- LangGraph agent 策略由 LLM 自主决定搜索引擎与综合时机
- SQLCipher AES-256 每用户隔离加密数据库，密码不存储
- 五档 egress scope 控制（Adaptive/Public/Private/Strict/Unprotected）

## 适用场景

- 在本地硬件上隐私优先地做深度文献调研
- 把检索到的论文沉淀为可检索的加密知识库
- 用本地 LLM 跑多搜索引擎的自动化研究任务

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas
> L91: **LangGraph Agent Strategy** — An autonomous agentic research mode where the LLM decides what to search, which spec

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9628 --> 9908
    line [9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885]
```

2026-11-26 9,651 → 2026-12-25 9,885（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d0e9223377ec` · [字段定义](../../DATASET.md)*
