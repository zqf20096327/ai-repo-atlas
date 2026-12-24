# Han-1413141/dsh-cost-meter

⭐ 871 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的成本追踪插件：统计费用、token 用量与配额**

以 DSH 插件形式安装的成本计量工具：按会话、模型和调用记录费用与 token 用量，聚合展示多提供商余额、订阅配额与预算，区分 API 计费与 Plan 等效费用，支持高峰/低谷价格提醒、缓存命中率统计、数据导出与历史留存控制，提供中英双语界面。面向 DeepSeek Harness 用户，需 Node.js ≥ 20 与 pnpm，通过 dsh plugin 命令安装。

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

- 按会话、模型、调用维度记录费用与 token 用量，含父/子 agent 成本归属
- 聚合 Codex/ChatGPT、Claude、GLM、Kimi 等多种订阅配额与余额
- 同步 DeepSeek 官方价格与 OpenRouter 目录，支持自定义费率与倍率
- 中日/英双语界面与深色主题，支持移动端布局

## 适用场景

- 监控 DeepSeek Harness 各会话的 API 开销与 token 消耗
- 统一查看多个订阅计划的配额窗口与账户余额
- 设置日/月预算并在价格高峰时段来临前收到提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 739 --> 883
    line [751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 815, 822, 825, 851, 854, 858, 862, 865, 869, 868, 871]
```

2026-11-25 751 → 2026-12-24 871（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `448b83d22930` · [字段定义](../../DATASET.md)*
