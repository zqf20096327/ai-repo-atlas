# Han-1413141/dsh-cost-meter

⭐ 794 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DSH 插件：追踪会话与模型的成本、令牌与配额**

DeepSeek Harness（DSH）的成本追踪插件，按会话、模型和调用记录费用与令牌用量，聚合显示账户余额、订阅配额与预算，并区分 API 计费与 Plan 等价费用。支持多提供商定价同步、峰谷时段提醒、侧边栏与输入区显示配置、统计导出与历史导入，提供中英双语界面。安装需 Node.js ≥20、DSH 0.2.0+ 与 pnpm，以 dsh plugin 命令或 Windows 安装脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话/模型/调用粒度追踪成本与令牌用量，含父子 subagent 成本归因
- 聚合 Codex/ChatGPT、Claude、GLM、Kimi 等多计划配额与余额显示
- 支持日/月/累计预算与峰谷时段提醒，可同步 DeepSeek 官方价格与 OpenRouter 目录
- 中英双语界面，支持深色主题与移动端布局

## 适用场景

- 使用 DSH 时追踪每次会话和模型的 API 花费
- 统一查看各提供商的订阅配额与账户余额
- 设置预算和峰谷时段提醒以控制用量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 490 --> 821
    line [596, 517, 650, 669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794]
```

2026-11-02 596 → 2026-12-05 794（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a66e71762685` · [字段定义](../../DATASET.md)*
