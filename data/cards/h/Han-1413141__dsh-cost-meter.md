# Han-1413141/dsh-cost-meter

⭐ 791 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**为 DSH 用户提供会话/模型成本、令牌用量与额度追踪插件**

DeepSeek Harness 的成本追踪插件：按会话、模型和调用记录成本与令牌用量，汇总 API 账单、订阅额度、多服务商余额与自定义预算，提供峰谷计费提醒、缓存命中率统计与用量导出，UI 支持中英双语与明暗主题。以 dsh plugin 形式安装，要求 Node.js ≥ 20 与 DSH 0.2.0+，支持 web 与桌面两种宿主，Windows 另有 PowerShell 安装脚本。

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

- 按会话/模型/调用维度追踪成本与令牌用量，含父子代理成本归因
- 汇总多家服务商订阅额度与余额（Codex、Claude、GLM、Kimi 等）
- 支持日/月/累计/自定义日期预算与峰谷计费提醒
- 可同步 DeepSeek 官方价格与 OpenRouter 目录，汇率与倍数可编辑

## 适用场景

- 追踪我在 DSH 中各会话的 API 花费与令牌消耗
- 在同一界面查看多个服务商的订阅额度和账户余额
- 设置预算并接收峰谷计费切换前的通知

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L13: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge
> L27: dsh plugin --profile web add dsh-cost-meter

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 490 --> 818
    line [588, 596, 517, 650, 669, 676, 679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791]
```

2026-11-01 588 → 2026-12-04 791（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2a29fe56bec7` · [字段定义](../../DATASET.md)*
