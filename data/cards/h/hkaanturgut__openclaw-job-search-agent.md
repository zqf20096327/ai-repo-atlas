# hkaanturgut/openclaw-job-search-agent

⭐ 18 · 推送 2026-03-29 · [GitHub](https://github.com/hkaanturgut/openclaw-job-search-agent) · 个人维护

**个人求职者的 24/7 自动求职申请 Agent，基于 OpenClaw 搭建**

这是一份部署教程/配置指南，指导用户在自有服务器上搭建常驻运行的求职 Agent：每夜调用 JSearch API 检索职位，用自定义 scorer.py 按简历打分（80+ 才通过），经 Hunter.io 查找招聘者邮箱，由 cold-email-writer skill 起草个性化邮件，经 Telegram 审批按钮确认后通过 Gmail 发送，并记录到 job-applications.md 防重复。前置条件较多：OpenClaw、Anthropic API key（推荐 Tier 2）、RapidAPI 订阅（$10/月）、Gmail OAuth、Telegram Bot、Hunter.io 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 步自动流水线：检索→打分→找联系人→起草邮件→Telegram 审批→发送→日志
- score 80+/100 门槛的简历-职位匹配打分脚本
- Telegram 审批按钮确认后才发送邮件，防垃圾外联
- 自托管运行，简历与邮件数据留在本地

## 适用场景

- 我想让 AI 每晚自动筛职位并起草求职邮件
- 我希望邮件发出前在 Telegram 上手动审批
- 我想在自己服务器上 24/7 运行求职流程

## 场景标签

`教程课程` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A fully automated job search agent that runs 24/7 on your own server. Every night it:
> L16: 2. 📊 **Scores** each job against your resume — only 80+/100 qualify
> L42: |AI Agent|OpenClaw|Self-hosted agent framework|

## 星数曲线

```mermaid
xychart-beta
    title "hkaanturgut/openclaw-job-search-agent 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-14 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `92e3fd8259d7` · [字段定义](../../DATASET.md)*
