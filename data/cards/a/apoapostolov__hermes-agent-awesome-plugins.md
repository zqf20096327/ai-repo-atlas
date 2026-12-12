# apoapostolov/hermes-agent-awesome-plugins

⭐ 67 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**Hermes Agent 桌面/CLI 的插件包：配额、会话与记忆管理**

面向 Hermes Desktop 与 CLI 用户的可安装插件集合，共 27 个插件（25 个有公开目录版）。功能覆盖多提供商配额显示与轮换、卡住工具控制、推理与迭代预算、会话外观与置顶、记忆写入审批、RSS 阅读器、电台播放与 Windows 无障碍操作等。分 personal（可深入桌面内部，桌面更新可能失效）与 public（遵循插件 SDK 约定）两棵目录树，通过 hermes plugins install 安装，hermes-pack.yaml 以 SHA 钉定 21 个插件。MIT 许可。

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

- 27 个插件，21 个由 hermes-pack.yaml 钉定，支持按 URL 单独安装
- Provider Status 显示 17 家提供商配额并支持多账户轮换
- personal/public 双目录树：public 版遵循 Hermes 插件 SDK 约定
- Memory Review 对记忆写入提供 Approve/Reject 审批队列

## 适用场景

- 在 Hermes 桌面端统一查看与轮换多家模型提供商配额
- 为长会话设置迭代与推理预算并监控每轮用量
- 审批 agent 的记忆写入，控制自动更改
- 用 RSS Reader 和电台插件扩展桌面端信息流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Type: Plugin pack
> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L95: |Jev Routing · public|Per-turn model routing from TypeSafe Jev. The listed edition rewrites the model and the reaso

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 51 --> 69
    line [52, 53, 54, 56, 57, 58, 59, 60, 62, 63, 64, 65, 68, 67, 67]
```

2026-11-13 52 → 2026-12-12 67（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3d3da7e70b01` · [字段定义](../../DATASET.md)*
