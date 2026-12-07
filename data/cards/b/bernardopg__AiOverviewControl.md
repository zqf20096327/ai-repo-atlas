# bernardopg/AiOverviewControl

⭐ 39 · Shell · MIT · 推送 2026-12-03 · [GitHub](https://github.com/bernardopg/AiOverviewControl) · [官网](https://duxlabs.dev/plugins) · 个人维护

**Dux Shell 插件：在状态栏汇总 40+ AI 提供商的额度与用量**

面向 Dux Shell（原 DankMaterialShell）桌面的插件，把各家 AI 提供商分散在仪表盘、CLI 或 API 中的额度、余额、认证状态读取后在状态栏统一显示。按覆盖类型分五类：配额百分比与重置时间、预付余额、本地磁盘遥测（token/成本/模型、七天图表）、仅凭据检查、官方用量页链接；支持自动检测本机已登录与已配置密钥的工具、额度告警通知、桌面钥匙串存密、五种界面语言。要求 Dux Shell 2.0+，经插件商店或归档/git 安装。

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

- 单仪表盘聚合 40+ 提供商的配额、余额、遥测与认证状态
- Detect providers 一键发现本机已配置的工具、登录与 API 密钥
- Claude/Codex/OpenCode 等本地遥测：token、成本、七天图表
- 75/85/95% 或按提供商阈值的桌面通知告警

## 适用场景

- 同时订阅多家 AI 服务，想在状态栏看剩余额度
- 检查本机哪些工具已登录、哪些 API 密钥可用
- 在额度耗尽前收到桌面通知提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: A Dux Shell (formerly DankMaterialShell) plugin that tracks
> L36: different dashboard, CLI, or API. AiOverviewControl reads every provider
> L45: **📊 One dashboard, 40+ providers**

## 星数曲线

```mermaid
xychart-beta
    title "bernardopg/AiOverviewControl 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-07"]
    y-axis "stars" 25 --> 40
    line [26, 32, 34, 37, 38, 37, 39, 39]
```

2026-11-07 26 → 2026-12-07 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fa8e4dfd1b13` · [字段定义](../../DATASET.md)*
