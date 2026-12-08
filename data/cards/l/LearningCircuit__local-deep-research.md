# LearningCircuit/local-deep-research

⭐ 9,760 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的研究助手：多引擎检索并生成带引文报告**

面向希望数据自持的用户，通过多个 LLM 与搜索引擎执行深度研究流程：接收复杂问题后自动检索网页、学术论文（arXiv、PubMed、Semantic Scholar）与本地文档，合成为带引文的报告。提供 LangGraph Agent 研究策略（由 LLM 决定搜索路径）与快速流水线两种模式；研究结果可下载入加密资料库并建立索引供后续检索。数据以每用户隔离的 SQLCipher（AES-256）数据库存储，API key 加密保存于同一库内。提供 Docker、Docker Compose 与 pip 三种安装途径，支持 Linux/macOS/Windows。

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

- 多搜索引擎检索（arXiv、PubMed、Semantic Scholar、私有文档）并合成带引文报告
- LangGraph Agent 策略由 LLM 自主决定搜索与合成时机
- 每用户隔离的 SQLCipher AES-256 加密数据库，密码不存储
- Egress 范围控制（Adaptive/Public only/Private only/Strict/Unprotected）

## 适用场景

- 在本地硬件上对复杂问题做带引文的深度研究
- 构建可检索的私人学术/文档知识库
- 隐私敏感环境下让推理与检索尽可能留在本机

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L84: You ask a complex question. Local Deep Research (LDR):

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9514 --> 9775
    line [9535, 9560, 9567, 9578, 9582, 9584, 9593, 9599, 9605, 9613, 9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9754]
```

2026-11-08 9,535 → 2026-12-08 9,754（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `915ccac3e20d` · [字段定义](../../DATASET.md)*
