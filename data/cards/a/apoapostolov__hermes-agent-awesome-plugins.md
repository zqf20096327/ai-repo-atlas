# apoapostolov/hermes-agent-awesome-plugins

⭐ 65 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面与 CLI 提供 27 个可安装插件的插件包**

面向 Hermes Desktop/CLI 用户的插件集合，含 27 个插件（25 个有 public 版）：统一提供商配额显示、停顿工具控制、推理与迭代预算、会话外观、会话固定、RSS 阅读器、记忆审批队列、Windows 无障碍操作等。分 personal 与 public 两棵树：personal 版可触及桌面应用内部（DOM、应用键、桥接调用），更新可能失效；public 版保持在插件 SDK 契约内。插件以 SHA 锁定的 pack（hermes-pack.yaml，21 个）分发，MIT 许可。更新后需重启 Hermes Desktop。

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

- 27 个插件，21 个由 hermes-pack.yaml SHA 锁定分发
- Provider Status 显示 Claude Pro/Max 配额及 17 家提供商配额与轮换
- personal 与 public 双树：SDK 契约内版本与深入应用内部版本
- Memory Review 以复选框分批审批记忆写入

## 适用场景

- 在 Hermes 桌面端统一监控多家 LLM 提供商的配额并自动轮换
- 管理长会话的排队消息与迭代预算
- 通过审批队列审查 agent 的记忆写入
- 在 Hermes 内阅读 RSS 订阅源

## 场景标签

`Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L62: **public/** is the catalog edition. These builds stay inside the Hermes plugin SDK (`ctx.register*`, `host.state` /

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 49 --> 66
    line [50, 51, 52, 53, 54, 56, 57, 58, 59, 60, 62, 63, 64, 65, 65]
```

2026-11-08 50 → 2026-12-08 65（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ff094516b6e2` · [字段定义](../../DATASET.md)*
