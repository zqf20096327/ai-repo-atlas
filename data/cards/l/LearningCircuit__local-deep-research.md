# LearningCircuit/local-deep-research

⭐ 9,693 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 研究助手：多引擎搜索并生成带引用的报告**

一个可本地部署的 AI 研究助手（LDR）：接收复杂问题后自动执行多轮检索（网页、arXiv、PubMed、Semantic Scholar、本地文档），综合为带引用的研究报告。提供 LangGraph agent 策略与快速 pipeline 两种研究模式，支持将检索到的来源下载进加密资料库做索引与检索。数据按用户隔离存于 SQLCipher/AES-256 加密数据库，API key 也加密存放。支持 Docker、Docker Compose 与 pip 三种安装方式；需要 AVX 能力 CPU（2011 年后 x86-64），ARM64 完整支持，Windows PDF 导出需 Pango。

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

- 多 LLM + 10+ 搜索引擎的 agentic 深度研究，输出带引用报告
- 每用户独立的 SQLCipher AES-256 加密数据库，密码不落盘
- egress 范围控制（Adaptive/Public/Private/Strict/Unprotected）限制流量去向
- 研究来源可下载进加密资料库，建立可检索的个人知识库

## 适用场景

- 本地隐私环境下做文献与网页的深度研究
- 将论文与文档沉淀为可检索的私人知识库
- 自托管服务器上搭建多用户研究助手

## 场景标签

`RAG` `科研工具` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L28: **AI-powered research assistant for deep, agentic research**
> L30: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L88: You ask a complex question. Local Deep Research (LDR):

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 9373 --> 9722
    line [9429, 9434, 9441, 9451, 9456, 9473, 9402, 9535, 9560, 9567, 9578, 9582, 9584, 9593, 9599, 9605, 9613, 9616, 9619, 9639, 9651, 9669, 9681, 9686, 9693]
```

2026-10-28 9,429 → 2026-11-30 9,693（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3730048d2fb5` · [字段定义](../../DATASET.md)*
