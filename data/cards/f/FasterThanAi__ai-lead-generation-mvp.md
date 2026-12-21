# FasterThanAi/ai-lead-generation-mvp

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/FasterThanAi/ai-lead-generation-mvp) · [官网](https://ai-lead-generation-mvp.vercel.app) · 组织维护

**面向销售/营销团队的 AI 线索开发与冷邮件外联 MVP**

一个 AI 驱动的线索开发与冷邮件外联应用：支持活动创建、线索 CSV 上传、公开邮箱提取、AI 线索评分、Gemini 生成邮件草稿、Gmail OAuth 发送、AI 回复分类与跟进草稿。公司知识库结合关键词与语义 RAG（pgvector）为 AI 内容提供上下文。采用 React/Vite 前端 + FastAPI 后端，部署于 Vercel/Render/Supabase。所有外发邮件须经人工批准，无自动发送。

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

- AI 线索评分：输出优先级、外联角度、痛点与 CTA 建议
- Gemini 生成冷邮件/回复/跟进草稿，人工审批后经 Gmail OAuth 发送
- 公司知识库支持关键词、语义与混合三种 RAG 检索（pgvector）
- Lead Agent 通过 n8n 工作流调用 Google Maps/Apify 自动收集线索

## 适用场景

- 为我的销售活动批量收集、清洗并评分潜在客户线索
- 用公司知识库生成更贴合产品的冷邮件草稿
- 对客户回复做 AI 意向分类并起草跟进邮件
- 从粗略业务想法生成完整的外联活动策略

## 场景标签

`RAG` `AI 写作` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: This is an AI-powered lead generation and cold email outreach MVP. It supports campaign creation, lead upload, publ
> L44: - Hybrid semantic and keyword RAG for company-specific AI context
> L102: 6. Gemini can research leads, score them, and explain priority, fit, outreach angle, pain point, and CTA.

## 星数曲线

```mermaid
xychart-beta
    title "FasterThanAi/ai-lead-generation-mvp 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-13 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `46bd26ee8cb2` · [字段定义](../../DATASET.md)*
