# mvanhorn/last30days-skill

⭐ 85,844 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护 · 中文 README

**给 agent 用户的社交平台聚合搜索技能，30 天话题速览**

以 Claude Code 插件/Agent Skill 形式分发的社交搜索管道：对 Reddit、X、YouTube、TikTok、HN、Polymarket 等 20+ 来源并行检索，按互动量（点赞、观看、赔率）打分，再由 agent 合成一份简报。零配置即可用 Reddit/HN/Polymarket/GitHub 等免密钥来源，部分来源需用户自备 API key 或登录会话；也支持发现模式输出趋势话题榜单。README 说明其运行时规范以 SKILL.md 为准。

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

- 并行检索 20+ 社交/数据来源并按真实互动指标打分
- 零配置起步：Reddit、HN、Polymarket、GitHub 免密钥即用
- setup wizard 30 秒接入 X、YouTube、TikTok、arXiv 等
- 发现模式输出 5-10 个速度排序的趋势话题

## 适用场景

- 见面前查一个人最近 30 天的动态和社区讨论
- 出货前了解某公司正在招聘什么、申请什么专利
- 问 AI agents 领域最近什么话题在爆发

## 场景标签

`语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L22: **The #1 agentic social search engine — scored by upvotes, likes, views, and real money, not editors.**
> L42: Reddit upvotes. X likes. YouTube transcripts. TikTok engagement. Polymarket odds backed by real money and insider i
> L26: **Claude Code (recommended — auto-updates via marketplace):**

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 72207 --> 87083
    line [73446, 75051, 75698, 76325, 76790, 77399, 78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 83320, 83630, 83920, 84190, 84609, 84860, 85331, 85603, 85844]
```

2026-11-25 73,446 → 2026-12-20 85,844（+12,398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0f88e7f42430` · [字段定义](../../DATASET.md)*
