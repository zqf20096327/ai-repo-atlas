# LearningCircuit/local-deep-research

⭐ 9,895 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LearningCircuit/local-deep-research) · 组织维护

**本地运行的 AI 深度研究助手，生成带引用的研究报告**

本地优先的研究助手：接收复杂问题后自动多轮检索网络、学术论文（arXiv、PubMed 等 10+ 引擎）与用户私有文档，综合生成带引用的报告，并可把检索到的来源下载进加密知识库做索引与再次检索。支持任意本地或云端 LLM（llama.cpp、Ollama 及 OpenAI 兼容端点）。安全机制包括 SQLCipher AES-256 每用户加密数据库、Docker 加固配置与 egress scope 出口控制。提供 Docker、Docker Compose 与 pip 三种安装方式；README 自报 SimpleQA 约 95%（RTX 3090 + Qwen3.6-27B）。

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

- 多 LLM 多搜索引擎的 agentic 研究流程，报告带引用
- 检索来源可下载进 SQLCipher 加密知识库并建立索引
- egress scope 出口控制：Adaptive/Public/Private/Strict/Unprotected 五档
- 每用户独立 AES-256 加密数据库，密码不存储

## 适用场景

- 隐私优先地在本地跑深度研究并生成带引用报告
- 把 arXiv/PubMed 论文积累成个人可检索知识库
- 在私有文档与公开网络上联合提问研究

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24: **AI-powered research assistant for deep, agentic research**
> L26: *Performs deep, agentic research using multiple LLMs and search engines with proper citations*
> L84: You ask a complex question. Local Deep Research (LDR):

## 星数曲线

```mermaid
xychart-beta
    title "LearningCircuit/local-deep-research 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9660 --> 9916
    line [9681, 9686, 9693, 9701, 9714, 9727, 9733, 9737, 9754, 9760, 9768, 9776, 9779, 9783, 9793, 9797, 9803, 9812, 9827, 9833, 9846, 9858, 9866, 9873, 9885, 9892, 9895]
```

2026-11-28 9,681 → 2026-12-27 9,895（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `076ea6975521` · [字段定义](../../DATASET.md)*
