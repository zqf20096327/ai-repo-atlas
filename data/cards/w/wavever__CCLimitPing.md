# wavever/CCLimitPing

⭐ 60 · Go · MIT · 推送 2026-11-15 · [GitHub](https://github.com/wavever/CCLimitPing) · 个人维护 · 中文 README

**为 Claude Code/Codex 用户在限额窗口重置瞬间自动触发新窗口的 CLI 工具**

CCLimitPing 是一个 Go 编写的单二进制 CLI 工具：由于订阅的 5 小时限额窗口只在发送首个计费请求时启动，该工具在窗口重置后自动向 Claude Code 与 Codex 发送触发请求，使前后窗口背靠背衔接。通过官方 CLI 执行触发，CLI hooks 检测活动会话避免打断；提供用量与费用统计（读取本地会话记录）、Codex 重置积分与 Claude 重置卡列表及可选 auto_redeem、后台值守与自动续写任务（Unix PTY）。使用现有登录凭据，无需新授权。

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

- 窗口重置后经官方 CLI 自动 ping，启动下一个 5h 窗口
- CLI hooks 检测活动会话，不打断正在使用的用户
- 从本地会话转录统计今日/本周/本月 token 与费用
- 列出 Codex reset credits 与 Claude reset cards，可选 auto_redeem

## 适用场景

- 让 Claude Code / Codex 订阅的 5h 限额窗口首尾衔接不留空档
- 后台值守并在限额恢复后自动继续未完成的任务
- 查看今日/本周/本月的 token 用量与费用

## 场景标签

 · 领域:开发者工具/AI 编程助手辅助

## 证据(README 行号)

> L6:  <code>limitping</code> starts your next rate-limit window the instant the last one resets — automatically.
> L40: - ⏱️ **Back-to-back windows** — pings each provider right after reset, via the official CLI.
> L47: |Provider|Read usage (zero-quota)|Trigger|Auth|

## 星数曲线

```mermaid
xychart-beta
    title "wavever/CCLimitPing 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 55 --> 61
    line [56, 57, 58, 60, 56, 60, 60]
```

2026-10-28 56 → 2026-11-30 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7226cbcaac83` · [字段定义](../../DATASET.md)*
