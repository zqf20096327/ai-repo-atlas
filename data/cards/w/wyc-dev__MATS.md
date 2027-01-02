# wyc-dev/MATS

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/wyc-dev/MATS) · [官网](https://mats.trading) · 个人维护 · 中文 README

**在自己电脑上运行的九个 AI agent 加密与股票自动交易系统**

开源多 agent 交易系统：九个分工不同的 AI agent（行情监测、价格趋势、资金流、情绪、新闻、风控、决策、质疑者、助手）对 Hyperliquid 上的加密货币、股票、指数与商品做研究并下单，默认从 1000 美元模拟资金开始，实盘需手动开启。仅在市场有变化时调用所接入的 LLM（每轮至多七个问题），交易结果四小时后回标打分并调整各 agent 发言权重；支持按所用模型对每个 agent 做自校准，以及可选的自动升级。提供浏览器 dashboard、每日 PDF 报告、交易所端止损与自停风控，README 注明 macOS 上经实测，Windows/Linux 与 Docker 启动文件尚未在真机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个各持独有数据的 agent 协作决策，质疑者可否决计划
- 仅在市场有事件时调用 LLM，安静时段零调用
- 每个 agent 针对所用模型做考试自校准，新模型通过考试后自动接管
- 钱包仅授予可交易不可提现的权限，止损留在交易所侧

## 适用场景

- 在本地 24 小时运行多 agent 模拟盘交易
- 用自然语言向助手设定交易规则（如周末不交易）
- 每天早上收到带交易理由的前一日 PDF 报告

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L1: MATS, Multi Agent Trading System. Nine AI agents. One trading desk. Yours. Open source. On your own computer. With t
> L34:  1. Market watch measures every market. When nothing has happened, it asks nobody. 2. Price trend, 3. Money flow, 4

## 星数曲线

```mermaid
xychart-beta
    title "wyc-dev/MATS 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-12-04 21 → 2027-01-02 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a55e94e7fd0a` · [字段定义](../../DATASET.md)*
