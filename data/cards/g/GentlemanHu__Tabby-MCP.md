# GentlemanHu/Tabby-MCP

⭐ 91 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/GentlemanHu/Tabby-MCP) · [官网](https://www.npmjs.com/package/tabby-mcp-server) · 个人维护 · 中文 README

**给 AI 助手提供 Tabby 终端完整控制能力的 MCP 服务器插件**

以 Tabby 终端插件形式实现的 MCP 服务器，通过 Streamable HTTP 在本机 3001 端口对外提供 37 个 MCP 工具，覆盖终端命令执行与会话管理、标签页/分屏管理、SSH 配置与快速连接、以及 12 个 SFTP 文件读写与传输工具。安全机制包括 Pair Programming 模式下的非阻塞审批对话框（2 分钟超时自动拒绝）、默认仅绑定 127.0.0.1、Host/Origin 校验、可选 API key 认证（SHA-256 存储）。安装支持 Tabby 插件管理器、免 Node.js 安装脚本和源码构建三种方式。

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

- 37 个 MCP 工具：终端控制（10）、标签管理（11）、配置文件管理（4）、SFTP（12）
- Streamable HTTP 端点兼容 2026-07-28 与 2024-11-05 起的多代 MCP 协议，支持多客户端同时连接
- Pair Programming 审批模式、默认 loopback 绑定、API key 认证等安全机制
- 提供 STDIO bridge 以兼容 Claude Desktop 等仅支持 STDIO 的客户端

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端在本地终端中执行命令并读取输出
- 通过 AI 在远程服务器上进行 SFTP 文件读写与上传下载
- 让 AI 助手管理 Tabby 标签页、分屏与 SSH 配置文件连接

## 场景标签

 · 领域:开发者工具/终端集成

## 证据(README 行号)

> L13: **A Comprehensive MCP Server Plugin for Tabby Terminal**
> L19: > 🚀 **Tabby-MCP** is a powerful plugin for Tabby Terminal, bridging the gap between AI agents and your terminal env
> L144: Tabby MCP serves MCP over **Streamable HTTP** at `http://127.0.0.1:3001/mcp`. The endpoint speaks both protocol ge

## 星数曲线

```mermaid
xychart-beta
    title "GentlemanHu/Tabby-MCP 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 75 --> 92
    line [76, 77, 78, 79, 81, 83, 84, 85, 87, 88, 89, 90, 91, 91]
```

2026-11-27 76 → 2026-12-26 91（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c18ab1da1656` · [字段定义](../../DATASET.md)*
