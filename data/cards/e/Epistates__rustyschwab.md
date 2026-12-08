# Epistates/rustyschwab

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Epistates/rustyschwab) · [官网](https://docs.rs/rustyschwab) · 个人维护

**面向自动化策略与 LLM agent 的非官方嘉信理财交易 SDK 与 MCP server**

为 Charles Schwab Trader API 提供非官方的 Rust SDK、Python 包与 MCP server，供自动化策略和真实下单的 LLM agent 使用。关键机制包括：订单提交前先写入日志、最多发送一次；风险限额、日亏损停机、操作员停机与 dead-man switch 由 SDK/服务端在策略之外强制执行；MCP 提供带按主体策略、审批与 paper 模式的 40 个工具；本地确定性 paper venue（SQLite），回测/模拟/实盘共用同一策略代码。维护者 1 人，Python 包尚未发布到 PyPI，且无实盘账户运行记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 订单最多发送一次：提交前日志化，超时变为 SubmissionUnknown 而非重试
- MCP server 提供 40 个工具，带按主体策略、审批与 paper 模式
- 确定性 paper venue（SQLite），回测、paper 与实盘共用同一策略
- 终端 dashboard 展示每次工具调用与模型理由，可批准/委托/停止

## 适用场景

- 让 LLM agent 通过受策略约束的 MCP 工具下单交易
- 用同一份 Python 策略代码跑回测、模拟与实盘
- 在 SDK 层强制执行风险限额与日亏损停机，而非依赖策略代码

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: An unofficial Rust SDK, Python package and MCP server for the Charles Schwab Trader and Market Data APIs, built for 
> L16: |`rustyschwab-mcp`|LLM agents: an MCP server with 40 tools over the SDK, behind per-principal policy, approvals and

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/rustyschwab 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `815bd113bc75` · [字段定义](../../DATASET.md)*
