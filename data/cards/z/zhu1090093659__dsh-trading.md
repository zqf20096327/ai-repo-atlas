# zhu1090093659/dsh-trading

⭐ 417 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/zhu1090093659/dsh-trading) · [官网](https://dsh-trading.win) · 个人维护 · 中文 README

**面向个人交易者的 agent 原生多市场交易终端**

基于 DeepSeek Harness (DSH) 与 Cordis 微内核的开源交易终端与多智能体量化研究平台，桌面形态覆盖 macOS/Windows。统一加密货币、美股、A股、港股、国内期货与全球商品/外汇/预测市场行情，内置 K 线图表、策略回测、选股器与知识图谱。角色化多 agent 团队（master/trader/risk-reviewer 等）通过原生工具读取行情与下单；实盘订单默认 dry-run，需显式开启 liveTrading 并逐单人机审批，无头环境 fail-closed；API 密钥与持仓账本仅存本地。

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

- 六大市场行情与 23 个 connector 集成于单一工作区
- 多 agent 编排：master 主导 + 3 个 delegate 预设 + 两阶段工具加载
- 零信任双轨审批门：默认 dry-run，实盘需逐单人工批准
- 策略回测引擎支持 6 种范式与 5 个市场筛选器

## 适用场景

- 在一个终端里同时看加密货币、美股、A股和港股行情
- 让 AI agent 按机构级清单做交易前风险检查
- 用内置回测引擎验证突破、均值回归等策略
- 实盘下单前要求每次都经过人工审批

## 场景标签

`金融量化` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: **dsh-trading** is an open-source, agent-native AI trading terminal, cross-platform desktop application (macOS / Win
> L35: - **Zero-Trust Dual-Track Gate & BYOK Privacy:** Order routing defaults to dry-run simulation; live orders require 

## 星数曲线

```mermaid
xychart-beta
    title "zhu1090093659/dsh-trading 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 380 --> 419
    line [383, 384, 386, 388, 389, 390, 391, 392, 394, 396, 398, 400, 401, 404, 405, 407, 414, 416, 416]
```

2026-12-03 383 → 2027-01-02 416（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d0b683cb7013` · [字段定义](../../DATASET.md)*
