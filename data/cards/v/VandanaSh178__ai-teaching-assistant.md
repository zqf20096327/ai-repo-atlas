# VandanaSh178/ai-teaching-assistant

⭐ 10 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/VandanaSh178/ai-teaching-assistant) · 个人维护

**面向学生/教师的 PDF 问答助手：带引用来源的 RAG 知识问答**

基于 FastAPI + React 的文档问答系统：上传 PDF 后后台完成文本抽取、重叠分块、sentence-transformers 嵌入与 FAISS 向量索引，提问时跨可访问文档检索并全局重排，以"仅依据上下文回答"约束调用 LLM，返回带文件名/页码/片段/相似度分数的引用答案。支持 JWT 注册登录、文档级访问控制与共享标记、会话历史持久化；无 LLM key 时降级为直接返回检索摘录。数据库经 DATABASE_URL 可切换 SQLite/Postgres/MySQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 抽取→分块→嵌入→FAISS 检索→带引用答案的完整 RAG 流水线
- 答案附带 sources 数组（文件名、页码、片段、相似度）可追溯
- JWT 认证与文档级访问控制（owner_id + is_shared）
- LLM 不可用时降级返回最相关检索摘录（fallback_used 标记）

## 适用场景

- 上传课程讲义或手册后用自然语言提问并核对引用页码
- 按文档范围限定提问，跨多份共享资料检索
- 本地开发时用 SQLite，生产环境切 Postgres/MySQL

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: PDF → text extraction → chunking → embeddings → FAISS vector search → LLM → cited answer
> L51:  - Sends the retrieved chunks + question to the LLM with a strict

## 星数曲线

```mermaid
xychart-beta
    title "VandanaSh178/ai-teaching-assistant 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b54a62133da3` · [字段定义](../../DATASET.md)*
