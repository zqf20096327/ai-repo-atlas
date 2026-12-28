# pandich93/pandich-lab

⭐ 8 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/pandich93/pandich-lab) · 个人维护

**给交易者的本地 AI 实验室：自然语言生成策略并用诚实验证器检验**

本地桌面应用，左侧为名为 Panda 的 AI 聊天（运行在用户自己的 Claude 订阅或 Anthropic API key 上），右侧为实时图表。用户用自然语言描述策略，AI 编写 Pine Script v6 并在图表上运行、读取错误并修复；验证环节提供参数稳定区域、deflated Sharpe、walk-forward 样本外检验、Monte Carlo 及经纪商每 bar 点差，输出普通语言结论。除聊天外，图表、Pine 编辑器、Bar Replay、回测等功能无需 Claude 也可使用。提供 Windows/macOS 安装包，亦可从源码运行。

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

- 自然语言生成 Pine Script v6 并在实时图表上运行与自修复
- 诚实策略验证：deflated Sharpe、walk-forward、Monte Carlo、每 bar 点差
- 图表工作站：38 种绘图工具、Market Profile、多图窗格、Bar Replay 模拟交易
- 本地运行，数据与脚本不离开本机，AGPL-3.0 许可

## 适用场景

- 用一句话把交易想法变成可在 TradingView 使用的 Pine Script 策略
- 在投入真实资金前对策略做样本外与 Monte Carlo 检验
- 从 YouTube 视频提取策略规则并在图表上复现验证
- 本地加密货币图表分析与 Telegram 价格提醒

## 场景标签

`金融量化` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Describe a strategy in plain words — the AI writes Pine Script® v6, draws it on a live chart and an honest validator
> L112: - **Can I use it without Claude?** Yes, everything except the chat.
> L24: - **A real charting workstation.** Custom timeframes, 38 drawing tools, Market Profile, volume profile, anchored VW

## 星数曲线

```mermaid
xychart-beta
    title "pandich93/pandich-lab 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 10
    line [3, 4, 7, 9, 8, 8]
```

2026-12-09 3 → 2026-12-28 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d404fa86c400` · [字段定义](../../DATASET.md)*
