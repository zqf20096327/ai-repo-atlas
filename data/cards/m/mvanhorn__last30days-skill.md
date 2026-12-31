# mvanhorn/last30days-skill

⭐ 89,008 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护

**AI agent 技能：聚合 20+ 社交平台近30天信息生成研究简报**

以 /last30days 命令形式运行的 agent skill，面向需要跟踪人物、公司、话题近况的用户。并行检索 Reddit、X、YouTube、TikTok、HN、Polymarket 等 20+ 来源，按点赞、upvote、观看量、市场赔率等真实互动指标排序，再由 AI agent 综合成一份简报。零配置即可用 Reddit/HN/Polymarket/GitHub 等免费来源，其余来源通过设置向导接入，需用户自带 API key 或浏览器会话；部分中文来源（小红书、掘金、V2EX、B站、微博、知乎等）需显式 opt-in。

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

- 并行检索 20+ 平台（含小红书、掘金、V2EX、B站、知乎等中文来源）
- 按真实用户互动与 Polymarket 赔率排序，非编辑推荐
- 零配置起步，运行一次后向导解锁 X、YouTube、TikTok 等来源
- 支持 Claude Code 插件市场安装及 50+ Agent Skills 宿主

## 适用场景

- 会面前了解某个人物近 30 天的动态与社区讨论
- 考察一家公司近期在招聘、专利、股价上的动向
- 旅行前查看社区对各景点的近期反馈
- 跟踪 AI 领域社区最近讨论的问题与方案

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L25: **The #1 agentic social search engine — scored by upvotes, likes, views, and real money, not editors.**
> L45: Reddit upvotes. X likes. YouTube transcripts. TikTok engagement. Polymarket odds backed by real money and insider i
> L108: Ask `/last30days` to include the sources you need. Availability depends on credentials, installed tools, the topic

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 77265 --> 90075
    line [78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 83320, 83630, 83920, 84190, 84609, 84860, 85331, 85603, 85844, 86112, 86477, 86753, 87060, 87330, 87569, 87803, 88088, 88716, 89008]
```

2026-12-02 78,332 → 2026-12-31 89,008（+10,676）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fefac4f24fbe` · [字段定义](../../DATASET.md)*
