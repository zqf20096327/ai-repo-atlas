# TalyxTerminal/TalyxTerminal

⭐ 318 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地运行的模块化开源金融终端：图表、量化与 AI Agent**

一个在用户本地计算机上运行的金融终端，由薄平台加模块构成：Chart 提供多类型图表与 Python 编写的指标；Quant 提供因子计算、机器学习信号与基于 Nautilus 引擎的回测；Agent 模块可连接用户自选模型，通过界面同款操作获取数据、画图、写指标或跑回测，支持权限确认与成本记录；Market 模块聚合加密货币、美股、A 股、港股行情并本地存储。模块间通过发布契约协作，官方与第三方模块使用同一套接口，外部 AI 工具可经 MCP 接入。当前支持 Windows x64，提供安装包与源码运行两种方式。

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

- 模块化架构：官方与第三方模块使用相同发布契约
- Agent 模块可连接自选模型，经 MCP 与外部 AI 工具协作
- Python 编写指标，可调用 scikit-learn、PyTorch 绘制到图表
- Nautilus 引擎回测含费用、点差、冲击与融券成本建模

## 适用场景

- 本地管理加密货币与股票的图表看盘工作区
- 在同一个平台完成因子研究、信号建模与策略回测
- 让 AI Agent 代为取数、画图和运行回测
- 添加自定义数据源供图表、量化与 Agent 共用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L30: TalyxTerminal is not one big application. It is a thin platform and a set of modules.
> L34: - **People and AI use the same actions.** Whatever you can do in the interface, the AI can do too, and external AI 
> L56: **Agent: an AI that understands your workspace.** Connect the model you choose; it works with the same tools you do

## 星数曲线

```mermaid
xychart-beta
    title "TalyxTerminal/TalyxTerminal 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 349
    line [4, 6, 14, 25, 37, 63, 98, 120, 145, 160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318]
```

2026-11-23 4 → 2026-12-16 318（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e0300d05536c` · [字段定义](../../DATASET.md)*
