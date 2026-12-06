# Nikhil-creat/talon

⭐ 4 · HTML · 推送 2026-11-29 · [GitHub](https://github.com/Nikhil-creat/talon) · [官网](https://talon.23641a05k6.workers.dev/) · 个人维护

**求职/实习申请引擎：AI 起草简历与匹配评分，提交由人批准**

面向求职者的申请引擎：前端静态站加 Cloudflare Worker 提供 /api/chat 等接口，包含 fit 评分器、grounded 写作器、哈希链审计账本、PWA，以及职位发现（RemoteOK 等三个 feed）、BM25 证据检索、带引用的申请草稿、每日 cron 推送 Telegram、经 Brevo 自动邮件发送（需勾选授权并输入口令）。模型按 Groq/Gemini/Claude 顺序探测并 failover，访客可在聊天中使用自己的 key。Agent 后端（LangGraph、Temporal 等）为独立服务，尚未包含 CNN 表单检测。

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

- fit 评分、grounded 写作器与哈希链审计账本
- Groq/Gemini/Claude 多提供商探测与顺序 failover，支持用户自带 key
- 每日 cron 将匹配职位推送到 Telegram，邮件自动发送需用户授权口令
- BM25 证据检索、带引用草稿与可见的 agent 运行日志

## 适用场景

- 自动发现职位并生成带出处的申请草稿，由本人审核后提交
- 用 FastAPI/Docker 自托管评分与检索服务
- 通过 Telegram 每日接收职位匹配推送

## 场景标签

`RAG` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Front end, console (fit scorer, grounded writer, hash-chained ledger), PWA and AI function. The agent backend (Lang
> L17: `public/apply.html`: profile, job discovery (open feeds via `/api/jobs`), fit gate, AI drafts, pipeline, CSV/JSON e
> L29: Mission Control rebuilt as a dashboard: 12 filters, BM25 evidence retrieval from your resume, cited drafts with an 

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/talon 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `7dff51ccf464` · [字段定义](../../DATASET.md)*
