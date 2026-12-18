# apoapostolov/hermes-agent-awesome-plugins

⭐ 68 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面与 CLI 提供 27 个插件的扩展包**

面向 Hermes Desktop/CLI 用户的插件合集，分 personal（可深入应用内部）与 public（遵循插件 SDK 约束、可进入目录）两个目录。功能覆盖：provider 配额显示与密钥轮换、迭代与推理预算计量、会话外观/置顶/滚动/重命名、记忆写入审批队列、RSS 阅读器、Windows 无障碍操作工具、模型路由等。21 个插件由 hermes-pack.yaml 固定 SHA，通过 hermes plugins install 安装，更新后需重启桌面端。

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

- Provider Status 状态栏显示多家 provider 配额、多账号与低配额自动轮换
- personal 与 public 双目录：后者保持在插件 SDK 内并可被目录收录
- hermes-pack.yaml 固定 21 个插件的版本，可复现安装
- 覆盖会话管理、记忆审批、RSS、模型路由等约 27 个插件

## 适用场景

- 在 Hermes Desktop 状态栏集中监控各 LLM provider 配额与密钥轮换
- 对 agent 的记忆写入做逐条审批
- 管理长会话的外观、置顶与排队提示词
- 通过 Windows 无障碍树让 agent 操作桌面应用

## 场景标签

`模型网关` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L71: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M
> L48: **personal/** is the full-featured edition I run. These builds may reach into Hermes Desktop internals: app DOM, pe

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 53 --> 69
    line [54, 56, 57, 58, 59, 60, 62, 63, 64, 65, 68, 67, 67]
```

2026-11-19 54 → 2026-12-18 67（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `701c96198068` · [字段定义](../../DATASET.md)*
