# GentlemanHu/Tabby-MCP

⭐ 83 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/GentlemanHu/Tabby-MCP) · [官网](https://www.npmjs.com/package/tabby-mcp-server) · 个人维护

**给 Tabby 终端装 MCP 服务器：让 AI 助手安全操控终端与文件**

以 Tabby 插件形式提供的 MCP 服务器，向 AI 客户端暴露 37 个工具：终端命令执行与交互输入、标签页/分屏管理、Profile 与 SSH 快速连接、12 个 SFTP 远程文件操作。安全机制包括 Pair Programming 审批对话框（2 分钟超时自动拒绝）、默认仅绑定 127.0.0.1、非回环地址强制 API key 认证（SHA-256 存储）、完整日志。支持 Streamable HTTP 与 SSE 端点，不支持 SSE 的客户端可用 STDIO 桥接。预发布阶段，OSC 133 与模板模式尚未在真实系统测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 37 个 MCP 工具：终端控制（10）、标签管理（11）、Profile（4）、SFTP（12）
- Pair Programming 模式对命令执行与敏感 SFTP 操作做审批对话框
- 默认回环绑定，非回环地址强制 Bearer API key 认证
- 支持 bash/zsh/fish/PowerShell/cmd 及路由器等 raw 模式的自动检测

## 适用场景

- 让 Cursor/Claude Desktop 等 AI 客户端在 Tabby 中代为执行命令
- 通过 AI 完成 SSH 远程文件的读写与上传下载
- 多标签/分屏终端环境下的自动化运维操作

## 场景标签

 · 领域:开发者工具/终端集成

## 证据(README 行号)

> L13: **A Comprehensive MCP Server Plugin for Tabby Terminal**
> L19: > 🚀 **Tabby-MCP** is a powerful plugin for Tabby Terminal, bridging the gap between AI agents and your terminal env

## 星数曲线

```mermaid
xychart-beta
    title "GentlemanHu/Tabby-MCP 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 72 --> 84
    line [73, 74, 75, 76, 77, 78, 79, 81, 83, 83]
```

2026-11-12 73 → 2026-12-11 83（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b3e6ab3ba3ce` · [字段定义](../../DATASET.md)*
