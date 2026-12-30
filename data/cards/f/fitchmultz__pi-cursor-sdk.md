# fitchmultz/pi-cursor-sdk

⭐ 358 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**Pi 扩展：在 Pi 中运行 Cursor agent，本地或云端**

pi-cursor-sdk 是 Pi 的扩展包，让用户从 Pi 会话中运行 Cursor agent：默认在本地代码检出中工作，模型请求发送至 Cursor，并通过桥接调用 Pi 扩展工具；可切换到 Cursor Cloud 在远程分支工作并打开 pull request。提供 plan/agent 模式切换、模型选择、用量估算、会话恢复与本地 agent 清理等命令。需要 Pi 1.9+、Node.js 24.x/26.x 及 Cursor SDK API key；Apple Silicon macOS 与 Linux 经主动测试，Windows 为尽力支持。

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
- 切换 Cursor Cloud 在远程分支提交、推送并开 PR
- 提供 plan 模式、fast 模式、用量估算与会话恢复等命令
- 可用 PI_CURSOR_NATIVE_TOOLS 控制原生工具与 MCP 工具开关

## 适用场景

- 在 Pi 会话中让 Cursor agent 审查当前代码检出并建议测试
- 在远程分支上启动云端 agent 并打开 pull request
- 分离查看 Cursor 计费用量与 Pi 上下文用量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run a Cursor agent from Pi. By default, the agent works in your local checkout, sends model requests to Cursor, and 
> L5: A local Cursor agent connects to Pi, uses Cursor tools, and calls Pi extension tools through a bridge.

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-27", "2026-12-30"]
    y-axis "stars" 355 --> 359
    line [356, 357, 358, 358]
```

2026-12-01 356 → 2026-12-30 358（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d49b3378dae2` · [字段定义](../../DATASET.md)*
