# apoapostolov/hermes-agent-awesome-plugins

⭐ 73 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护 · 中文 README

**为 Hermes Agent 提供的 28 个插件包：配额、记忆、会话等管理**

面向 Hermes Desktop 与 CLI 的可安装插件包，含 28 个插件（21 个由 hermes-pack.yaml 固定 SHA 版本）。功能覆盖统一的多 provider 配额显示与密钥轮换、停滞工具控制、推理与迭代预算、会话外观与固定、记忆写入审批、RSS 阅读器、Windows 应用无头操作等。分 personal/（深入 Desktop 内部，Desktop 更新可能失效）与 public/（遵循插件 SDK 约束）两棵源码树，以 Python 和 JavaScript 编写，MIT 许可。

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

- 统一显示 DeepSeek、GLM、Kimi、OpenRouter 等多个 provider 的配额并支持多密钥轮换
- 记忆写入采用分期暂存并需人工 Approve/Reject
- personal 与 public 双树：SDK 内构建与深入 Desktop 内部构建分开维护
- hermes-pack.yaml 以 SHA 固定 21 个插件版本，可复现安装

## 适用场景

- 在状态栏监控多个 LLM provider 的配额用量并自动轮换密钥
- 审批 agent 的记忆写入以控制长期记忆内容
- 为长会话设置推理与迭代预算并查看每轮统计
- 通过 Hermes 的 RSS 阅读器插件订阅信息源

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L9:  Type: Plugin pack
> L75: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 58 --> 74
    line [59, 60, 62, 63, 64, 65, 68, 67, 68, 69, 71, 73, 73]
```

2026-11-29 59 → 2026-12-28 73（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `59d2d849bc21` · [字段定义](../../DATASET.md)*
