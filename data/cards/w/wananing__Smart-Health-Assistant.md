# wananing/Smart-Health-Assistant

⭐ 56 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wananing/Smart-Health-Assistant) · [官网](https://wananing.github.io/Smart-Health-Assistant/) · 个人维护 · 中文 README

**面向健康场景的多智能体问诊助手，支持实时语音与RAG**

基于 LangGraph + FastAPI + React 的全栈 AI 健康助手参考实现，面向需要构建医疗/医保对话系统的开发者。核心机制包括：全局 Router 智能体做意图分类并调度到预问诊、医保、健康问答、药管家等专科智能体，专科间通过 Command 同轮转接；预问诊子图内置代码级急症闸门、interrupt() 追问与恢复；实时语音采用流式 ASR → LangGraph → 流式 TTS 级联架构，支持开放麦打断、出声前安全检查与复述确认；RAG 用 BM25 + 密集向量混合检索，嵌入模型与向量库可插拔。语音目前仅覆盖 AI 诊室，真机回声消除尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 多智能体路由与 swarm 式同轮转接（Checkpointer + thread_id 服务端会话）
- 实时语音问诊：开放麦、可打断（barge-in），流式 ASR/TTS 级联架构，出声前急症规则检查
- RAG 混合检索（BM25 + 密集向量 + RRF），嵌入模型与 Chroma/FAISS/Qdrant/pgvector 可插拔
- OpenTelemetry/OpenInference 链路追踪（Jaeger）与 DeepEval 回归评估

## 适用场景

- 搭建带多轮预问诊和分诊建议卡片的健康问诊系统
- 实现可打断的通话式语音问诊界面
- 为医保余额、消费明细查询配置卡片式智能体
- 接入 RAG 知识库回答疾病、医保政策与用药问题

## 场景标签

`多智能体` `语音 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: > 🚀 **开源版 医疗/医保 多智能体对话系统 + 实时语音 Agent** —— 对标国内头部平台（如蚂蚁阿福、支付宝健康管家等）的 AI 健康助手落地架构。
> L19: 基于 **LangGraph + FastAPI + React** 的完整 AI 多智能体全栈参考实现。不只是一个聊天机器人，而是深度融合了**流式工具调用**、**结构化 UI 卡片**与**实时语音通话**的智能分发引擎。
> L114: - **🧠 多智能体路由 (Multi-Agent Routing)**:

## 星数曲线

```mermaid
xychart-beta
    title "wananing/Smart-Health-Assistant 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 43 --> 57
    line [44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 56, 56]
```

2026-11-19 44 → 2026-12-18 56（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5793bc31649d` · [字段定义](../../DATASET.md)*
