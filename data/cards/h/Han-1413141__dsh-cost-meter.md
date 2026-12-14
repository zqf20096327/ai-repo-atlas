# Han-1413141/dsh-cost-meter

⭐ 822 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供费用、token 用量与配额追踪的插件**

一个 DSH（DeepSeek Harness）插件，按会话、模型与调用记录费用与 token 用量，聚合显示账户余额、订阅配额与预算，区分 API 计费与 Plan 等价额，支持多供应商定价同步、峰谷时段提醒，并可配置侧边栏与输入框显示。提供统计筛选、趋势图、缓存命中率、导出与历史导入功能，中英双语界面与深色主题。安装需 Node.js ≥20 与 pnpm，通过 dsh plugin 命令或 Windows PowerShell 安装脚本部署，安装后需重启 dsh web。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话、模型、调用维度记录费用与 token，含 parent/subagent 成本归属
- 聚合多家供应商余额与订阅配额（五小时/七天/月度用量与重置时间）
- 峰谷计费时段提醒与日/月/累计/自定义预算控制
- 同步 DeepSeek 官方价格与 OpenRouter 目录，可编辑费率与倍率

## 适用场景

- 监控 DeepSeek Harness 各会话的 token 花费与预算
- 统一查看多家订阅计划的配额与重置时间
- 导出并分析历史对话的费用趋势与缓存命中率

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 689 --> 834
    line [701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 815, 822]
```

2026-11-15 701 → 2026-12-14 822（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0683506a9cdc` · [字段定义](../../DATASET.md)*
