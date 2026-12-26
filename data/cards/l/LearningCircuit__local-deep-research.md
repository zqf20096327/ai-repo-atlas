# LearningCircuit/local-deep-research

⭐ 9,892 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，带引文生成研究报告**

面向想要掌控数据的用户的 AI 研究助手：接收复杂问题后自动检索网页、学术论文（arXiv、PubMed 等）与本地文档，综合生成带引文的研究报告。支持 LangGraph Agent 研究策略，由 LLM 决定搜索对象与时机；可将检索到的来源下载到加密知识库并建立索引。数据按用户隔离，使用 SQLCipher AES-256 加密，并支持出口范围控制。本地模型推理需配合 Ollama 等运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多搜索引擎检索（10+ 引擎含 arXiv、PubMed）并生成带引文报告
- LangGraph Agent 策略自主决定搜索与综合时机
- SQLCipher AES-256 按用户加密知识库，密码不存储
- egress 范围控制（Adaptive/Public/Private/Strict 模式）

## 适用场景

- 在本地硬件上做深度研究并保留全部数据
- 把检索到的论文和网页积累成可检索的个人知识库
- 学术场景下引用来源的快速事实核查

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L84: You ask a complex question. Local Deep Research (LDR):

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9647 --> 9914
    line [9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892]
```

2026-11-27 9,669 → 2026-12-26 9,892（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5a46c7f2f95b` · [字段定义](../../DATASET.md)*
