# LearningCircuit/local-deep-research

⭐ 9,885 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手：多引擎检索并生成带引用的报告**

以 Web UI 形式运行的 AI 研究助手：接收复杂问题后自动跨网页、学术论文（arXiv、PubMed 等）与用户自有文档检索，综合生成带引用的研究报告，支持 LangGraph agentic 研究策略与快速流水线模式。研究来源可下载进本地加密库，经索引与嵌入后可检索。数据按用户隔离存于 SQLCipher AES-256 加密数据库，密码不落盘。提供 Docker、Docker Compose 与 pip 三种安装方式；需 AVX 能力的 x86-64 CPU 或 ARM64，Windows PDF 导出需 Pango。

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

- 多 LLM 与 10+ 搜索引擎（arXiv、PubMed、私有文档）配合生成带引用报告
- 本地 SQLCipher AES-256 加密库，每用户隔离数据库、密码不存储
- LangGraph agentic 研究策略自适应切换搜索引擎
- Egress 范围控制（Adaptive/Public/Private/Strict/Unprotected）与 SSRF 防护

## 适用场景

- 在本地硬件上隐私化地做深度文献/网络调研
- 把检索到的论文与网页沉淀为可检索的个人知识库
- 用自有文档与实时网络联合回答复杂问题

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas
> L149: |**Private only**|local sources only (collections, library, local document stores such as Paperless)|**forced loca

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9616 --> 9896
    line [9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873]
```

2026-11-25 9,639 → 2026-12-24 9,873（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `21098c0ebe33` · [字段定义](../../DATASET.md)*
