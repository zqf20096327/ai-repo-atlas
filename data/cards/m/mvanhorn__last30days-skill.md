# mvanhorn/last30days-skill

⭐ 88,716 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护

**给 AI agent 用的社媒聚合搜索技能，生成近30天主题简报**

以 agent skill 形式分发的社交搜索工具：并行检索 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 平台，按互动数据（点赞、浏览、赔率）打分，再由 AI agent 综合为一份主题简报。零配置可用 Reddit/HN/Polymarket/GitHub，其余来源通过设置向导或 bring-your-own API key 解锁；部分来源依赖本地 CLI 工具或浏览器会话。可通过 Claude Code 插件市场或 npx skills 安装到 50+ agent 宿主。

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

- 并行检索 20+ 信息源并按真实互动数据打分
- AI agent judge 将多平台结果综合为单一简报
- 支持 Claude Code 插件市场安装及 npx skills 适配 50+ 宿主
- 含小红书/掘金/V2EX/B站/微博/知乎等中文来源的可选接入

## 适用场景

- 见面前调研某人近 30 天的动态与社区评价
- 了解一家公司正在做什么（招聘、专利、股价）
- 跟进 AI 社区最近讨论的实践与工具

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L25: **The #1 agentic social search engine — scored by upvotes, likes, views, and real money, not editors.**
> L45: Reddit upvotes. X likes. YouTube transcripts. TikTok engagement. Polymarket odds backed by real money and insider i
> L37: npx skills add mvanhorn/last30days-skill -g

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 76268 --> 89847
    line [77399, 78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 83320, 83630, 83920, 84190, 84609, 84860, 85331, 85603, 85844, 86112, 86477, 86753, 87060, 87330, 87569, 87803, 88088, 88716]
```

2026-12-01 77,399 → 2026-12-30 88,716（+11,317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `715974c60235` · [字段定义](../../DATASET.md)*
