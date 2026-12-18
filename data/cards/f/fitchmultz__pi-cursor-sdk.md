# fitchmultz/pi-cursor-sdk

⭐ 357 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**在 Pi 中运行 Cursor agent 的扩展：本地或云上执行**

pi-cursor-sdk 是 Pi 的扩展包，让用户在 Pi 会话中运行 Cursor agent。默认本地模式：agent 在用户的本地代码检出中工作，将模型请求发送给 Cursor，并通过桥接调用 Pi 扩展工具；可切换到 Cursor Cloud 在远程分支工作并提交、推送、开 PR。提供 /model、/cursor-mode、/cursor-tools、/cursor-usage 等会话命令管理模型切换、计划模式、工具共享与计费估算。需要 Pi 1.9+、Node.js 24.x/26.x 与 Cursor SDK API key；Apple Silicon macOS 与 Linux 经主动测试，Windows 为尽力支持。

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

- 本地运行 Cursor agent 并通过桥接调用 Pi 扩展工具
- Cursor Cloud 模式支持远程分支提交、推送与开 PR
- 提供 plan 模式、fast 模式、上下文窗口与思考级别选择
- 会话恢复：重开会话尝试重连本地 agent，失败则从 transcript 重建

## 适用场景

- 在 Pi 会话中让 Cursor agent 审查本地改动并建议开 PR 前要跑的测试
- 需要在远程分支上由云 agent 提交代码并创建 PR
- 将 Pi 侧自定义工具共享给 Cursor agent 使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run a Cursor agent from Pi. By default, the agent works in your local checkout, sends model requests to Cursor, and 
> L12: pi install npm:pi-cursor-sdk

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-18"]
    y-axis "stars" 352 --> 358
    line [353, 355, 354, 355, 356, 357, 357]
```

2026-11-19 353 → 2026-12-18 357（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2854f8f8f901` · [字段定义](../../DATASET.md)*
