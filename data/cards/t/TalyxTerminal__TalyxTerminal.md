# TalyxTerminal/TalyxTerminal

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地运行的开源金融终端：图表、量化研究与 AI Agent**

模块化的桌面金融终端，在用户本地计算机运行，数据不经第三方服务器。由 Chart、Quant、Agent、Market、Developer 五个官方模块组成，模块间通过公开契约互操作，官方与第三方模块使用同一接口。图表支持多种类型与 Python 指标，Quant 提供因子测试、多市场回测（Rust 引擎，8 种市场规则）与组合配置，Agent 可通过 MCP 接入模型并使用与用户相同的操作。当前支持 Windows x64，macOS Apple Silicon 处于 Discord 社区测试阶段。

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

- 模块化架构：官方与第三方模块使用同一公开契约
- Rust 回测引擎覆盖 8 种市场规则集，含费用、印花税、资金费率等成本模型
- Agent 与用户使用相同操作，外部工具可经 MCP 接入同一工作区
- 数据源直连本地存储，提供免费数据源开箱可用

## 适用场景

- 在本地完成加密货币与股票的图表分析与盯盘
- 测试量化因子并对策略做参数扫描与滚动验证
- 让 AI Agent 代为取数、建图、写指标或跑回测
- 编写自定义模块或 Python 指标扩展终端功能

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L22: **A financial terminal that runs on your own computer, and is open all the way down.**
> L34: - **People and AI use the same actions.** Whatever you can do in the interface, the AI can do too, and external AI 
> L55: **Agent: an AI that understands your workspace.** Connect the model you choose; it works with the same tools you do

## 星数曲线

```mermaid
xychart-beta
    title "TalyxTerminal/TalyxTerminal 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 115 --> 481
    line [145, 160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318, 323, 332, 353, 360, 376, 384, 392, 404, 412, 421, 426, 433, 441, 445, 451]
```

2026-12-03 145 → 2027-01-01 451（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69f2fae618b9` · [字段定义](../../DATASET.md)*
