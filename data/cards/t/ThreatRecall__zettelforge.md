# ThreatRecall/zettelforge

⭐ 74 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ThreatRecall/zettelforge) · [官网](https://docs.threatrecall.ai/) · 组织维护

**给 CTI 分析师与 Agent 提供本地带出处的威胁情报记忆库**

面向网络威胁情报（CTI）工作流的本地记忆库：存储分析师笔记与报告，自动抽取 CVE、威胁组织、IOC、ATT&CK 技术等 24 类实体，构建 STIX 知识图谱，解析组织别名，并通过 SQLite FTS5 BM25 + fastembed 向量 + 图遍历的三路混合检索返回带字符级引用的结果。支持 TLP 2.0 分级管控与合成出口拦截、决策日志重放、可选 Neo4j 路径查询。以 Python 包提供，含 MCP server 与 Web 仪表盘；默认本地 Ollama，无 API key 即可用，模型预载后可完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取 24 类实体并保留 STIX 2.1 类型，支持 defanged IOC 还原
- 三路混合检索（BM25/向量/图遍历）与分层记忆衰减、交叉编码器重排
- TLP 2.0 fail-closed 出口管控，限制敏感笔记发送到云端 LLM
- 决策记忆日志：记录裁决与证据版本，可经受限 MCP 客户端重放

## 适用场景

- 按别名查找威胁组织并追溯到原始报告证据
- 为 LangChain 或 Claude Code 类 Agent 提供共享的本地情报记忆
- 复核分析师此前的裁决在当时掌握了哪些证据
- 在气隙环境中离线检索与合成威胁情报内容

## 场景标签

`知识图谱` `RAG` `网络安全` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Store analyst notes and reports, look up an actor by alias, and trace an answer back to the evidence behind it. Pyth
> L118: **Entity Extraction & IOC Refanging** -- Automatically identifies 24 entity types across regex (18 CTI/IOC types) 
> L138: **In-process by architecture** -- fastembed (ONNX) for embeddings, llama-cpp-python or onnxruntime-genai for optio

## 星数曲线

```mermaid
xychart-beta
    title "ThreatRecall/zettelforge 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 66 --> 75
    line [68, 67, 68, 69, 70, 71, 72, 73, 74]
```

2026-11-19 68 → 2026-12-18 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `708cbfed8820` · [字段定义](../../DATASET.md)*
