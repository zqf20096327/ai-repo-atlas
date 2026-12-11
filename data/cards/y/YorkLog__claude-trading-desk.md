# YorkLog/claude-trading-desk

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/YorkLog/claude-trading-desk) · [官网](https://yorklog.me) · 个人维护 · 中文 README

**跑在 Claude 上的 A 股投研与盘中交易决策系统**

一套由 Python 程序与 Claude 会话分工协作的 A 股短线投研系统：程序负责抓数、清洗、双源对账、风控快核与记账等确定性环节，Claude 通过 5 个 MCP Server（200 多个工具）读取系统数据，产出夜间研判、作战计划与盘中买卖指令；每笔指令、成交与对错入库自动对账打分。要求 Windows、Python 3.12、PostgreSQL 16、Claude 订阅及自行接入的行情数据账号（iFinD 接口未随仓库提供）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP Server、200 多个工具供 Claude 读写系统
- 20 个投研技能包与夜链/哨兵/作战台定时工作流提示词
- 351 个数据库迁移脚本与双源对账、缺口自愈机制
- 演示页可在线回放一个完整交易日，无需安装

## 适用场景

- 复盘与盘中决策全程让 Claude 基于自有数据库给出带出处的判断
- 自建 A 股行情数据底座并对每笔交易指令留账打分
- 参考其程序与 LLM 分工架构搭建自己的 Agent 工作流

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L24: - **Claude 做判断**：研判主线、裁决持仓、盘中决定买什么卖什么，每个判断都要带数据来源和证伪条件。
> L51: |`mcp-servers/`|5 个 MCP Server，200 多个工具，Claude 靠它们读写系统|

## 星数曲线

```mermaid
xychart-beta
    title "YorkLog/claude-trading-desk 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c4380340045e` · [字段定义](../../DATASET.md)*
