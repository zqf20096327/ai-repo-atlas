# fitchmultz/pi-cursor-sdk

⭐ 358 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**让 Pi 调用 Cursor agent 的扩展：本地或云端运行**

一个 Pi 扩展（npm 包），把 Cursor agent 接入 Pi 会话：本地模式下 agent 在当前 checkout 工作、向 Cursor 发送模型请求，并可通过桥接调用 Pi 扩展工具；也可切换到 Cursor Cloud 在远程分支工作并提交 PR。提供 plan/agent 模式切换、fast 模式、工具共享检查、用量查看、会话恢复与本地 agent 清理等命令。需要 Pi 1.9+、Node.js 26.13.1+ 与 Cursor SDK API key；Apple Silicon macOS 与 Linux 经测试，Windows 为尽力支持。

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

- 本地 Cursor agent 通过桥接调用 Pi 扩展工具
- /cursor-runtime cloud 切换云端运行，可 commit/push/开 PR
- 支持上下文窗口、thinking 级别与 fast 模式选择
- 会话重开后可重连或从 transcript 重建本地 agent

## 适用场景

- 在 Pi 里直接让 Cursor agent 审查本地代码改动
- 让 agent 在 Cursor Cloud 远程分支上工作并开 PR
- 统一查看 Cursor 的计费用量估算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run a Cursor agent from Pi. By default, the agent works in your local checkout, sends model requests to Cursor, and 
> L5: A local Cursor agent connects to Pi, uses Cursor tools, and calls Pi extension tools through a bridge.

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-27", "2026-12-31"]
    y-axis "stars" 355 --> 359
    line [356, 357, 358, 358]
```

2026-12-02 356 → 2026-12-31 358（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0b8bac8ed959` · [字段定义](../../DATASET.md)*
