# sandeep-miriyala/job-finder

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/sandeep-miriyala/job-finder) · [官网](https://sandeep-miriyala.github.io/job-finder/) · 个人维护

**给求职者的 AI 职位搜索代理：评分、求职信与追踪面板**

以 Rust 编写的定时职位代理，每天 4 次（约 10/13/16/20 点 IST）在 GitHub Actions 上运行：通过 Groq web search 检索 LinkedIn、Naukri、Indeed 等公开索引的职位与 HR 招聘帖，去重并剔除超过 10 天的旧帖，按用户 profile.json 中的技能（关键词+Groq AI）对职位评分并给出缺失技能，为 60 分以上职位生成求职信/申请邮件，另聚合 Google News RSS 生成 AI 新闻简报。结果发布到 GitHub Pages 的 PWA 仪表盘，可安装并离线使用，支持状态追踪与简历附件邮件。用户自行投递，代理不登录任何网站或代为申请。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每天 4 个时槽定时运行的 Rust 代理，靠每小时 cron 检查补跑被跳过的时槽
- Groq web search 检索 12+ 求职门户与 LinkedIn HR 招聘帖，不调用招聘站 API、不抓取登录页面
- 按用户技能评分（附原因与缺失技能），60+ 分自动生成求职信并可携简历从邮件应用发送
- GitHub Pages 上的可安装 PWA 仪表盘，离线可用，追踪投递/面试/Offer 状态

## 适用场景

- 每天定时收到按我的技能评分的印度市场职位清单
- 为高分职位快速生成求职信并附带简历发邮件
- 用面板追踪每份申请的投递、面试与 Offer 状态
- 顺便看按公司和国家过滤的 AI 行业新闻简报

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L13: Four times a day (around 10 AM, 1 PM, 4 PM and 8 PM IST) a GitHub Action runs a **Rust** agent that:
> L17: 3. Scores every new job against your profile (keywords + Groq AI) with a reason and missing skills.
> L18: 4. Writes a **cover letter / application email** for the best new jobs (score 60+), and picks up a **recruiter emai

## 星数曲线

```mermaid
xychart-beta
    title "sandeep-miriyala/job-finder 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 16 --> 21
    line [17, 19, 20, 20]
```

2026-12-14 17 → 2026-12-22 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2cc14bee846a` · [字段定义](../../DATASET.md)*
