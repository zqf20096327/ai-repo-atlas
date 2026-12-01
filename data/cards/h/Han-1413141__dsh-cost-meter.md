# Han-1413141/dsh-cost-meter

⭐ 771 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的成本追踪插件：会话/模型费用与配额**

面向 DeepSeek Harness（DSH）的插件，按会话、模型与调用追踪成本与 token 用量，聚合账户余额、订阅配额与预算，区分 API 费用与 Plan 等价费用，支持多提供商定价、峰谷提醒、中英双语界面与深色主题。安装要求 Node.js ≥20、DSH ≥0.2.0 与 pnpm；提供 dsh plugin 命令安装、固定 Git 标签安装与 Windows PowerShell 安装器；桌面端使用自带 CLI 与 desktop profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话/模型/调用追踪成本与 token，含父子 agent 成本归属
- 聚合 Codex/ChatGPT、Claude、GLM、Kimi 等订阅配额与多账户余额
- 峰谷计价提醒、日/月/累计预算与系统通知
- 中英双语 UI、深色主题与移动端布局

## 适用场景

- 追踪 DeepSeek Harness 各会话和模型的花费与 token 用量
- 为 API 用量设置每日/每月预算并在峰谷切换前收到提醒
- 集中查看多个模型订阅计划的配额与账户余额

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 25 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 492 --> 796
    line [564, 576, 583, 588, 596, 517, 650, 669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 771]
```

2026-10-29 564 → 2026-12-01 771（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `45ad434ca274` · [字段定义](../../DATASET.md)*
