# TalyxTerminal/TalyxTerminal

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TalyxTerminal/TalyxTerminal) · 个人维护 · 中文 README

**本地运行的模块化开源金融终端：图表、量化研究与 AI 代理**

在本地电脑运行的金融终端，采用薄平台加模块的架构：Chart 提供多种图表类型与 Python 编写指标；Quant 提供信号检验、策略回测与组合配置，使用 Rust 编译的策略引擎覆盖 8 种市场规则；Agent 模块可连接用户选择的模型，通过 MCP 让外部 AI 工具接入同一工作区；Market 模块聚合免费行情与财报数据源，数据存储在本地。仅官方支持 Windows x64 安装包，macOS Apple Silicon 处于 Discord 社区内测阶段。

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

- 模块化架构：官方模块与第三方模块使用相同的公开契约
- Agent 模块与人使用相同操作，支持 MCP 外部接入、权限确认与逐次撤销
- Rust 策略引擎覆盖 8 种市场规则集，含 tick 级执行与前视检查
- 数据直接从数据源获取并本地存储，不经过项目服务器

## 适用场景

- 在本地看盘与研究加密货币、美股、A股等市场行情
- 对策略进行参数扫描与滚动验证回测
- 让 AI 代理按计划执行盘前简报、告警触发等任务
- 开发自己的数据源或指标模块接入终端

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 131 --> 480
    line [160, 172, 180, 190, 209, 224, 240, 251, 256, 287, 318, 323, 332, 353, 360, 376, 384, 392, 404, 412, 421, 426, 433, 441, 445, 451, 451]
```

2026-12-04 160 → 2027-01-02 451（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f8d664077465` · [字段定义](../../DATASET.md)*
