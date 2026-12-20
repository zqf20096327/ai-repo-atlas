# LearningCircuit/local-deep-research

⭐ 9,833 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，带加密知识库**

以本地部署为主的深度研究助手：用户提出复杂问题后，系统自动调用多个 LLM 与搜索引擎（arXiv、PubMed、SearXNG 等）完成检索、多源综合并生成带引用的研究报告；支持 LangGraph Agent 自主策略。每次研究会话可将来源下载进 AES-256 加密的个人库，做索引、嵌入与跨库检索。提供 Docker、Docker Compose 与 pip 三种安装方式，含 egress 范围控制（Adaptive/Public/Private/Strict/Unprotected）与 SSRF 防护，Web UI 运行于 localhost:5000。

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

- 多 LLM + 10+ 搜索引擎（arXiv/PubMed/SearXNG 等）聚合研究与引用报告
- LangGraph Agent 策略：LLM 自主决定搜索哪些引擎与何时综合
- 每用户独立的 SQLCipher AES-256 加密数据库，API key 同库加密存储
- egress 范围控制（Private only 强制本地推理）与 SSRF/重定向防护

## 适用场景

- 隐私优先地在本地硬件上做深度文献与网络研究
- 把研究找到的论文/网页沉淀为可检索的个人知识库
- 自托管部署并向团队成员提供隔离的多用户研究服务

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L84: You ask a complex question. Local Deep Research (LDR):
> L91: **LangGraph Agent Strategy** — An autonomous agentic research mode where the LLM decides what to search, which spec

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9595 --> 9854
    line [9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833]
```

2026-11-21 9,616 → 2026-12-20 9,833（+217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e32ad3b73947` · [字段定义](../../DATASET.md)*
