# mvanhorn/last30days-skill

⭐ 82,898 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护

**AI agent 社交搜索技能：聚合 20+ 社交平台近 30 天讨论并生成简报**

以 agent skill 形式分发的社交搜索引擎：跨 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv 等 20+ 来源并行检索，按点赞、浏览、赔率等真实用户参与度打分，再由 AI agent judge 合成一份简报。零配置即可用 Reddit、HN、Polymarket、GitHub；其余来源需用户自带 API key、浏览器会话或显式 opt-in。通过 Claude Code 插件市场或 npx skills 安装，兼容 50+ agent 宿主，运行时规范在 SKILL.md。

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

- 跨 Reddit、X、YouTube、TikTok、HN、Polymarket 等 20+ 来源并行检索
- 按 upvotes/likes/views/真实资金等用户参与度对结果打分排序
- AI agent judge 将多源结果合成一份简报
- 零配置即用 Reddit/HN/Polymarket/GitHub，其余来源按需解锁

## 适用场景

- 会前快速了解某个人最近 30 天的动态与社区讨论
- 考察一家公司近期在招什么人、申请什么专利、发布什么产品
- 发现正在升温的 AI 话题（discovery 模式返回 5-10 个动量排序主题）

## 场景标签

 · 领域:搜索/信息聚合

## 证据(README 行号)

> L19: **The #1 agentic social search engine — scored by upvotes, likes, views, and real money, not editors.**
> L39: Reddit upvotes. X likes. YouTube transcripts. TikTok engagement. Polymarket odds backed by real money and insider i
> L21: This README tracks the current v4 pipeline. The runtime skill spec lives in skills/last30days/SKILL.md, which is th

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 72501 --> 83843
    line [73446, 75051, 75698, 76325, 76790, 77399, 78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 82898]
```

2026-11-25 73,446 → 2026-12-11 82,898（+9,452）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `92ac16b1a67a` · [字段定义](../../DATASET.md)*
