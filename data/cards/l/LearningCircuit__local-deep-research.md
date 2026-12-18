# LearningCircuit/local-deep-research

⭐ 9,812 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的深度研究助手：多 LLM 多搜索引擎聚合出带引用的报告**

AI 研究助手：接收复杂问题后自动检索网页、学术论文（arXiv、PubMed、Semantic Scholar）与用户私有文档，综合生成带引用的研究报告。支持本地与云端 LLM，提供 LangGraph 自主 agent 研究策略与快速 pipeline 模式；可把检索到的来源下载进加密资料库，索引后与实时网络联合提问。数据经 SQLCipher AES-256 按用户隔离加密，内置 egress 范围控制。提供 Docker Compose 与 pip 安装，pip 路径需自行配置 Ollama 与 SearXNG。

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

- 多策略研究模式：快速 pipeline 与 LangGraph 自主 agent 策略
- 本地与云端 LLM 皆可接入，检索 arXiv/PubMed 等学术源与私有文档
- 每用户独立 SQLCipher AES-256 加密数据库，密码不存储
- egress 范围控制（Adaptive/Public/Private/Strict/Unprotected）限制流量去向

## 适用场景

- 在本地硬件上做隐私优先的深度文献与网络调研
- 把历次研究来源沉淀为可检索的加密个人知识库
- 接入自建 Ollama/OpenAI 兼容端点执行聚合问答

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9585 --> 9832
    line [9605, 9613, 9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812]
```

2026-11-19 9,605 → 2026-12-18 9,812（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `7ac5b96bb5e3` · [字段定义](../../DATASET.md)*
