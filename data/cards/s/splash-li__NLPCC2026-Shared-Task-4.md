# splash-li/NLPCC2026-Shared-Task-4

⭐ 11 · Python · 推送 2026-12-01 · [GitHub](https://github.com/splash-li/NLPCC2026-Shared-Task-4) · [官网](https://splash-li.github.io/NLPCC2026-Shared-Task-4/) · 组织维护 · 中文 README

**面向 LLM 投资代理的中文 ETF 评测基准（NLPCC 2026 共享任务 4）**

NLPCC 2026 共享任务 4 的官方仓库：提供 CN-Buzz2Portfolio 基准的论文、数据集、DataLoader 与入门套件。任务让基于 LLM 的投资顾问代理读取每日金融热点新闻与历史价格，在回测环境下自主生成 ETF 池的每日再平衡权重指令，经标准化回测引擎（0.01% 交易摩擦成本）评估 Sharpe 比率、累计收益与最大回撤。含宏观配置（约 11 只 ETF）与行业轮动（16 只 ETF）两条赛道。竞赛已结束并公布最终排名，数据仅限非商业学术评测使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2024 训练集、2025 公开 A 板与 2026 隐藏 B 板三段式评测数据划分
- 标准化日频回测引擎，计入 0.01% 交易摩擦成本
- 宏观资产配置与行业轮动两条赛道，最终排名以 Sharpe 比率计
- 数据集、DataLoader 与 Starter Kit 已发布，附中英文使用指南

## 适用场景

- 为中文 ETF 市场开发与训练 LLM 投资代理并做回测评测
- 复现 CPA 基线或对比不同 LLM 的资产配置表现
- 研究新闻信号到组合决策的推理与去噪方法

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L56: This task evaluates the ability of LLM-based Investment Advisor Agents to perform complex reasoning and quantitativ
> L71: * **Dataset and DataLoader**: The Dataset, corresponding DataLoader, and Starter Kit are now **officially released*

## 星数曲线

```mermaid
xychart-beta
    title "splash-li/NLPCC2026-Shared-Task-4 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5fd7accd09ca` · [字段定义](../../DATASET.md)*
