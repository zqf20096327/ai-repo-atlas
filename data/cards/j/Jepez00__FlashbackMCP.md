# Jepez00/FlashbackMCP

⭐ 23 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Jepez00/FlashbackMCP) · 个人维护

**通过 MCP 让 AI 助手操控 Minecraft Flashback 回放剪辑与视频导出**

本仓库提供 Node.js 实现的本地 MCP 服务器（.mjs 单文件，无 npm 依赖），向 MCP 兼容的本地 AI 客户端暴露 22 个工具，用于控制 Flashback 回放播放、镜头定位、时间线与关键帧编辑、镜头路径动画，以及 PNG 截图预览和视频导出；需配套安装 Fabric mod 与游戏同机同用户运行，模型与账号由用户的 AI 客户端管理。支持 Codex CLI、Claude Code/Desktop、Cursor、Gemini CLI、VS Code 等客户端的配置生成命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个工具覆盖回放控制、镜头、时间线、特效与录制导出
- 单文件 .mjs 服务器，无需 npm install 或构建步骤
- --print-config 为多种 MCP 客户端生成含绝对路径的配置
- mod 通过 ~/.flashback-mcp/bridge.json 自动发现连接，无需手动配端口/token

## 适用场景

- 用自然语言让 AI 助手剪辑 Minecraft 回放并设计镜头动画
- 把游戏录像一键导出为成品视频用于创作发布
- 在 AI 客户端中预览帧截图确认镜头效果

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: Flashback MCP connects an AI assistant to Flashback, the Minecraft replay editor. Describe the shot you want, inspe
> L21: This repository contains the **Node.js MCP server**. Install the companion Flashback MCP Fabric mod in Minecraft to

## 星数曲线

```mermaid
xychart-beta
    title "Jepez00/FlashbackMCP 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 24
    line [5, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 21, 23, 23]
```

2026-12-03 5 → 2027-01-01 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1464f268bcc2` · [字段定义](../../DATASET.md)*
