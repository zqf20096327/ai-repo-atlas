# LearningCircuit/local-deep-research

⭐ 9,924 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的深度研究助手：多 LLM+多搜索引擎生成带引用报告**

AI 研究助手，针对复杂问题自动在网页、学术论文（arXiv、PubMed 等 10+ 引擎）和用户自有文档间检索，综合为带引用的研究报告；提供 LangGraph 自主 agent 检索策略与快速 pipeline 模式。研究来源可下载进本地加密库，经索引与嵌入后可与实时网页联合提问。数据按用户隔离，SQLCipher AES-256 加密；提供 Docker、Docker Compose、pip 三种安装方式，支持 Linux/macOS/Windows，CPU 需 AVX 指令集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 LLM 与 10+ 搜索引擎（arXiv、PubMed、Semantic Scholar 等）自动检索并生成带引用报告
- LangGraph agent 策略自适应切换搜索引擎
- 本地加密知识库：来源下载、索引、嵌入、检索
- SQLCipher AES-256 按用户隔离加密，密钥由密码派生

## 适用场景

- 在本地硬件上做隐私优先的深度研究与报告生成
- 把 arXiv/PDF 等来源沉淀为个人可检索知识库
- 自建服务器（homeserver）上部署私有研究助手

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L87: - Synthesizes everything into a report with proper citations

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 9670 --> 9947
    line [9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892, 9895, 9901, 9924]
```

2026-12-01 9,693 → 2026-12-31 9,924（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d4ef5bcd1912` · [字段定义](../../DATASET.md)*
