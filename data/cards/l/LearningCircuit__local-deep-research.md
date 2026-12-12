# LearningCircuit/local-deep-research

⭐ 9,779 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，聚合多 LLM 与搜索引擎生成带引用报告**

Local Deep Research 是一个可本地运行的 AI 研究助手：接收复杂问题后自动执行多轮搜索（网页、学术论文、私有文档），综合为带引用的研究报告；提供 LangGraph Agent 策略，由 LLM 决定检索路径与引擎切换。支持 llama.cpp、Ollama 及 OpenAI 兼容端点等本地/云端 LLM，接入 arXiv、PubMed、SearXNG 等 10+ 搜索引擎。数据以 SQLCipher AES-256 加密，支持按用户隔离；提供 Docker 与 pip 安装方式，附 egress scope 控制（Public/Private/Strict）限制流量去向。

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

- 多 LLM 多搜索引擎的 agentic 研究流程，生成带引用报告
- LangGraph Agent 策略自适应选择 arXiv/PubMed/Semantic Scholar 等引擎
- SQLCipher AES-256 每用户加密数据库，密码不存储
- egress scope 控制（Adaptive/Public only/Private only/Strict）与 SSRF 防护

## 适用场景

- 本地隐私环境下做深度学术检索并生成综述报告
- 将下载的论文与网页沉淀为可检索的加密知识库
- 企业内网自托管，限制研究流量不得出公网

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L36: AI research assistant you control. Run locally for privacy, use any LLM and build your own searchable knowledge bas
> L84: You ask a complex question. Local Deep Research (LDR):
> L87: - Synthesizes everything into a report with proper citations

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9559 --> 9795
    line [9578, 9582, 9584, 9593, 9599, 9605, 9613, 9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776]
```

2026-11-13 9,578 → 2026-12-12 9,776（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `72414123c60b` · [字段定义](../../DATASET.md)*
