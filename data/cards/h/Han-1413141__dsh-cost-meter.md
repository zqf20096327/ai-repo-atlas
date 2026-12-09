# Han-1413141/dsh-cost-meter

⭐ 804 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DSH 的费用追踪插件：会话/模型成本、Token 用量与配额**

DeepSeek Harness（DSH）的插件，按会话、模型和调用记录费用与 Token 用量，展示账户余额、订阅配额与预算，将 API 支出与 Plan 等价值分开统计；支持多 provider 价格匹配与峰/谷计费提醒，提供侧边栏与输入区可配置显示，中英双语界面。安装方式为 dsh plugin 命令或 Windows PowerShell 安装脚本，要求 Node.js ≥ 20、DSH 0.2.0+ 与 pnpm。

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

- 按会话/模型/调用追踪成本与 Token，含父子子代理费用归属
- 聚合 Codex、Claude、GLM、Kimi 等多平台订阅配额与余额
- 支持峰/谷计费时段、预算阈值与系统通知提醒
- 统计导出、缓存命中率、Token 热力图与中英双语界面

## 适用场景

- 追踪我在 DeepSeek Harness 中每个会话的 API 花费
- 把各家订阅配额和余额放在一处查看剩余额度
- 设置日/月预算并在峰谷计费切换前收到通知

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 656 --> 817
    line [669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804]
```

2026-11-10 669 → 2026-12-09 804（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c5cbcd9066cd` · [字段定义](../../DATASET.md)*
