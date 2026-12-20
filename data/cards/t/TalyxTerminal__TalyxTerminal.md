# TalyxTerminal/TalyxTerminal

⭐ 360 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地运行的模块化金融终端：图表、量化研究与 AI Agent**

运行在用户自己电脑上的开源金融终端，由薄平台加模块构成，官方模块与第三方模块使用同一套公开契约。官方模块包括 Chart（Python 指标图表）、Quant（信号测试与策略回测）、Agent（连接所选模型的 AI 助手）、Market（行情数据基础模块）和 Developer（模块开发环境）。数据经交易所官方 API 等来源直接获取并本地存储，不经项目方服务器。当前仅支持 Windows x64，可下载安装包或从源码运行。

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

- Chart/Quant/Agent/Market/Developer 模块化架构，官方与社区模块使用相同契约
- 指标用 Python 编写，可在图表上绘制机器学习模型（scikit-learn/PyTorch）
- Agent 通过 MCP 接入外部 AI 工具，人物界面与 AI 共用同一套操作，含权限确认与成本记录
- Quant 提供因子信号测试、含费用与前瞻检查的策略回测及 14 种组合配置方法

## 适用场景

- 在本机查看加密货币与全球股票行情、图表与筛选器
- 用 Python 编写并回测量化策略，含参数扫描与走前验证
- 让 AI Agent 代为取数、画图、写指标和跑回测
- 开发自己的数据源或指标模块接入平台

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: TalyxTerminal is not one big application. It is a thin platform and a set of modules.
> L55: **Agent: an AI that understands your workspace.** Connect the model you choose; it works with the same tools you do
> L89: Windows x64 is supported today. Full source setup and checks are in docs/development.md; external module authoring 

## 星数曲线

```mermaid
xychart-beta
    title "TalyxTerminal/TalyxTerminal 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 395
    line [4, 6, 14, 25, 37, 63, 98, 120, 145, 160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318, 323, 332, 353, 360]
```

2026-11-23 4 → 2026-12-20 360（+356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83c15378bcdb` · [字段定义](../../DATASET.md)*
