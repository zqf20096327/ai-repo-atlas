# Han-1413141/dsh-cost-meter

⭐ 764 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**为 DeepSeek Harness 用户提供会话与模型的成本、token 与额度追踪插件**

作为 DSH（DeepSeek Harness）的插件运行，按会话、模型与调用记录成本和 token 用量，并汇总各服务商账户余额、订阅额度与预算。机制上提供多服务商定价同步（DeepSeek 官方价与 OpenRouter 目录）、峰谷时段计费与提醒、父/子 agent 成本归属、缓存命中率与 token 热力图统计、数据导出与本地保留控制。界面支持中英双语与深色主题。安装要求 Node.js ≥ 20、DSH 0.2.0+ 与 pnpm，桌面端另有 PowerShell 安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话/模型/调用维度追踪成本与 token，含父/子 agent 成本归属
- 峰谷计费时段提醒与日/月/累计预算控制
- 同步 DeepSeek 官方价格与 OpenRouter 目录，支持自定义费率与倍率
- 中英双语 UI，统计图表与数据导出

## 适用场景

- 在使用 DeepSeek Harness 时按会话监控 API 花费与 token 用量
- 为多个订阅计划（Codex/ChatGPT、Claude、GLM、Kimi 等）统一查看额度与余额
- 设置预算上限并在峰谷计费切换前收到提醒
- 导出会话成本数据做趋势与排名分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 26 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 493 --> 788
    line [541, 555, 564, 576, 583, 588, 596, 517, 650, 669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 764]
```

2026-10-27 541 → 2026-11-29 764（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `52223b0e59c0` · [字段定义](../../DATASET.md)*
