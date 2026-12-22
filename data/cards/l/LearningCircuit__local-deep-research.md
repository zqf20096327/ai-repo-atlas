# LearningCircuit/local-deep-research

⭐ 9,858 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，生成带引文的研究报告**

本地深度研究助手：接收复杂问题后自动执行多轮检索（网络、arXiv、PubMed、Semantic Scholar、本地文档），由 LLM 综合为带引文的研究报告。支持 LangGraph agent 策略与多种流水线策略，可将检索来源下载进 SQLCipher AES-256 加密的个人库并建立可检索索引。提供 Docker、Docker Compose 与 pip 三种安装方式，Web UI 运行在 localhost:5000；数据按用户隔离加密存储，并提供 egress scope 控制（Adaptive/Public/Private/Strict）限制检索与推理流量走向。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地推理（如 Ollama）+ 多搜索引擎检索，生成带引文的研究报告
- SQLCipher AES-256 每用户隔离加密数据库，密码不落盘
- 研究来源自动下载入个人知识库并索引，可与实时网络联合检索
- egress scope 分级控制（Adaptive/Public only/Private only/Strict/Unprotected）

## 适用场景

- 在本地硬件上做隐私优先的深度资料调研
- 把 arXiv/PubMed 论文与私人文档建成可检索知识库
- 需要带引文的研究报告以核验来源的场景

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9596 --> 9881
    line [9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858]
```

2026-11-23 9,619 → 2026-12-22 9,858（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0a00898fd66e` · [字段定义](../../DATASET.md)*
