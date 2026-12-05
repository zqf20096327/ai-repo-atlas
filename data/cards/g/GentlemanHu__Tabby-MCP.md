# GentlemanHu/Tabby-MCP

⭐ 79 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/GentlemanHu/Tabby-MCP) · [官网](https://www.npmjs.com/package/tabby-mcp-server) · 个人维护

**把 AI 助手接入 Tabby 终端的 MCP 插件：37 个工具控制终端与 SFTP**

以 Tabby 终端插件形式提供的 MCP server，通过标准化 MCP 接口向 AI 客户端暴露 37 个工具：终端命令执行与输出捕获、交互式输入、标签页/分屏管理、配置文件与 SSH 快速连接、以及 12 个 SFTP 文件操作与传输工具。安全机制包括 Pair Programming 模式的非阻塞确认对话框（两分钟超时自动拒绝）、默认仅绑定 127.0.0.1、非回环地址强制 API key 认证（SHA-256 哈希存储）、完整日志。支持 Streamable HTTP 与 STDIO 两种接入模式，源码在 macOS 开发并测试，Windows/Linux 未经验证。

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

- 37 个 MCP 工具覆盖命令执行、标签页管理、配置文件/SSH、SFTP
- Pair Programming 确认对话框与 API key（SHA-256）认证等安全机制
- 提供 Streamable HTTP（Cursor/Windsurf/Cline）与 STDIO（Claude Desktop/VS Code）两种接入模式
- SFTP 支持同步/异步传输与进度查询

## 适用场景

- 让 AI 客户端代为在终端执行命令并读取输出
- 通过 AI 管理 Tabby 的标签页、分屏与 SSH 配置
- 在远程服务器上进行 AI 辅助的文件读写与传输

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **A Comprehensive MCP Server Plugin for Tabby Terminal**
> L19: > 🚀 **Tabby-MCP** is a powerful plugin for Tabby Terminal, bridging the gap between AI agents and your terminal env
> L60: > **Safety model (v1.8.0):** Pair Programming Mode gates `exec_command`, `send_input`, keyboard-interactive authent

## 星数曲线

```mermaid
xychart-beta
    title "GentlemanHu/Tabby-MCP 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 67 --> 80
    line [72, 68, 72, 73, 74, 75, 76, 77, 78, 79, 79]
```

2026-11-02 72 → 2026-12-05 79（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5ffa9e97975d` · [字段定义](../../DATASET.md)*
