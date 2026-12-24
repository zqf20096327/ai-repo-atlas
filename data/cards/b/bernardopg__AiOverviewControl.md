# bernardopg/AiOverviewControl

⭐ 42 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bernardopg/AiOverviewControl) · [官网](https://duxlabs.dev/plugins) · 个人维护 · 中文 README

**Dux Shell 插件：本地汇总 50+ AI 提供商的配额与用量**

面向 Dux Shell（DankMaterialShell）桌面用户的 AI 用量监控插件：读取本机已有凭据与本地数据，汇总各 AI 提供商的配额、余额、认证状态与 token/成本分析，在状态栏 pill 与仪表盘中统一展示，无需外部服务。通过 Bash 命令从 Dux Shell 插件商店安装；需 Dux Shell 2.0+，DMS 1.6 用户需停留在 1.22.0。凭据仅发送到对应提供商官方 API，密钥可存于桌面 keyring，支持 75/85/95% 桌面通知与五种界面语言。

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

- 50+ 提供商的配额、余额、认证状态统一仪表盘与状态栏 pill
- 一键探测本机已有工具、登录与 API key 并纳入追踪
- 从本地磁盘读取 token、成本与模型分析的七天图表
- 凭据只发送到对应提供商官方 API，密钥可留在桌面 keyring

## 适用场景

- 在桌面上集中查看多个已付费 AI 服务的剩余配额与重置时间
- 为 Claude/Codex 等本地 agent 的 token 与成本做七天用量分析
- 在配额用到 75/85/95% 时收到桌面通知
- 管理本机多个 Claude 账户或 Google 账户的用量卡片

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: A Dux Shell (formerly DankMaterialShell) plugin that tracks
> L8: quota, billing, authentication, and local usage for 50+ AI providers — locally, honestly,
> L45: **📊 One dashboard, 50+ providers**

## 星数曲线

```mermaid
xychart-beta
    title "bernardopg/AiOverviewControl 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 36 --> 43
    line [37, 39, 40, 41, 42, 42]
```

2026-11-25 37 → 2026-12-24 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3cfcb969847a` · [字段定义](../../DATASET.md)*
