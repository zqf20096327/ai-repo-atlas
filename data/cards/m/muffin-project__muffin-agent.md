# muffin-project/muffin-agent

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/muffin-project/muffin-agent) · 个人维护

**单人运营的持久记忆个人 agent，跨模型/工具/界面保持连续性**

Muffin 是一个由所有者自托管运行的长期个人 agent：将持久语义分为证据、信念、工作、效果、权威五个平面，使历史、未完成事务与权限边界在模型更换、进程重启和新界面间延续。当前提供常驻运行时、CLI、持久记忆、策略/沙箱边界、Telegram 接入与调度。安装通过 bootstrap 脚本或源码 clone 完成，可装为受监管服务并支持原子化更新与回滚。项目处于 source-public/pre-alpha 阶段，README 明确要求暂勿用于真实工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五平面语义架构：evidence/beliefs/work/effects/authority
- 跨模型与界面（CLI、Telegram）共享同一记忆与权限状态
- 扩展机制按 package/capability/grant 控制能力授权
- 安装器自带 Node 22，支持原子更新与回滚

## 适用场景

- 自托管一个跨会话保持记忆与待办的私人 agent
- 通过 Telegram 与 CLI 使用同一个持久 agent
- 在更换底层模型时不丢失历史与未完成事务

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L35: It is meant to be one continuous personal agent whose history, unfinished work,
> L45: > **This is already a real system:** Muffin has a resident runtime, CLI, durable
> L146: **Requirements:** a Linux or macOS machine, and a supported model provider.

## 星数曲线

```mermaid
xychart-beta
    title "muffin-project/muffin-agent 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-22", "2026-11-30", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [34, 35, 34, 34]
```

2026-11-08 34 → 2026-12-08 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c45c84b67032` · [字段定义](../../DATASET.md)*
