# KitionAI/kition

⭐ 750 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**16 种专业文件编辑器与 AI agent 共用的桌面工作区**

Kition 是一个桌面工作区，每类文件由对应 kit（编辑器）打开：视频时间线、动效、分层图像、表格、Word 文档、PDF、CAD、3D 场景等 16 种。kit 引擎用 Rust 编译为 WebAssembly 在 Web Worker 中运行。AI agent 通过 Kit Harness Protocol 驱动同一引擎，用与用户相同的命令读写文件、预览并运行检查，可在草稿中工作且冲突写入会被拒绝。当前为 beta，桌面安装包尚未发布，需从源码运行；另提供 SDK 与 kition CLI 供 MCP 客户端独立使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 种文件类型各有专用编辑器（kit），引擎为 Rust 编译的 WebAssembly
- agent 通过 kit 工具读写文件、预览结果并运行检查，支持草稿审阅
- kition CLI 提供 MCP server，Claude Code/Codex/Cursor 等客户端无需本应用即可使用 kit
- 无使用数据收集的隐私声明

## 适用场景

- 在一个工作区内编辑视频、表格、文档、CAD 等多种文件
- 让 agent 按草稿模式代为编辑文件并人工审阅后保存
- 通过 MCP 客户端在自己的 agent 流程中调用 kit 编辑能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Notes, tables, boards and professional editors in one desktop workspace, edited by you and your agent.
> L28: Kition is a desktop workspace where every file opens in a real editor, and an AI agent works on
> L85: Claude Code, Codex, Cursor and any other MCP client can use the kits without the app, through

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 495 --> 773
    line [551, 560, 568, 518, 612, 628, 631, 636, 645, 647, 651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750]
```

2026-10-31 551 → 2026-12-03 750（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `a2fc92b81be0` · [字段定义](../../DATASET.md)*
