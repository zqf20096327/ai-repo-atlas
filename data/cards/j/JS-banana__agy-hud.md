# JS-banana/agy-hud

⭐ 9 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/JS-banana/agy-hud) · 个人维护 · 中文 README

**为 Antigravity CLI 提供零依赖可配置的终端状态栏**

AGY HUD 以 Node.js 22+ 零运行时依赖实现，作为 Antigravity CLI（agy）的自定义状态行运行：实时读取并展示当前激活模型、上下文与用量进度条、5 小时/每周配额重置倒计时、会话费用估算（agy 未提供时按本地费率计算）、Git/Jujutsu 状态以及工具、MCP 调用与 subagent 的实时活动。提供 default/compact/activity 三种布局预设，支持窄终端自适应与英/繁/简中文标签；安装向导会备份现有状态行并支持一键还原，需 agy 版本支持自定义状态行。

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

- 零运行时依赖，仅要求 Node.js 22+，支持一键备份与卸载还原
- 实时展示上下文用量、5h/每周配额倒计时与会话费用估算
- 展示工具、Skills、MCP 调用与 subagent 的实时运行状态
- 三种布局预设，窄终端自动换行适配，标签支持 EN/ZH

## 适用场景

- 长时间使用 agy 时监控上下文与配额剩余情况
- 跟踪编码会话的费用与 token 消耗
- 在终端里同时查看 Git 状态与 agent 工具运行进度

## 场景标签

 · 领域:开发者工具/AI 编码助手生态

## 证据(README 行号)

> L9: AGY HUD is a configurable terminal status line for the Antigravity CLI (`agy`). It keeps your active model, context 
> L19: - **Lightweight & reversible**: Narrow-terminal adaptation, EN/ZH labels, zero runtime dependencies on Node.js 22+,
> L52: Requires **macOS, Linux, or Windows**, **Node.js 22+**, and an **`agy` version that supports custom status lines**.

## 星数曲线

```mermaid
xychart-beta
    title "JS-banana/agy-hud 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-16 9 → 2026-12-20 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `494d00e520b7` · [字段定义](../../DATASET.md)*
