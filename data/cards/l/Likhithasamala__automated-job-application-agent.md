# Likhithasamala/automated-job-application-agent

⭐ 10 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Likhithasamala/automated-job-application-agent) · 个人维护

**求职者自动化投递：每日抓取职位并生成定制申请邮件**

一个导入 n8n 自托管的 71 节点工作流：每天定时经 Apify 抓取 LinkedIn 招聘帖，先用 JavaScript 代码节点过滤实习、高管搜索、非技术岗等无效帖，仅对通过过滤的岗位调用 Groq 托管的 LLM 生成定制申请邮件，并通过 Gmail API（OAuth2，3 个轮换账号）附简历发送，最后发送晨间汇总邮件。需要配置 Apify/Groq/Gmail 三组凭据与候选人资料、简历文件 ID；抓取按帖计费，作者提示注意 Apify 额度耗尽会导致运行失败。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每天 03:00 自动抓取 8 组搜索查询、近 24 小时的 LinkedIn 招聘帖并去重
- LLM 调用前先跑 JavaScript 过滤器，仅在真实 openings 上消耗 API 额度
- 邮件提示词锁定候选人资料块，仅可陈述资料与岗位共同出现的技能
- 工作流导入后默认 inactive，需手动开启才会发送

## 适用场景

- 求职期间自动筛选职位并批量发送申请邮件
- 在自己设定的搜索条件下每日获取招聘帖汇总
- 参考该项目学习 n8n 工作流编排与凭据管理

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L53: |Orchestration|n8n (self-hosted, 71 nodes)|
> L55: |LLM|Groq — `openai/gpt-oss-120b` and `gpt-oss-20b`|

## 星数曲线

```mermaid
xychart-beta
    title "Likhithasamala/automated-job-application-agent 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 8, 10, 10]
```

2026-12-17 5 → 2026-12-31 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d76e3ba3f888` · [字段定义](../../DATASET.md)*
