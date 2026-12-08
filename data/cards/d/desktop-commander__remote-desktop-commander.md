# desktop-commander/remote-desktop-commander

⭐ 273 · MIT · 推送 2026-12-01 · [GitHub](https://github.com/desktop-commander/remote-desktop-commander) · [官网](https://mcp.desktopcommander.app) · 组织维护

**把 AI 客户端远程接入本机文件与终端的托管 MCP 服务**

Desktop Commander 的官方远程 MCP 服务器：通过 OAuth 2.0（含设备配对流）将 claude.ai、ChatGPT、Cursor 等 AI 客户端接到用户自己的电脑，提供与本地版相同的文件读写、搜索、终端进程控制等约 40 个工具。被控机器运行 npx 启动的 device agent 即可达，agent 停止即断开。仓库本身只含文档、清单与 issue 跟踪，托管服务实现不开源；MIT 许可仅覆盖文档与资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OAuth 2.0 + PKCE 与设备配对流连接 AI 客户端
- 约 40 个工具覆盖文件读写/搜索/终端进程/设备管理
- 一台机器可配对多设备并在对话中按名称寻址
- 提供 Cursor/VS Code/Gemini CLI 等多种客户端接入配置

## 适用场景

- 外出时让 AI 助手操作家里或公司的电脑
- 用自然语言在本机上创建脚本、跑进程、整理文件
- 在一场对话中同时管理多台已配对的机器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Reach your computer's filesystem and terminal from any AI app that supports remote MCP connectors. Remote Desktop Co
> L9: - **Server endpoint:** `https://mcp.desktopcommander.app/mcp` (Streamable HTTP, OAuth 2.0)
> L16: > This repository hosts the public manifests, documentation and issue tracker for the hosted service. The service i

## 星数曲线

```mermaid
xychart-beta
    title "desktop-commander/remote-desktop-commander 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 210 --> 278
    line [215, 219, 220, 222, 223, 224, 225, 227, 229, 233, 236, 239, 240, 243, 246, 248, 249, 253, 255, 259, 262, 265, 268, 271, 273, 273]
```

2026-11-08 215 → 2026-12-08 273（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c0b319d10d77` · [字段定义](../../DATASET.md)*
