# LearningCircuit/local-deep-research

⭐ 9,928 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手：多引擎检索并生成带引用报告**

面向希望掌控数据的用户的 AI 研究助手：接收复杂问题后自动跨网络、学术论文（arXiv/PubMed/Semantic Scholar）与本地文档检索，综合生成带引用的研究报告；提供 LangGraph Agent 策略与快速 pipeline 模式，并将检索到的来源下载进加密知识库（SQLCipher AES-256、按用户隔离）供后续检索。支持 Docker（Linux/Compose）与 pip 安装，可配置 Ollama 或任意 OpenAI 兼容端点作为 LLM，并带出口范围（Public/Private/Strict）控制与 SSRF 防护。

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

- 多 LLM 与 10+ 搜索引擎的自动研究流程，生成带引用报告
- 本地加密知识库：来源下载、索引嵌入、可检索
- LangGraph Agent 策略自主决定搜索与综合时机
- 出口范围控制与 SSRF 防护、SQLCipher 加密存储

## 适用场景

- 在本地隐私环境下做学术与网络的深度调研
- 把 arXiv/PubMed/网页来源沉淀为可检索的个人知识库
- 家庭服务器/离线环境运行研究助手

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas
> L91: **LangGraph Agent Strategy** — An autonomous agentic research mode where the LLM decides what to search, which spec

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9679 --> 9950
    line [9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892, 9895, 9901, 9924, 9928]
```

2026-12-02 9,701 → 2027-01-01 9,928（+227）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c5b6f78088ad` · [字段定义](../../DATASET.md)*
