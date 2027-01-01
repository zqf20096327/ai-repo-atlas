# shrinivask007/IT-Support-Agentic-RAG-ChatBot

⭐ 11 · JavaScript · 推送 2026-12-28 · [GitHub](https://github.com/shrinivask007/IT-Support-Agentic-RAG-ChatBot) · 个人维护

**面向企业内部 IT 支持的 RAG 问答助手，答案附引文与执行轨迹**

基于 LangGraph 编排的 IT 内部支持问答应用：后端 FastAPI，前端 React/Vite。检索分两路——PDF/DOCX/TXT 文档经切片与 HuggingFace 嵌入写入 Pinecone serverless 索引，另可按查询开关调用 Tavily 实时网页结果。检索前用正则对邮箱、电话、SSN 等做 PII 脱敏；生成阶段经 LiteLLM 调用，主模型失败时自动降级到备选模型，并带 1 小时内存缓存。答案在 UI 中渲染编号引文（含 KB/WB 来源匹配分数），每个节点输出轨迹卡片。文档可拖拽上传或 CLI 批量摄取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 多节点工作流，条件路由与按 thread_id 的会话状态
- 内部 Pinecone 知识库 + Tavily 实时网络搜索的两阶段检索
- 检索前正则 PII 脱敏（邮箱/电话/SSN/信用卡/Aadhaar/PAN）
- LiteLLM 模型降级链与 1 小时本地缓存，答案附编号引文与轨迹

## 适用场景

- 为内部 IT/HR 政策文档搭建带引文的问答机器人
- 回答时按需补充实时网络搜索结果
- 需要在对话中隐藏用户 PII 的企业场景
- 查看每次回答的检索与模型调用轨迹以排查问题

## 场景标签

`RAG` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: An agentic **Retrieval-Augmented Generation (RAG)** assistant for internal IT support. It combines an internal knowl
> L25: - **Agentic LangGraph pipeline** — deterministic multi-node workflow with conditional routing, compiled with an in-
> L30: - **Grounded synthesis with LLM fallback chain** — LiteLLM tries the primary model (Gemini) and automatically falls

## 星数曲线

```mermaid
xychart-beta
    title "shrinivask007/IT-Support-Agentic-RAG-ChatBot 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 12
    line [5, 10, 11, 11]
```

2026-12-27 5 → 2027-01-01 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e3f50ac16ad2` · [字段定义](../../DATASET.md)*
