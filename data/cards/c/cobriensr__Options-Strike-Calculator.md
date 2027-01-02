# cobriensr/Options-Strike-Calculator

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/cobriensr/Options-Strike-Calculator) · [官网](https://theta-options.com/) · 个人维护

**单人 0DTE SPX 期权交易系统，AI 生成交易计划**

面向单人使用的当日到期（0DTE）标普指数期权交易系统：websocket 流式接入逐笔期权数据，XGBoost 模型为盘中警报打分（Take-It 概率，TypeScript 端复现训练端算术），并调用 Claude 生成结构化交易计划，包含回放防止数据穿越、提示缓存断点、Zod 校验等机制。代码由 Claude Code 的 12 个子代理配合钩子与门禁生成与审查。部署在 Vercel、Railway、Neon Postgres 上，本地通过 npm 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- websocket 镜像 socket 去重设计，单侧掉线不丢失逐笔交易数据
- XGBoost 模型导出后在 TypeScript 端按 float32 复现打分，与训练库逐位一致
- Claude 生成交易计划：限两张图表截图、历史回放阻断未来数据、Zod 校验
- 12 个 Claude Code 子代理以测试先行与对抗审查方式写代码，钩子强制检查

## 适用场景

- 为 0DTE SPX/SPY 期权交易生成结构与入场计划
- 盘中接收经 ML 打分的异常期权流警报
- 在本地运行完整前端与服务栈查看期权仪表盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A single-owner tool for trading same-day-expiry (0DTE) S&P 500 index options, live at theta-options.com. It streams 
> L11: - **An LLM that must not see the future.** `POST /api/analyze` sends Claude up to two chart screenshots and more th
> L61: Owner and guest sessions add live dashboards: dealer gamma and exposure (0DTE gamma regime, GEX Target, GEX Landsca

## 星数曲线

```mermaid
xychart-beta
    title "cobriensr/Options-Strike-Calculator 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-03 22 → 2027-01-02 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3abe75c6b7b8` · [字段定义](../../DATASET.md)*
