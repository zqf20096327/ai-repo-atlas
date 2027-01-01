# pandich93/ai-trading-lab

⭐ 9 · JavaScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/pandich93/ai-trading-lab) · 个人维护

**给交易者的 AI 实验室：自然语言生成 Pine Script 并验证回测**

本地运行的桌面应用（Windows/macOS 安装包），面向手工交易者：用自然语言描述策略，由 AI 助手 Panda 生成 Pine Script v6 并直接运行在图表上，自带报错修复；提供回测验证器，通过 deflated Sharpe、walk-forward、CPCV/PBO、Monte Carlo 与逐 bar 点差检查策略是否过拟合；Desk 由八个角色 agent 在模拟账户执行信号，拒绝真实账户。核心图表、验证与模拟交易免费，Panda 聊天需自备 Claude 订阅或 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成 Pine Script v6 并在图表上即时运行、自动修错
- 验证器含 deflated Sharpe、walk-forward、CPCV/PBO、Monte Carlo 与真实点差
- 八个 panda agent 的模拟交易流水线，拒绝接入真实账户
- 局域网内 iPhone 同一图表协作，本地运行无云端

## 适用场景

- 把口头描述的策略快速变成可运行的指标/策略脚本
- 检验社交媒体策略是否过拟合、有没有真实 edge
- 在模拟账户上做纸面前向测试，不动真金
- 从 YouTube 视频或截图重建策略并验证

## 场景标签

`金融量化` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Panda (Claude) writes Pine Script® v6 and draws it on a live chart · an honest validator tells you whether the backt
> L115: - **The Desk:** panda agents run your strategy on several markets, or 14 built-in scouts (liquidity sweep, FVG, or
> L140: The project ships no credentials; every user brings their own. Claude writes strategies and reads headlines. It de

## 星数曲线

```mermaid
xychart-beta
    title "pandich93/ai-trading-lab 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-30 8 → 2027-01-01 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a352f23d89a8` · [字段定义](../../DATASET.md)*
