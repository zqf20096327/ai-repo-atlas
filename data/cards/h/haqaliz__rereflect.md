# haqaliz/rereflect

⭐ 11 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/haqaliz/rereflect) · [官网](https://rereflect-landing-web.vercel.app) · 个人维护

**自托管的客户反馈分析平台，产出情感与流失风险**

以 FastAPI + Next.js + Celery 构建的自托管反馈智能平台：从 CSV、邮件、webhook、Slack、Intercom、Zendesk 采集客户反馈，同步 Jira/Linear/Asana，用 NLP（默认 VADER + 关键词，可配 BERTopic/scikit-learn）或 BYOK 的 LLM 分类情感、提取痛点与功能请求、标注流失风险，并提供多租户看板、Kanban 工作流、RBAC、趋势分析与客户 360 视图。无 API key 时全流程本地零成本运行；MIT 单一许可，声明无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 OpenAI/Anthropic/Google，或经 Ollama/OpenAI 兼容端点全离线运行
- 默认 VADER + 关键词本地管道，无 API key 零成本可用
- 逐条流失风险评分、Playbook 与客户邮件触达（Resend BYO-key）
- 多租户 + RBAC，支持 HubSpot/Salesforce CRM 富化与健康分回写

## 适用场景

- 把散落在邮件、Slack、客服工单里的客户反馈集中归类并发现痛点
- 对客户逐条打流失风险分并自动触发挽留邮件
- 团队通过看板和自动分派规则流转处理反馈
- 自托管环境下对客户反馈做趋势分析和报表导出

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Turn raw customer feedback into sentiment, pain points, feature requests and churn risk — on your own infrastructur
> L29: (optionally) an LLM to classify sentiment, surface pain points and feature requests,
> L46: |🧠 **AI feedback analysis**|Sentiment, pain points, feature requests, urgency and topic clustering — local (VADER d

## 星数曲线

```mermaid
xychart-beta
    title "haqaliz/rereflect 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-17 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1bdf41426d76` · [字段定义](../../DATASET.md)*
