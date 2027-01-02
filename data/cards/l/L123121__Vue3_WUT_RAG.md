# L123121/Vue3_WUT_RAG

⭐ 63 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/L123121/Vue3_WUT_RAG) · 个人维护 · 中文 README

**面向武理工校园场景的全栈 RAG 对话助手**

Vue 3 + Pinia + Express + Qdrant + MySQL 构建的校园 AI 助手：后端会话编排层按规则与 JEV 结构化决策模型（shadow/canary/enforce 三档）在普通对话、RAG 检索与 Agent 工具调用间自动分流，SSE 流式返回回答、来源引用与执行轨迹。Embedding 与重排使用本地 ONNX BGE 模型，除生成环节外不调用模型 API；知识图谱经三态闸门接入 RAG 主链路。内置校园百科、文件 OCR、Web Speech 语音交互，以及检索评测、RAGAS、LLM-as-judge 评测与坏例回流闭环。需要 Node.js 20、Docker、MySQL/Qdrant 与 OpenAI-compatible 模型 Key。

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

- JEV 决策模型三档灰度路由，自动在 chat/graph/rag/agent 间分流
- 本地 ONNX BGE 向量与重排，除生成外零模型 API 调用
- 受控 Schema 知识图谱与 KG_RAG_GATE 闸门接入检索主链路
- RAGAS/LLM-as-judge 评测与点踩坏例回流回归评测

## 适用场景

- 部署一个带来源引用的校园知识库问答助手
- 对 RAG 检索与生成质量做可复现的回归评测
- 需要 OCR、语音交互的多模态文件对话场景

## 场景标签

`RAG` `文档问答` `AI 助手` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L5: 武理小精灵是面向武汉理工大学校园场景的 AI 助手。当前版本以 **Vue 3 + Pinia + Express + Qdrant** 为核心，通过统一会话编排层自动选择普通对话、RAG 检索或 Agent 工具调用，并以 SSE
> L16: - **自动意图路由**：后端自动决定进入 `chat`、`rag` 或 `agent`，前端无需手动切换 RAG。
> L57: 2. 只有明确命中校园/课程资料/文档检索规则时才进入检索；**未命中规则时默认走普通对话（chat）**，避免所有问题都触发知识库检索。JEV `enforce` 模式下优先判断 `graph`（可锚定词条/章节概念的导航，未命

## 星数曲线

```mermaid
xychart-beta
    title "L123121/Vue3_WUT_RAG 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 59 --> 64
    line [60, 61, 63, 63]
```

2026-12-19 60 → 2027-01-02 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `50b19a7ed47a` · [字段定义](../../DATASET.md)*
