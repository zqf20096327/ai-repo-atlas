# mvanhorn/last30days-skill

⭐ 83,320 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护

**给 AI agent 用的社交搜索技能：聚合 20+ 平台近 30 天讨论**

以 Agent Skill 形式分发的命令行技能，按 30 天时间窗并行检索 Reddit、X、YouTube、TikTok、HN、Polymarket、GitHub 等平台内容，按点赞、浏览、赔率等用户参与度信号排序，并由 AI agent 汇总为一份简报。零配置即可用 Reddit/HN/Polymarket/GitHub 等免费源，其余源需用户自备 API key、浏览器会话或安装可选的配套 CLI。安装方式为 Claude Code 插件市场或 npx skills 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行检索 20+ 社交与数据源，按真实用户参与度信号打分排序
- AI agent judge 将多源结果合成为单一简报
- 支持发现模式：输出按动量排序的 5-10 个上升话题
- 部分源免 API key，其余通过用户自带 key/浏览器会话/可选 CLI 解锁

## 适用场景

- 会面前检索某个人近 30 天的动态与社区讨论
- 出货前了解某公司正在构建什么（招聘、专利、股价）
- 发现 AI 等领域正在爆发的上升话题
- 某事件发生时汇总各平台的真实反应

## 场景标签

 · 领域:信息检索/聚合

## 证据(README 行号)

> L19: **The #1 agentic social search engine — scored by upvotes, likes, views, and real money, not editors.**
> L39: Reddit upvotes. X likes. YouTube transcripts. TikTok engagement. Polymarket odds backed by real money and insider i
> L31: npx skills add mvanhorn/last30days-skill -g

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 72459 --> 84307
    line [73446, 75051, 75698, 76325, 76790, 77399, 78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 83320]
```

2026-11-25 73,446 → 2026-12-12 83,320（+9,874）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `59a6337dcb07` · [字段定义](../../DATASET.md)*
