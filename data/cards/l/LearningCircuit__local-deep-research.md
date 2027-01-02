# LearningCircuit/local-deep-research

⭐ 9,931 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 研究助手：多引擎检索生成带引用的研究报告**

面向需要本地化研究流程的用户（隐私敏感、自托管场景），基于多个 LLM 与搜索引擎执行代理式深度研究，将网页、学术论文与私有文档综合为带引用的报告。支持 llama.cpp、Ollama 及 OpenAI 兼容端点，接入 10+ 搜索引擎（arXiv、PubMed 等），并提供本地知识库：下载的文献被索引、嵌入并可检索。数据存于 SQLCipher AES-256 加密数据库，按用户隔离；提供 egress 范围控制（Adaptive/Public/Private/Strict/Unprotected 模式）限制流量去向。Docker 或 pip 安装，CPU 需支持 AVX。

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

- LangGraph 代理策略自主选择搜索引擎并综合来源
- 加密本地知识库：文献下载、索引、嵌入与检索
- 五档 egress 范围控制与 socket 级防护
- 单卡 RTX 3090 本地模型报告 SimpleQA ~95%（n=500）

## 适用场景

- 本地隐私环境下做带引用的深度研究报告
- 自建可检索的个人文献知识库
- 家庭服务器/局域网部署多用户研究服务

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L34: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9693 --> 9949
    line [9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892, 9895, 9901, 9924, 9928, 9928]
```

2026-12-03 9,714 → 2027-01-02 9,928（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `32c39adfcc9b` · [字段定义](../../DATASET.md)*
