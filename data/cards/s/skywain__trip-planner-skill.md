# skywain/trip-planner-skill

⭐ 61 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/skywain/trip-planner-skill) · 个人维护 · 中文 README

**给 coding agent 加载的旅行规划技能：产出可预订的逐小时行程页**

以开放格式 SKILL.md 分发的旅行规划技能，加载到用户已有的 coding agent（Claude Code、Codex、Gemini CLI 等）中运行：一句自然语言输入后，用工具核验开放时间、价格与节假日，输出逐小时日程、真实机票价格区间、按街区归类的酒店候选清单、截止日期排序的预订清单与 .ics 日历，最终渲染为八种主题之一的单文件 HTML 页面，并从同一 plan.geo.json 派生离线 KML 地图。声明只核验不代订、不录入个人数据；仅经 Claude Code 验证，其余 agent 未测试；需 Python 3.9+，fast-flights 与 Pillow 为可选依赖。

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

- 逐小时日计划：工具核验开放时间、闭馆日与节假日冲突
- 2–3 条路线骨架搭配真实机票价格与火车/飞机对比
- 八种主题渲染器输出自包含单文件 HTML，含离线 KML 地图
- 按截止日期排序的预订清单以 .ics 日历文件交付

## 适用场景

- 让 agent 规划一次多城市完整行程并产出可分享页面
- 为单日城市停留生成含步行链与地图链接的日程
- 旅途中错车/遇雨时对受影响的一天做即时重排

## 场景标签

 · 领域:旅行/Agent 技能

## 证据(README 行号)

> L6: designed page in one of eight visual themes.** An open-format Agent Skill (`SKILL.md`)
> L136: Say *"Japan, 12–15 days in October, mid budget, history and food."* The skill returns:
> L145: - **A designed page as the deliverable, not a wall of text** — the plan is rendered

## 星数曲线

```mermaid
xychart-beta
    title "skywain/trip-planner-skill 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 50 --> 62
    line [52, 51, 52, 53, 55, 56, 57, 58, 61, 61]
```

2026-12-02 52 → 2027-01-01 61（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `931c66d5b2ed` · [字段定义](../../DATASET.md)*
