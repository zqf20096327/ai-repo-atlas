# fitchmultz/pi-cursor-sdk

⭐ 357 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**让 Pi 用户在本地或 Cursor Cloud 运行 Cursor agent 的扩展**

pi-cursor-sdk 是 Pi 的扩展包：在 Pi 会话中启动 Cursor agent，默认在本地代码检出中工作，模型请求发送给 Cursor，并通过桥接调用 Pi 扩展工具；也可切换到 Cursor Cloud 在远端分支工作并提交 pull request。提供本地/云端运行时切换、模型切换与思考级别设置、会话恢复重连、用量查看与调试开关。需要 Pi 1.9+、Node.js 24.x/26.x 特定版本及 Cursor SDK API key；Apple Silicon macOS 与 Linux 为主要测试平台。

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

- 本地模式：Cursor agent 连接 Pi 并经桥接调用 Pi 扩展工具
- 云端模式：/cursor-runtime cloud 切换到 Cursor Cloud，可提交、推送并开 PR
- 支持模型切换、上下文窗口/思考级别/速度选择与计划模式
- 会话重开后尝试重连本地 agent，失败则从 transcript 重建

## 适用场景

- 在 Pi 会话里让 Cursor agent 审查本地改动并建议 PR 前要跑的测试
- 在远端分支用 Cursor Cloud 开 PR 而不占用本地环境
- 按需查看 Cursor 计费用量与 Pi 上下文用量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run a Cursor agent from Pi. By default, the agent works in your local checkout, sends model requests to Cursor, and 
> L5: A local Cursor agent connects to Pi, uses Cursor tools, and calls Pi extension tools through a bridge.
> L12: pi install npm:pi-cursor-sdk

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-26"]
    y-axis "stars" 354 --> 358
    line [355, 356, 357, 357]
```

2026-11-27 355 → 2026-12-26 357（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dff6971549df` · [字段定义](../../DATASET.md)*
