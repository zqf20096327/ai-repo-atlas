# GentlemanHu/Tabby-MCP

⭐ 89 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/GentlemanHu/Tabby-MCP) · [官网](https://www.npmjs.com/package/tabby-mcp-server) · 个人维护 · 中文 README

**为 Tabby 终端提供 MCP 接口的插件：让 AI 客户端控制终端**

作为 Tabby 终端的插件运行，通过 Streamable HTTP 在 127.0.0.1:3001 提供 MCP 服务，向 AI 客户端暴露 37 个工具：终端命令执行与交互输入、标签页与分屏管理、配置文件与 SSH 快连、SFTP 文件读写与上传下载。安全机制包括 Pair Programming 模式的非阻塞审批对话框（两分钟超时自动拒绝）、默认仅绑定环回地址、Host/Origin 校验、非环回绑定时强制 API key 认证。可通过 Tabby 插件管理器、安装脚本或源码构建安装。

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

- 37 个 MCP 工具：终端控制、标签管理、Profile/SSH、SFTP 四类
- 同时支持新旧两代 MCP 协议的 Streamable HTTP 端点，多客户端并行会话
- Pair Programming 审批模式与 API key 认证（SHA-256 存储）
- 支持 SFTP 同步/异步传输与传输进度查询

## 适用场景

- 让 Claude Code / Cursor 等 AI 客户端执行终端命令并读取输出
- 通过 AI 助手管理远程服务器文件（SFTP 上传下载）
- 在本地保持 AI 操作终端的审批确认与日志审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **A Comprehensive MCP Server Plugin for Tabby Terminal**
> L19: > 🚀 **Tabby-MCP** is a powerful plugin for Tabby Terminal, bridging the gap between AI agents and your terminal env
> L133: Tabby MCP serves MCP over **Streamable HTTP** at `http://127.0.0.1:3001/mcp`. The endpoint speaks both protocol ge

## 星数曲线

```mermaid
xychart-beta
    title "GentlemanHu/Tabby-MCP 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 75 --> 90
    line [76, 77, 78, 79, 81, 83, 84, 85, 87, 88, 89, 89]
```

2026-11-24 76 → 2026-12-23 89（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b92ed1a4d8fa` · [字段定义](../../DATASET.md)*
