# fitchmultz/pi-cursor-sdk

⭐ 357 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/fitchmultz/pi-cursor-sdk) · 个人维护

**让 Pi 终端代理在会话中运行 Cursor SDK 代理的扩展**

pi-cursor-sdk 是 Pi 编码代理的扩展包：在本地运行 Cursor SDK 代理，将 Cursor 模型接入 Pi 的终端界面。提供 cursor/ 前缀的模型选择、thinking 级别控制、fast/plan 模式切换、当前请求图片输入，以及通过本地 MCP 桥将 Pi 扩展工具暴露给 Cursor 代理。本地运行为默认，可选切换 Cursor Cloud。需要 Node.js、Pi 与 Cursor SDK API key，支持 macOS（Apple Silicon）、Linux 及 Android（Termux）部分功能，Windows 为尽力支持。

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

- 在 Pi 终端 UI 中使用 Cursor 模型（cursor/ 前缀选择）
- 本地 MCP 桥将 Pi 扩展工具暴露为 pi__* 工具
- 支持 thinking 级别、fast/slow、plan/agent 模式与图片输入
- 本地与 Cursor Cloud 双运行时，/cursor-usage 查询计费数据

## 适用场景

- 在 Pi 会话中通过 Cursor SDK 调用模型完成编码任务
- 将 Pi 已安装的扩展工具桥接给 Cursor 代理使用
- 导出 Cursor 用量数据做计费核对

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Use Cursor models in Pi's terminal UI. `pi-cursor-sdk` runs Cursor's SDK agent and connects it to Pi sessions and ex
> L5: Pi connects to a local Cursor SDK agent through pi-cursor-sdk. The agent uses Cursor tools and a bridge to Pi tools.

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-cursor-sdk 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-16"]
    y-axis "stars" 352 --> 358
    line [353, 355, 354, 355, 356, 357, 357]
```

2026-11-17 353 → 2026-12-16 357（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0f0b42b4178b` · [字段定义](../../DATASET.md)*
