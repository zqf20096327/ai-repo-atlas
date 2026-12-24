# huabeitech/agent-desk

⭐ 335 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huabeitech/agent-desk) · [官网](https://agent-desk.huabei.pro) · 组织维护 · 中文 README

**面向客服团队的开源 AI 智能客服/工单系统**

以 Go + Next.js 构建的自托管 AI 客服系统：AI Agent 基于知识库优先回复（RAG 检索 + Answerability Gate 判定是否足以作答，否则转人工），内置人工接管工作台、会话转工单流程、团队排班与自动分配、知识库文档分块与向量检索质量管理，并提供可嵌入网站的 SDK。支持 SQLite/MySQL 与 Qdrant，模型接入采用 OpenAI 兼容配置，支持 Skills 与 MCP 扩展。Docker Compose 一键部署，本地开发需 Go 1.26+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG + Answerability Gate：检索知识不足时回退并推荐人工
- AI 优先回复、人工接管、转工单的完整支持闭环
- 知识库 FAQ/文档/分块/向量检索与检索质量分析
- Skills、MCP 调试与 OpenAI 兼容模型接入的扩展机制

## 适用场景

- 网站在线客服与 SaaS 产品支持
- AI + 人工混合的客服团队协作
- 企业内部服务台与售后/投诉处理
- 知识库问答为主、需人工兜底的客服场景

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: An open-source AI Agent customer support system with knowledge-based answers, human handoff, ticket workflows, and s
> L53: - **Knowledge-base RAG**: Knowledge bases, documents, FAQs, chunking, vector retrieval, retrieval logs, and quality
> L167: - AI: OpenAI-compatible LLM / Embedding + RAG + Skills + MCP

## 星数曲线

```mermaid
xychart-beta
    title "huabeitech/agent-desk 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 309 --> 334
    line [311, 313, 314, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 327, 328, 330, 331, 332]
```

2026-11-25 311 → 2026-12-24 332（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `615ebdd5be47` · [字段定义](../../DATASET.md)*
