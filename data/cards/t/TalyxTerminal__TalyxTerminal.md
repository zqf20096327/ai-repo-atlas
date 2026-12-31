# TalyxTerminal/TalyxTerminal

⭐ 445 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地运行的模块化开源金融终端：图表、量化研究与 AI Agent**

在用户自己电脑上运行的金融终端，由薄平台加一组模块构成，官方模块与第三方模块使用相同公开契约。官方模块包括：Chart（Python 指标的 TradingView 风格图表）、Quant（信号筛选、多因子、基于 Rust 引擎的多市场规则回测与组合配置）、Agent（可接入自选模型的 AI 助手，通过 MCP 与外部 AI 工具互通，按权限执行并记录成本）、Market（多市场数据工作区，数据直连来源并本地存储）和 Developer（模块开发门户）。目前支持 Windows x64，提供安装包与源码运行两种方式。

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

- 模块化架构：官方与第三方模块通过同一套公开契约协作
- 指标用 Python 编写，可在图表上直接绘制机器学习模型（scikit-learn/PyTorch）
- Rust 回测引擎覆盖 8 种市场规则集，含 tick 级执行与前视偏差检查
- Agent 支持自选模型、MCP 接入、按权限确认与逐回合撤销

## 适用场景

- 在本地管理股票与加密货币的图表看盘工作区
- 用 Python 编写自定义指标并筛选标的
- 构建并回测跨美股/A股/港股/加密货币等市场的量化策略
- 让 AI Agent 代为取数、画图、写指标或跑回测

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 88 --> 477
    line [120, 145, 160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318, 323, 332, 353, 360, 376, 384, 392, 404, 412, 421, 426, 433, 441, 445]
```

2026-12-02 120 → 2026-12-31 445（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c5332c99488e` · [字段定义](../../DATASET.md)*
