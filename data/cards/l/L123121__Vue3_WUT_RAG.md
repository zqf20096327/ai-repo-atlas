# L123121/Vue3_WUT_RAG

⭐ 60 · JavaScript · 推送 2026-12-18 · [GitHub](https://github.com/L123121/Vue3_WUT_RAG) · 个人维护 · 中文 README

**面向武理工校园场景的 RAG+Agent 全栈 AI 助手**

基于 Vue 3 + Pinia + Express + Qdrant + SQLite/MySQL 的全栈校园 AI 助手。后端通过意图路由在普通对话、RAG 知识库检索与 Agent 巈具调用三种模式间自动切换，以 SSE 流式返回回答、来源引用与执行轨迹。Embedding 与 Reranker 使用本地 ONNX BGE 模型，除生成环节外 RAG 链路零模型 API 调用。内置检索评测、RAGAS 与 LLM-as-judge 评测体系，支持 Docker Compose 部署；知识库中 14 份文档为演示用模拟数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JEV 决策模型双引擎路由，shadow/canary/enforce 三档模式
- 本地 ONNX BGE 模型做 Embedding 与重排，混合检索+语义缓存+增量重索引
- 评测体系含检索评测、RAGAS、LLM-as-judge 与路由评测，坏例可回流回归
- 支持文件对话与 OCR（图片/PDF/DOCX/PPTX）、Web Speech 语音交互与 StepFun TTS

## 适用场景

- 为校园场景搭建带来源引用的知识库问答
- 让用户用自然语言提问并自动路由到检索或工具调用
- 对 RAG 链路做检索与生成质量的持续评测

## 场景标签

`AI 助手` `文档问答` `RAG` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L5: 武理小精灵是面向武汉理工大学校园场景的 AI 助手。当前版本以 **Vue 3 + Pinia + Express + Qdrant** 为核心，通过统一会话编排层自动选择普通对话、RAG 检索或 Agent 工具调用，并以 SSE
> L18: - **RAG 知识库**：支持文档上传、批量录入、两级分类、统计、重索引、来源引用和反馈。
> L20: - **Agent 工具调用**：内置知识库检索 `search_knowledge_base` 与受控工件读取 `read_tool_artifact`；大结果可按需读取。


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cc8bb21a0b8` · [字段定义](../../DATASET.md)*
