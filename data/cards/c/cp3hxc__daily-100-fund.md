# cp3hxc/daily-100-fund

⭐ 26 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cp3hxc/daily-100-fund) · [官网](https://cp3hxc.github.io/daily-100-fund/) · 个人维护 · 中文 README

**每天 100 元基金定投的规则化脚本与 Agent Skill**

零第三方依赖的 Python 定投工具：按 V2.1 固定规则（估值分位分档买入、单日 300 元封顶、黄金国债仓位上限、7 日强制持有等）对 9 类场外基金生成每日买卖方案，含回测、本地 Web 看板与 GitHub Pages 实盘看板同步。面向小额定投的个人用户。运行方式：git clone 后用标准库 CLI 运行，或把内置 SKILL.md 交给桌面 AI 助手自动执行；实盘需自行配置同花顺爱基金账户与官方交易 Skill，默认只读、下单需人工确认。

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

- 纯 Python 标准库实现，git clone 后 4 行命令跑通模拟
- 内置 SKILL.md，供桌面 AI（Claude Code/Cursor 等）按步骤引导安装与执行
- 公开实盘看板自动脱敏同步到 GitHub Pages，区分实盘与回测
- 默认只读、下单需确认、防重单与报错锁死等安全机制

## 适用场景

- 每天小额定投基金时按固定规则决定买哪只、买多少
- 先用免费净值数据做模拟演练和回测再考虑实盘
- 通过推送渠道每天收到只读模拟日报提醒

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L40: > **丑话说在前头**：这不是预测明天涨停的算命软件。它只干一件事——**靠死规矩替你管住手**，便宜时多买一点，涨疯了不追高，满 7 天才考虑落袋，绝不乱花钱。
> L62: git clone https://github.com/cp3hxc/daily-100-fund.git && cd daily-100-fund

## 星数曲线

```mermaid
xychart-beta
    title "cp3hxc/daily-100-fund 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1 --> 28
    line [3, 23, 25, 26]
```

2026-12-17 3 → 2026-12-22 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0504e60eb009` · [字段定义](../../DATASET.md)*
