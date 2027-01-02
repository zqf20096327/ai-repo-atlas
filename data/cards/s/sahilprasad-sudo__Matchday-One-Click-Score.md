# sahilprasad-sudo/Matchday-One-Click-Score

⭐ 100 · Swift · 推送 2026-12-29 · [GitHub](https://github.com/sahilprasad-sudo/Matchday-One-Click-Score) · [官网](https://apps.apple.com/us/app/matchday-one-click-score/id6851380205) · 个人维护

**iOS 球迷应用：赛程/积分榜/战术板与内置 AI 赛事分析**

面向 iOS 用户的 SwiftUI 足球伴侣应用，提供赛程浏览（未开赛/进行中/已结束）、联赛探索、比赛详情、阵型战术板（FormationLayout）与收藏 watchlist。v1.1 加入内置 AI 分析师：Swift 实现的 prompt-chaining 层（PromptTemplate、JsonOutputParser、ChatModel 协议），接入 Gemini 与 OpenAI 两家 API，输出结构化 MatchAIInsight、胜率（WinProbability）与对话式赛事聊天，UI 为 Ask AI 标签页。数据经 Cloudflare 数据库获取，README 称无需 API key；需 Xcode 与 iOS 18.6+ 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 赛事分析师：结构化洞察、胜率输出与对话式赛事聊天
- Swift 原生 prompt-chaining 层，支持 Gemini 与 OpenAI 双后端（gemini-3.6-flash / gpt-4o-mini）
- 赛程、联赛、阵型战术板、收藏 watchlist 一体化
- 经 Cloudflare 数据库取数，无需用户配置 API key

## 适用场景

- 查看足球赛程、比分与联赛积分
- 用 AI 获取单场比赛分析与胜负概率
- 在战术板上查看阵型布局
- 收藏关注比赛到 watchlist

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A SwiftUI iOS football companion app for browsing fixtures, exploring leagues, viewing match details and pitch tacti
> L36: ## Further Update (v1.1 — AI Match Analyst)
> L38: A subsequent update introduced a built-in AI analyst powered by a lightweight Swift prompt-chaining layer with supp

## 星数曲线

```mermaid
xychart-beta
    title "sahilprasad-sudo/Matchday-One-Click-Score 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8 --> 106
    line [16, 98, 98]
```

2026-12-30 16 → 2027-01-02 98（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f2df5a008a4f` · [字段定义](../../DATASET.md)*
