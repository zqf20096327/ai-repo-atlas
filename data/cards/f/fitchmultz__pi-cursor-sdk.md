# fitchmultz/pi-cursor-sdk

⭐ 357 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**在 Pi 中运行 Cursor agent 的桥接扩展，支持本地或云端**

一个 Pi 扩展包：在 Pi 会话中启动 Cursor agent，本地模式下 agent 在当前 checkout 工作、模型请求发送给 Cursor，并可通过桥接调用 Pi 扩展工具；可切换到 Cursor Cloud 在远程分支工作并提交 pull request。提供 plan/agent 模式切换、fast mode、用量估算、会话恢复、工具控制等命令。需 Pi 1.9+、Node.js 24.x/26.x 指定版本及 Cursor SDK API key。Apple Silicon 与 Linux 为主要测试平台，Windows 为尽力支持。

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

- 本地模式在当前 checkout 运行 Cursor agent 并桥接 Pi 扩展工具
- Cloud 模式在远程分支提交、推送并开启 pull request
- 提供 plan/fast 模式、用量估算与会话恢复等管理命令
- 通过 PI_CURSOR_NATIVE_TOOLS 环境变量控制本地原生工具

## 适用场景

- 在 Pi 编码会话中调用 Cursor agent 完成代码审查
- 让 agent 在远程云端处理分支并直接开 PR
- 限制 Cursor 原生工具、仅允许 MCP 工具的本地工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run a Cursor agent from Pi. By default, the agent works in your local checkout, sends model requests to Cursor, and 
> L5: A local Cursor agent connects to Pi, uses Cursor tools, and calls Pi extension tools through a bridge.

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-17"]
    y-axis "stars" 352 --> 358
    line [353, 355, 354, 355, 356, 357, 357]
```

2026-11-18 353 → 2026-12-17 357（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe232a75ef79` · [字段定义](../../DATASET.md)*
