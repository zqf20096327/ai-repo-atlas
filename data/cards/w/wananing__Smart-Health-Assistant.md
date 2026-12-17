# wananing/Smart-Health-Assistant

⭐ 56 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wananing/Smart-Health-Assistant) · [官网](https://wananing.github.io/Smart-Health-Assistant/) · 个人维护 · 中文 README

**面向健康问诊场景的开源多智能体语音助手全栈实现**

基于 LangGraph + FastAPI + React 的医疗/医保多智能体对话系统参考实现，含预问诊子图（急症规则闸门、interrupt() 追问）、专科间 Command 转接、服务端会话持久化，以及流式 ASR→LangGraph→流式 TTS 的级联实时语音问诊（开放麦、可打断、出声前安全检查）。支持 BM25+向量混合检索 RAG、拍照看报告/问药的多模态识别、技能插件系统与 OpenTelemetry/DeepEval 评估。语音已实测火山引擎，真机回声消除尚未验证。MIT 协议。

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

- 级联架构实时语音问诊：流式 ASR + LangGraph + 流式 TTS，每句出声前过急症规则与安全检查
- 预问诊子图：代码级急症闸门、interrupt() 追问恢复、专科间同轮 Command 转接
- RAG 混合检索（BM25+密集向量+RRF），嵌入模型与向量库均可插拔
- 6 项内置技能零配置自发现（SKILL.md + skill.py）

## 适用场景

- 搭建带分诊建议和急症拦截的健康问诊对话系统
- 开发可打断的实时语音 Agent 并复用同一套图与评测
- 参考多智能体路由、Agent 转接与流式卡片 UI 的全栈工程实践

## 场景标签

`语音 Agent` `多智能体` `RAG` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L19: 基于 **LangGraph + FastAPI + React** 的完整 AI 多智能体全栈参考实现。不只是一个聊天机器人，而是深度融合了**流式工具调用**、**结构化 UI 卡片**与**实时语音通话**的智能分发引擎。
> L62: **实现上是级联架构**（流式 ASR → LangGraph → 流式 TTS）加打断仲裁，而不是端到端的全双工语音大模型。这是为医疗场景做的取舍：端到端模型边想边说，出声前没有完整文本可以检查；级联架构让**每一句话在出声前都

## 星数曲线

```mermaid
xychart-beta
    title "wananing/Smart-Health-Assistant 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 43 --> 57
    line [44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 56, 56]
```

2026-11-18 44 → 2026-12-17 56（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `48e00c50b3a5` · [字段定义](../../DATASET.md)*
