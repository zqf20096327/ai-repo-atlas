# ThreatRecall/zettelforge

⭐ 73 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ThreatRecall/zettelforge) · [官网](https://docs.threatrecall.ai/) · 组织维护

**给 CTI 分析师提供本地可溯源威胁情报记忆库**

面向网络威胁情报分析的本地记忆库：存储分析师笔记与报告，提取 CVE、威胁组织、IOC、ATT&CK 技术等 24 类实体，构建 STIX 知识图谱并支持威胁组织别名解析。检索采用向量、图谱遍历、BM25 三路混合，合成回答附带字符级引用出处；通过 MCP server 供 Claude Code、LangChain 等 agent 共享访问。默认使用本地 Ollama 与 fastembed 嵌入，无需 API key，模型预载后可完全离线运行。内置 TLP 2.0 分级管控、提示注入防护与 OCSF 审计日志；企业扩展提供简报、时间线与关系图功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 类实体提取（正则 18 类 + LLM NER 6 类）与 IOC 去混淆（refang）
- 向量 + BFS 图谱 + BM25 三路混合检索，含分层衰减与重排
- TLP 2.0 fail-closed 出口管控，阻止高敏笔记发送至云端 LLM
- 决策记忆日志可回放分析结论所依据的证据版本

## 适用场景

- 通过别名跨报告查找同一威胁组织的出处
- 核查 AI 合成回答引用的原始报告片段
- 回放历史分析决策在当时可见的证据
- 为安全 agent 提供离线可溯源的共享记忆

## 场景标签

`知识库管理` `知识图谱` `RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L3: **Local, source-linked memory for cyber threat intelligence.**
> L153: **In-process by architecture** -- fastembed (ONNX) for embeddings, llama-cpp-python or onnxruntime-genai for optio
> L7: ZettelForge extracts CVEs, actors, indicators and ATT&CK techniques, indexes text and embeddings, and keeps a graph 

## 星数曲线

```mermaid
xychart-beta
    title "ThreatRecall/zettelforge 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 66 --> 75
    line [67, 68, 69, 70, 71, 72, 73, 74, 73, 73]
```

2026-11-23 67 → 2026-12-22 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `05c1be7dd085` · [字段定义](../../DATASET.md)*
