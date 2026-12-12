# Han-1413141/dsh-cost-meter

⭐ 815 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的用量计费插件：会话成本、token 与配额跟踪**

作为 DeepSeek Harness 的插件运行，按会话、模型和调用记录成本与 token 用量，支持多服务商定价同步、峰谷计费时段提醒、日/月/自定义预算，以及余额与订阅配额卡片展示，可将 API 计费与套餐等价值分开统计。安装方式为 dsh 插件命令或 Windows PowerShell 安装脚本，要求 Node.js ≥ 20 与 pnpm，支持 DSH 0.2.x 与 0.3.0-alpha。提供中英双语界面、深色主题与移动端布局。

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

- 按会话/模型/调用记录成本与 token，含父/子 agent 成本归因
- 峰谷计费时段提醒与日/月/累计/自定义预算控制
- 同步 DeepSeek 官方价格与 OpenRouter 目录，多服务商定价与倍率编辑
- 统计趋势、排名、缓存命中率、token 热力图与导出

## 适用场景

- 跟踪使用 DeepSeek Harness 时的每会话模型成本与 token 用量
- 设置预算上限并在峰谷计费切换前收到提醒
- 在一个面板查看多家服务商余额与套餐配额余量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge
> L25: The plugin requires **Node.js ≥ 20** and pnpm available to DSH. It supports DSH 0.2.x starting at 0.2.0-rc.1 and DS

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 674 --> 823
    line [686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 811]
```

2026-11-13 686 → 2026-12-12 811（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `983e043397e7` · [字段定义](../../DATASET.md)*
