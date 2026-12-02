# Han-1413141/dsh-cost-meter

⭐ 774 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的费用与配额跟踪插件**

以 DSH 插件形式运行的成本计量工具：按会话、模型与调用记录费用与 token 用量，聚合显示多提供商账户余额、订阅配额与预算，区分 API 计费与 Plan 等效费用；支持费率编辑、峰谷时段提醒、统计导出与历史导入，提供中英双语界面。需要 Node.js ≥ 20 与 DSH 0.2.0 以上版本，通过 dsh plugin 命令或 Windows 安装脚本安装。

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

- 按会话/模型/调用粒度记录费用与 token，含父子 subagent 成本归因
- 聚合多提供商订阅配额与余额，区分 API 费用与 Plan 等效费用
- 峰谷时段费率分层与切换前弹窗/系统通知
- 预算控制（日/月/累计/自定义日期）与统计导出

## 适用场景

- 跟踪多个 DeepSeek 相关账户的余额与订阅配额
- 为 LLM 用量设置日/月预算并接收超支前提醒
- 导出会话费用统计用于对账或复盘

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge
> L24: Requires **Node.js ≥ 20, DSH 0.2.0 or later**, and pnpm available to DSH. See host compatibility.
> L56: - **Conversation and call costs**: Cost entries in the composer, header and each turn. Inspect rates, tokens, recor

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 492 --> 799
    line [576, 583, 588, 596, 517, 650, 669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774]
```

2026-10-30 576 → 2026-12-02 774（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `067887b2b011` · [字段定义](../../DATASET.md)*
