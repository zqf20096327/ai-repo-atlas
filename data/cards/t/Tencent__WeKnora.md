# Tencent/WeKnora

⭐ 40,033 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tencent/WeKnora) · [官网](https://weknora.weixin.qq.com) · 组织维护 · 中文 README

**企业文档知识平台：RAG 问答、Agent 多步任务与自维护 Wiki**

腾讯开源的 LLM 知识框架，将文档接入为可查询的知识库，提供三种工作在同一知识库上的模式：带混合检索、多模态解析与引用溯源的 RAG 问答，支持多步推理、技能沙箱、MCP 工具与长期记忆的 Agent，以及生成带知识图谱的 Wiki。支持飞书、Confluence、Notion 等 10 余种数据源同步与 IM 渠道接入，内置 31 家模型厂商目录，LLM、向量库与存储后端均可替换，支持多工作区 RBAC 与 Langfuse 追踪。部署方式含 Docker Compose、Kubernetes、Lite 单二进制与桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 38,254 位贡献者
- 涨星:近 1 天 **+175**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- RAG 问答提供混合检索、多模态解析与引用溯源
- Agent 支持多步推理、Docker/E2B/Cube 沙箱、MCP 工具与跨会话长期记忆
- 31 家内置模型厂商，LLM/向量库/存储后端可替换
- 多工作区 RBAC、任务队列治理与 Langfuse 追踪

## 适用场景

- 把团队 PDF/Word/飞书文档变成可引用出处的问答知识库
- 让 Agent 结合知识库与工具执行多步任务
- 把文档整理成带知识图谱、可回滚的团队 Wiki
- 在私有环境部署并保持数据不出内网

## 场景标签

`RAG` `聊天机器人` `Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L32: WeKnora is an open-source, LLM-powered knowledge framework for enterprise document understanding, semantic retrieva
> L40:  01 RAG: answers you can check, with hybrid search, multimodal parsing and citations. 02 Agent: tasks done with kno
> L49: - **Models**: 31 built-in vendors with a generated model catalog, including OpenAI, DeepSeek, Qwen (Alibaba Cloud),

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/WeKnora 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38117 --> 40207
    line [38291, 38370, 38417, 38445, 38526, 38665, 38769, 38860, 38917, 38968, 39076, 39225, 39313, 39381, 39405, 39444, 39515, 39545, 39638, 39686, 39708, 39724, 39790, 39843, 39909, 39988, 40033]
```

2026-11-27 38,291 → 2026-12-26 40,033（+1,742）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b11b8a64aa9c` · [字段定义](../../DATASET.md)*
