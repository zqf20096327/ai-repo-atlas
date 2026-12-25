# L123121/Vue3_WUT_RAG

⭐ 61 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/L123121/Vue3_WUT_RAG) · 个人维护 · 中文 README

**面向武理工校园场景的自托管 RAG 问答 agent 全栈应用**

基于 Vue 3 + Pinia 前端与 Express 后端的全栈校园助手，通过意图路由在普通对话、RAG 检索与 Agent 工具调用三种模式间自动切换，SSE 流式返回回答、来源引用与执行轨迹。检索链路使用本地 ONNX BGE 模型做 embedding 与重排，Qdrant 作为唯一向量后端，支持文档上传、来源引用、RAGAS 评测与坏例回流。生成环节需配置 OpenAI-compatible 模型服务 Key；含 14 份演示用模拟语料，不来自官方渠道。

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

- chat/RAG/agent 三模式自动意图路由，SSE 流式返回内容、来源与执行轨迹
- 本地 ONNX BGE embedding 与重排，除生成外 RAG 链路零模型 API 调用
- Qdrant 混合检索、语义缓存与内容 hash 增量重索引
- 内置检索评测、RAGAS、LLM-as-judge 与点踩反馈回流闭环

## 适用场景

- 为校园知识库搭建带来源引用的问答系统
- 上传文档和扫描件后围绕文件内容对话
- 对 RAG 检索与生成质量做可复现的评测回归

## 场景标签

`RAG` `模型评测` `文档问答` · 领域:评测与运维

## 证据(README 行号)

> L5: 武理小精灵是面向武汉理工大学校园场景的 AI 助手。当前版本以 **Vue 3 + Pinia + Express + Qdrant** 为核心，通过统一会话编排层自动选择普通对话、RAG 检索或 Agent 工具调用，并以 SSE
> L16: - **自动意图路由**：后端自动决定进入 `chat`、`rag` 或 `agent`，前端无需手动切换 RAG。
> L18: - **RAG 知识库**：支持文档上传、批量录入、两级分类、统计、重索引、来源引用和反馈。

## 星数曲线

```mermaid
xychart-beta
    title "L123121/Vue3_WUT_RAG 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-19 60 → 2026-12-25 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `996c32b6787b` · [字段定义](../../DATASET.md)*
