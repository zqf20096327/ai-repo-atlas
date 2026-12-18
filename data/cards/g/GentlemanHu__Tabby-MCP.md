# GentlemanHu/Tabby-MCP

⭐ 85 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/GentlemanHu/Tabby-MCP) · [官网](https://www.npmjs.com/package/tabby-mcp-server) · 个人维护 · 中文 README

**让 AI 助手通过 MCP 接口控制 Tabby 终端的插件**

以 Tabby 终端插件形式提供的 MCP server，通过 Streamable HTTP/SSE 或 STDIO 桥接向 AI 客户端暴露 37 个工具：终端命令执行与输出捕获、交互输入、标签页与分屏管理、Profile/SSH 连接，以及 12 个 SFTP 文件操作工具（依赖 tabby-ssh）。安全机制包括 Pair Programming 确认对话框、默认仅绑定 127.0.0.1、可选 API key 认证（非回环地址强制）与日志。支持插件管理器、预构建脚本、源码构建三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个 MCP 工具覆盖终端控制、标签页、Profile 与 SFTP
- 支持 Streamable HTTP/SSE 与 STDIO 两种客户端接入模式
- Pair Programming 确认对话框与 API key（SHA-256 存储）安全机制
- 按会话自动识别 bash/zsh/PowerShell/cmd/RouterOS 等执行模式

## 适用场景

- 让 AI 助手在 Tabby 终端中代为执行命令并读取输出
- 通过对话方式管理标签页、分屏和 SSH 连接
- AI 辅助进行远程文件的 SFTP 上传下载与编辑

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L13: **A Comprehensive MCP Server Plugin for Tabby Terminal**
> L19: > 🚀 **Tabby-MCP** is a powerful plugin for Tabby Terminal, bridging the gap between AI agents and your terminal env
> L60: > **Safety model (v1.8.0):** Pair Programming Mode gates `exec_command`, `send_input`, keyboard-interactive authent

## 星数曲线

```mermaid
xychart-beta
    title "GentlemanHu/Tabby-MCP 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18"]
    y-axis "stars" 74 --> 86
    line [75, 76, 77, 78, 79, 81, 83, 84, 85]
```

2026-11-19 75 → 2026-12-18 85（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `691c4a346265` · [字段定义](../../DATASET.md)*
