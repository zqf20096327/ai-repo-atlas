# YusufSizmaz/social-agent-ai

⭐ 15 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/YusufSizmaz/social-agent-ai) · 个人维护

**自托管 AI 社媒自动化平台：生成内容并多平台发布**

自托管的社交媒体自动化平台，基于 TypeScript/Node.js 与 PostgreSQL。Google Gemini 按平台限制生成文案（含语气、长度、标签约束），Imagen 4 生成图片，Edge TTS 与 FFmpeg 组装视频；发布至 Twitter、Instagram、YouTube、TikTok，按账户执行频率限制与重试。内置 cron 调度、PostgreSQL 任务队列、每 6 小时抓取互动数据、每日 WhatsApp 汇报，以及每周一自动调整语气/排期/标签策略的优化器。提供单页仪表盘（UI 为土耳其语）与 REST API，需 Basic Auth 保护。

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

- Gemini 生成平台适配文案 + Imagen 4/Pexels 图片 + Edge TTS/FFmpeg 视频流水线
- 四大平台适配器按凭证自动注册，逐账户限速、指数退避重试
- PostgreSQL 任务队列（SKIP LOCKED）与 cron 调度、定时发布、崩溃恢复
- 每周策略优化器自动调整语气、cron 排期与标签策略

## 适用场景

- 作为独立内容创作者自动化多平台发帖
- 代理机构为多个品牌/项目分别管理账号与发布策略
- 在自有服务器上运行不依赖 SaaS 的内容流水线

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automate your entire social media workflow — from AI content generation to multi-platform publishing, performance an
> L22: - **AI generates your content** — Google Gemini creates platform-optimized posts with the right tone, length, and h
> L35: |**AI Text Generation**|Google Gemini (default `gemini-2.5-flash`) with structured JSON output — prompts include th

## 星数曲线

```mermaid
xychart-beta
    title "YusufSizmaz/social-agent-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0a49ff167e48` · [字段定义](../../DATASET.md)*
