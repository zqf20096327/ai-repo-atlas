# apoapostolov/hermes-agent-awesome-plugins

⭐ 69 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面/CLI 提供的 27 个插件包**

面向 Hermes Agent 桌面版与 CLI 用户的插件合集：统一显示各模型供应商配额、中断工具控制、推理与迭代预算、会话外观与置顶、记忆写入审批、RSS 阅读器等。仓库分 personal 与 public 两棵树：personal 版可触达桌面内部接口，public 版遵循 Hermes 插件 SDK 并可入目录。二十一个插件由 hermes-pack.yaml 锁定，六个需单独安装。以 Python 与 JavaScript 编写，MIT 许可，通过 hermes plugins install 命令安装。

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

- 27 个插件，25 个有 public 目录版
- Provider Status 显示 17 家供应商配额与多账户轮换
- personal/public 双树：SDK 内版与触达桌面内部版
- hermes-pack.yaml 锁定 21 个插件的 SHA 版本

## 适用场景

- 在状态栏统一查看各模型供应商的配额与用量
- 审批 Agent 的记忆写入操作
- 给 Hermes 会话添加 RSS 阅读与队列管理功能

## 场景标签

`AI 助手` `Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L53: **public/** is the catalog edition. These builds stay inside the Hermes plugin SDK (`ctx.register*`, `host.state` /

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 55 --> 70
    line [56, 57, 58, 59, 60, 62, 63, 64, 65, 68, 67, 68, 69, 69]
```

2026-11-24 56 → 2026-12-23 69（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6c794aca7c57` · [字段定义](../../DATASET.md)*
