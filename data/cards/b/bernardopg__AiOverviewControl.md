# bernardopg/AiOverviewControl

⭐ 43 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bernardopg/AiOverviewControl) · [官网](https://duxlabs.dev/plugins) · 个人维护

**Dux Shell 状态栏插件：汇总 50+ AI 服务商的用量与额度**

为 Dux Shell（原 DankMaterialShell）桌面环境提供的插件，在状态栏集中显示多家 AI 服务商的配额、余额、认证状态与本地遥测数据。所有数据在本机读取：配额来自各服务商官方 API，token/成本/模型分析读取本地磁盘上已有的工具数据。支持检测本机已登录的服务商与 API key、按阈值桌面通知、密钥保存在桌面 keyring 不外显。依赖 Dux Shell 2.0+，默认功能依赖 bash/jq/curl 等命令行工具。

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

- 50+ 服务商的配额、余额、认证状态同屏显示
- 检测本机已有工具、登录凭据与 API key 并一键纳入跟踪
- 本地遥测：token、成本、模型与七天图表，读取本地磁盘数据
- 五种界面语言，包括简体中文

## 适用场景

- 同时使用多家付费 AI 服务时在状态栏查看各家的用量与余额
- 在配额达到 75/85/95% 时收到桌面通知
- 查看本地编码 agent 的 token 消耗与七天成本曲线

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: A Dux Shell (formerly DankMaterialShell) plugin that tracks
> L8: quota, billing, authentication, and local usage for 50+ AI providers — locally, honestly,
> L36: different dashboard, CLI, or API. AiOverviewControl reads every provider

## 星数曲线

```mermaid
xychart-beta
    title "bernardopg/AiOverviewControl 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-27 39 → 2026-12-26 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0c67799bd71f` · [字段定义](../../DATASET.md)*
