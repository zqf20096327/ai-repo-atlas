# apoapostolov/hermes-agent-awesome-plugins

⭐ 68 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面端与 CLI 提供的 27 个插件功能包**

面向 Hermes Agent 用户的一组插件集合，按状态栏、工具与记忆、能力目录、会话侧栏、输入框等类别组织，提供 provider 配额跟踪与密钥轮换、卡住工具中断、推理与迭代预算、会话外观与置顶滚动、记忆写入审批、RSS 阅读器、Windows 无障碍桌面操作等功能。仓库分 personal 与 public 两棵树：personal 可触及 Desktop 内部机制且随 Desktop 更新可能失效；public 版本遵守 Hermes 插件 SDK 契约。通过 hermes plugins install 命令安装，21 个插件由 hermes-pack.yaml 锁定版本。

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

- Provider Status 显示 17 家 provider 的配额并支持多账号与低配额轮换
- personal 与 public 双树：public 遵守插件 SDK 契约并可上架目录
- Memory Review 以复选框暂存记忆写入并逐条审批
- hermes-pack.yaml 对 21 个插件做 SHA 级版本锁定

## 适用场景

- 在状态栏集中查看与轮换各家模型 provider 的配额
- 长会话中控制卡住的工具调用与迭代预算
- 审批 agent 对记忆库的写入
- 在 Hermes 桌面端阅读 RSS 订阅源

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L75: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M
> L89: |Jev Routing · public|Per-turn model routing from TypeSafe Jev. The listed edition rewrites the model and the reaso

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `03e1e0bd570b` · [字段定义](../../DATASET.md)*
