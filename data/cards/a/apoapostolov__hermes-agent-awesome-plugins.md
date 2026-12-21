# apoapostolov/hermes-agent-awesome-plugins

⭐ 68 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面版与 CLI 提供的 27 个插件包**

面向 Hermes Agent 桌面版与 CLI 用户的可安装插件包，含 27 个插件（21 个钉定在 hermes-pack.yaml）。功能覆盖提供商配额状态栏、卡住工具控制、推理与迭代预算、会话外观/置顶/滚动、记忆审批队列、RSS 阅读器等。分 personal/（深度改动桌面内部，可能随桌面更新失效）与 public/（遵守插件 SDK 契约）两棵树，SHA 钉定以保证可复现安装。Python 与 JavaScript 编写，MIT 许可。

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

- Provider Status 状态栏显示 17+ 提供商的配额用量/剩余与轮换
- personal/ 与 public/ 双树：SDK 契约内版本与深度定制版本
- hermes-pack.yaml 钉定 21 个插件，版本 1.27.53
- Memory Review 以对话框 Approve/Reject 审批记忆写入

## 适用场景

- 为 Hermes Agent 桌面版统一查看各提供商配额并自动轮换
- 管理长会话：置顶、重命名、切换滚动与队列提示
- 审批 agent 的记忆写入并回顾已存记忆
- 通过 RSS Reader 在 agent 环境中阅读订阅源

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L9:  Type: Plugin pack
> L50: **personal/** is the full-featured edition I run. These builds may reach into Hermes Desktop internals: app DOM, pe

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-21"]
    y-axis "stars" 55 --> 69
    line [56, 57, 58, 59, 60, 62, 63, 64, 65, 68, 67, 68, 68]
```

2026-11-22 56 → 2026-12-21 68（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5f0e8e489ec2` · [字段定义](../../DATASET.md)*
