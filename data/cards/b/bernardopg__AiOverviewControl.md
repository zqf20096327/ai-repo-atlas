# bernardopg/AiOverviewControl

⭐ 41 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bernardopg/AiOverviewControl) · [官网](https://duxlabs.dev/plugins) · 个人维护

**Dux Shell 插件：本机聚合 50+ AI 服务商的用量与余额**

面向 Dux Shell（原 DankMaterialShell）用户的桌面状态栏插件：在单台机器上本地读取各 AI 服务商的配额、余额、认证状态与本地遥测，汇总到一个面板与状态栏 pill。机制包括扫描本机已有的工具、登录与 API key 一键纳入跟踪、读取磁盘上 Claude/Codex 等工具的本地数据生成 token/成本/七天图表、按阈值桌面通知。限制：要求 Dux Shell 2.0+（DMS 1.6 需停留在 1.22.0），认证类服务商只显示凭据状态而无用量数字，凭据仅发送到对应服务商官方 API。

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

- 单个面板聚合 50+ AI 服务商的配额、余额、遥测与认证状态
- Detect providers 扫描本机已有的工具、登录与 API key 一键跟踪
- 本地遥测：从磁盘读取 token、成本、模型与七天用量图表
- 支持五种界面语言（含简体中文）与 75/85/95% 阈值通知

## 适用场景

- 在一个状态栏里同时查看多个付费 AI 服务的配额与余额
- 管理同一服务商的多个账号或多个 API key 的用量
- 在用量接近上限时收到桌面提醒并定位到对应服务商卡片

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L7: A Dux Shell (formerly DankMaterialShell) plugin that tracks
> L36: different dashboard, CLI, or API. AiOverviewControl reads every provider

## 星数曲线

```mermaid
xychart-beta
    title "bernardopg/AiOverviewControl 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-17", "2026-12-19", "2026-12-22"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-11-23 37 → 2026-12-22 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7a4b2dbdc34a` · [字段定义](../../DATASET.md)*
