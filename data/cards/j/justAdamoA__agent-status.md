# justAdamoA/agent-status

⭐ 5 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/justAdamoA/agent-status) · [官网](macos,swift,swiftui,ai-agents,codex,claude-code,menubar,developer-tools) · 个人维护

**悬浮于 macOS 桌面的 4 色状态灯，显示 AI 编码代理运行状态**

纯 Swift 编写的原生 macOS 悬浮小组件，通过 4 盏灯显示 AI 编码代理的五种状态：运行中、完成、失败、等待回答、等待审批；点击灯或通知可跳转到触发事件的终端标签页/面板（支持 iTerm2 与 tmux 精确跳转）。通过私有 Unix socket 本地通信，无网络端口与遥测，多代理多标签会话独立跟踪。安装时仅为本机已检测到的代理自动配置钩子，Claude Code 钩子需显式选择启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 色灯映射代理五种状态，含悬停实时计时
- 点击跳转至触发事件的 iTerm2/tmux 标签页
- 纯 Swift 原生实现，零依赖，本地 Unix socket 通信
- 支持多代理并行会话的独立跟踪与计数徽标

## 适用场景

- 同时运行多个 AI 编码代理时，不用切回终端即可获知完成/失败
- 代理请求审批或提问时及时收到提醒并跳转处理
- 需要本地化、无遥测的代理状态监控方案

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3:  Always-on-top macOS status lights for AI coding agents.
> L5:  Know when any agent finishes, fails, asks a question, or needs approval — without alt-tabbing back to your terminal
> L64: - **100% local & fail-open** — communicates over a private Unix socket (`0600`), no network ports, no telemetry, ne

## 星数曲线

```mermaid
xychart-beta
    title "justAdamoA/agent-status 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5]
```

2026-12-19 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7e985bac6e7` · [字段定义](../../DATASET.md)*
