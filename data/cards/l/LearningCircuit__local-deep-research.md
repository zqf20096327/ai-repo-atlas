# LearningCircuit/local-deep-research

⭐ 9,733 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手：多 LLM+多搜索引擎生成带引用报告**

以 Web UI 运行的研究助手：用户提出复杂问题后，系统自动检索网络、学术论文与本地文档，综合生成带引用的研究报告；提供 LangGraph Agent 策略，由 LLM 自主决定检索路径与引擎切换。检索到的来源可下载至 SQLCipher 加密的个人资料库，索引嵌入后可与实时网络联合查询。安装支持 Docker、Docker Compose 与 pip，跨 Windows/macOS/Linux，API 密钥与数据按用户隔离加密存储，并提供 egress 范围控制限制流量去向。依赖外部 Ollama 或 OpenAI 兼容端点与 SearXNG。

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

- 多 LLM 与 10+ 搜索引擎（arXiv、PubMed、私有文档）自动研究并生成带引用报告
- SQLCipher AES-256 每用户加密数据库，密码不落盘
- egress 范围控制（Adaptive/Public/Private/Strict/Unprotected）与 SSRF 检查
- LangGraph Agent 策略自主选择搜索引擎与综合时机

## 适用场景

- 在本地硬件上做隐私优先的深度文献与网络调研
- 把检索到的论文和网页沉淀为可搜索的个人知识库
- 自托管环境下限制 AI 研究流量的出站范围

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L25: **AI-powered research assistant for deep, agentic research**
> L37: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas
> L88: - Synthesizes everything into a report with proper citations

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 9369 --> 9766
    line [9473, 9402, 9535, 9560, 9567, 9578, 9582, 9584, 9593, 9599, 9605, 9613, 9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733]
```

2026-11-02 9,473 → 2026-12-05 9,733（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1eedeb5b08f0` · [字段定义](../../DATASET.md)*
