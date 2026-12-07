# zhu1090093659/dsh-trading

⭐ 388 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/zhu1090093659/dsh-trading) · [官网](https://dsh-trading.win) · 个人维护 · 中文 README

**给个人交易者的 agent-native 多市场交易终端**

基于 DeepSeek Harness（DSH）与 Cordis 微内核的开源桌面交易终端，覆盖加密货币、美股、A股、港股、国内期货及全球商品/外汇/预测市场，提供 19+ 可热插拔连接器。内置 TradingView Lightweight Charts 行情图、策略回测与选股器、知识图谱，以及由 master 领队的多 agent 团队（研究员/交易员/风险审查员）。默认 dry-run 模拟，实盘下单需 liveTrading 显式开启、人工逐单审批与 Ed25519 授权；API 密钥与持仓账本全部本地存储（BYOK）。提供 Electron 与 Go/WebView 双轨桌面安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六市场统一工作区与 23 个连接器
- master 领队的角色化多 agent 团队与两阶段工具加载
- 零信任双轨下单闸门：默认 dry-run，实盘需人工逐单审批
- Electron 与 Go/WebView 双轨桌面构建，内置应用更新器

## 适用场景

- 在一个终端里同时看加密货币、美股、A股、港股行情
- 让 AI agent 按机构式清单做交易前风险检查并起草交易计划
- 回测 Donchian、RSI 均值回归等六类策略范式并筛选标的
- 实盘下单前强制人工审批，避免程序化误操作

## 场景标签

`多智能体` `知识图谱` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **dsh-trading** is an open-source, agent-native AI trading terminal, cross-platform desktop application (macOS / Win
> L32: - **Agent-Native Multi-Agent Orchestration & Tool Batching:** `master` coordinates three delegate presets (`researc
> L76: 2. **The agent can trade, but the gate is in your hands.** Market data, order books, derivatives positioning, news,

## 星数曲线

```mermaid
xychart-beta
    title "zhu1090093659/dsh-trading 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 265 --> 399
    line [276, 319, 340, 341, 345, 349, 351, 353, 356, 358, 359, 363, 366, 371, 372, 373, 375, 376, 378, 379, 383, 384, 386, 388]
```

2026-11-07 276 → 2026-12-07 388（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `7d5dc77057fc` · [字段定义](../../DATASET.md)*
