# Han-1413141/dsh-cost-meter

⭐ 851 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**为 DeepSeek Harness 用户提供会话与模型的成本、令牌用量与额度追踪**

以 DSH 插件形式提供的成本追踪面板：按会话、模型与调用记录成本与令牌用量，提供统计趋势、排行、缓存命中率与热力图，并聚合各订阅计划的额度窗口与账户余额，可将 API 费用与 Plan 等价值分开显示。支持自定义预算与峰谷时段提醒、费率编辑与多提供方定价同步，提供中英文界面、明暗主题与移动端布局。要求 Node.js ≥ 20 与 pnpm，通过 dsh plugin 命令或 Windows PowerShell 安装器安装。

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

- 按会话/模型/调用粒度记录成本与令牌，含 parent/subagent 成本归属
- 聚合 Codex、Claude、GLM、Kimi 等多计划额度与余额，区分 API 费用与 Plan 等价值
- 日/月/累计/自定义预算与峰谷时段变更提醒
- 中英文双语界面、明暗主题与移动端布局

## 适用场景

- 追踪 DeepSeek Harness 会话的 API 开销与令牌用量
- 管理多个提供方的订阅额度窗口与余额
- 为团队或个人设置预算并在峰谷切换前收到提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge
> L25: The plugin requires **Node.js ≥ 20** and pnpm available to DSH. It supports DSH 0.2.x starting at 0.2.0-rc.1, plus 

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 693 --> 865
    line [707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 815, 822, 825, 851]
```

2026-11-17 707 → 2026-12-16 851（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1b7a836fd9d6` · [字段定义](../../DATASET.md)*
