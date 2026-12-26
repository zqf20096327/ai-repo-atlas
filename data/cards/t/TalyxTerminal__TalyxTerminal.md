# TalyxTerminal/TalyxTerminal

⭐ 421 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地开源金融终端：图表、量化研究与 AI Agent 一体**

以模块化平台架构组织的本地金融终端，数据留在本机、不经过作者服务器。核心由五个官方模块构成：Chart 提供 Python 编写指标的 TradingView 风格图表，Quant 在统一 Python 3.13 环境中完成信号测试与策略回测，Agent 通过 MCP 让所选模型与用户使用相同的操作工具，Market 聚合加密货币、美股、A股等数据源，Developer 支持模块与指标开发。官方与第三方模块走同一套公开契约，可互相扩展。目前仅支持 Windows x64，提供安装包或源码运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化架构：官方与第三方模块通过同一公开契约互操作
- Agent 模块支持接入自选模型，人机使用相同操作并经 MCP 对接外部 AI 工具
- Quant 模块覆盖信号测试、多市场回测与组合配置（LightGBM/XGBoost/CatBoost/skfolio）
- 数据从源头直接获取并存本机，免费源含中国/港股日内数据

## 适用场景

- 在本地终端上查看加密货币与股票图表、设置告警
- 用 Python 编写指标并把机器学习模型画到图上
- 做量化信号测试与多市场策略回测
- 让 AI Agent 代为取数、画图、跑回测并按权限执行

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L30: TalyxTerminal is not one big application. It is a thin platform and a set of modules.
> L34: - **People and AI use the same actions.** Whatever you can do in the interface, the AI can do too, and external AI 
> L55: **Agent: an AI that understands your workspace.** Connect the model you choose; it works with the same tools you do

## 星数曲线

```mermaid
xychart-beta
    title "TalyxTerminal/TalyxTerminal 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 460
    line [25, 37, 63, 98, 120, 145, 160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318, 323, 332, 353, 360, 376, 384, 392, 404, 412, 421]
```

2026-11-27 25 → 2026-12-26 421（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3a6a1f4e1f0e` · [字段定义](../../DATASET.md)*
