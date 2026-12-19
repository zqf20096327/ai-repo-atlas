# cp3hxc/daily-100-fund

⭐ 23 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cp3hxc/daily-100-fund) · [官网](https://cp3hxc.github.io/daily-100-fund/) · 个人维护 · 中文 README

**每天 14:15 用规则自动决策 100 元小额定投基金的工具**

纯 Python 3.9+ 标准库 + SQLite 实现的基金定投决策工具：按 3 条公开规则（低估值买宽基、金债打底、高位止盈调仓）在每交易日 14:15 生成买/不买决策，默认纯只读演练，手动开启后才接入同花顺授权 CLI 实盘下单。提供本地 8 卡看板、近 3 年回测对比，并可经 GitHub Actions 定时推送脱敏估值日报。决策不依赖 AI 模型，AI 仅作为部署入口（提供 SKILL.md 供 WorkBuddy/豆包/Claude Code 等 Agent 引导安装）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 条透明规则 + 精确阈值参数（PE 分位/60 日均线），全部代码可读
- 零第三方依赖、零 API Key，5 秒拉真实净值出结果
- 默认 live_enabled: false 纯只读，实盘需手动解锁并防重复下单
- 公开实盘看板与回测严格隔离，脱敏同步至 GitHub Pages

## 适用场景

- 每天小额定投基金并要纪律化、透明记账
- 不写代码也能让 AI Agent 引导完成本地部署
- 用 GitHub Actions 免服务器接收每日估值推送

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L37: 1. **不靠 AI 猜涨跌**：只按估值水位做确定性决策，30 秒就能看懂全部代码，没有黑盒。
> L38: 2. **零门槛跑起来**：纯 Python 3.9+ 标准库 + SQLite，**不用 `pip install`、不用 API Key**，5 秒拉真实净值出结果。
> L71: ### 方式一：一句话让 AI Agent 帮你自动装（WorkBuddy / 豆包桌面端 / Claude Code / Cursor / OpenClaw）

## 星数曲线

```mermaid
xychart-beta
    title "cp3hxc/daily-100-fund 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 25
    line [3, 23, 23]
```

2026-12-17 3 → 2026-12-19 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f38466e47325` · [字段定义](../../DATASET.md)*
