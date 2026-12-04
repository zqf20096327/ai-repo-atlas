# MoonshotAI/kimi-code

⭐ 8,352 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/MoonshotAI/kimi-code) · [官网](https://www.kimi.com/code/docs/) · 组织维护 · 中文 README

**终端内运行的 AI 编码 agent CLI，连接 Kimi 模型**

Kimi Code CLI 是运行在终端中的 AI 编码 agent：可读取与编辑代码、执行 shell 命令、搜索文件、抓取网页，并根据执行反馈决定下一步操作。默认对接 Moonshot AI 的 Kimi 模型，也可配置为其他兼容 provider。以单二进制分发，一条命令安装且无需 Node.js；提供专用 TUI、视频输入、对话式 MCP 配置、插件市场、内置子 agent 与生命周期钩子，并通过 ACP 协议被 Zed、JetBrains 等编辑器驱动。开发参与需 Node.js ≥ 24.15.0 与 pnpm，采用 MIT 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制分发，一条命令安装，无需 Node.js
- 视频输入：屏幕录制/演示片段可直接进入对话由 agent 解读
- 对话式 MCP 配置（/mcp-config）与插件市场
- ACP 集成：Zed/JetBrains 可直接驱动 CLI 会话

## 适用场景

- 在终端中让 agent 读取、编辑代码并执行命令完成任务
- 在 Zed 或 JetBrains 中通过 ACP 驱动编码会话
- 将屏幕录制交给 agent 生成代码或转换任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: Kimi Code CLI is an AI coding agent that runs in your terminal — it can read and edit code, run shell commands, sea
> L55: - **Single-binary distribution.** Install with one command: no Node.js setup, PATH gymnastics, or global module con

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/kimi-code 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 7965 --> 8387
    line [8078, 8095, 8000, 8177, 8196, 8201, 8216, 8226, 8232, 8242, 8246, 8253, 8263, 8273, 8275, 8278, 8283, 8292, 8307, 8317, 8319, 8329, 8337, 8344, 8352]
```

2026-11-01 8,078 → 2026-12-04 8,352（+274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1b14e9891518` · [字段定义](../../DATASET.md)*
