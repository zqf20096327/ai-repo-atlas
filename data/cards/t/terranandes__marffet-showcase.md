# terranandes/marffet-showcase

⭐ 19 · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/terranandes/marffet-showcase) · [官网](https://35-236-152-123.sslip.io) · 个人维护 · 中文 README

**面向台湾股市投资者的 AI 回测与组合追踪模拟器**

基于 Next.js 的网页端投资模拟与组合管理工具，登录或游客模式即可访问。核心功能包括模拟 20+ 年台湾股市历史的 Mars Strategy（含开盘/最高/最低买入三种策略，DuckDB 向量化计算）、K 线赛跑动画、复利计算器、实时持仓追踪与到价提醒、ROI 排行榜、可转债策略工具，以及基于 TWSE/TPEx 官方来源的同日 NAV/价格折溢价看板。另有由 Google Gemini 驱动的 Mars AI Copilot 投资助手，按免费/付费会员分级提供不同功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mars Strategy 模拟器：20+ 年台股历史回测，DuckDB 计算结果 200ms 内返回
- ETF Hub：NAV 与市价取自同一来源同一日期的折溢价看板与筛选器
- Mars AI Copilot 由 Google Gemini 驱动，免费/付费分级输出不同风格建议
- 持仓追踪含交易记录、到价提醒与手机推送通知

## 适用场景

- 回测台股长期持有策略并与三种买入策略对比
- 记录并追踪我的真实持仓盈亏与股息
- 查看台湾上市 active ETF 的折溢价与筛选名单
- 在排行榜上与其他用户比较 ROI 表现

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: Marffet is a web-based investment simulation and portfolio management tool that **proves "time in the market beats 
> L44: - **Blazing Fast**: Results in under 200ms thanks to DuckDB + vectorized computation
> L147: ### 10. Mars AI Copilot 🤖

## 星数曲线

```mermaid
xychart-beta
    title "terranandes/marffet-showcase 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d3d4c08d5baa` · [字段定义](../../DATASET.md)*
