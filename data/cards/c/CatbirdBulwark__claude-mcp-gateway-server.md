# CatbirdBulwark/claude-mcp-gateway-server

⭐ 10 · 推送 2026-12-09 · [GitHub](https://github.com/CatbirdBulwark/claude-mcp-gateway-server) · 个人维护

**把 Claude Pro 网页/桌面端接入本地文件与工具的 MCP 网关**

实现 Anthropic Model Context Protocol 的本地网关服务，供 Claude Pro 网页界面或桌面客户端调用本地环境：读取并分析本地目录文件、将本地终端脚本与编译器作为可执行工具注入给 LLM、连接本地数据库。通过下载预编译二进制运行守护进程，生成 mcp-config.json 配置块粘贴到 Claude Desktop 或浏览器扩展即可使用，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 MCP 协议，桥接 Claude Web/桌面端与本地环境
- 安全的本地文件系统访问，免复制粘贴读取深层目录
- 自动将本地终端脚本和编译器暴露为 LLM 可执行工具
- 提供预编译二进制下载，生成 mcp-config.json 配置

## 适用场景

- 让 Claude Pro 直接读写分析本地项目目录
- 把本地脚本和编译器暴露给 Claude 作为工具调用
- 将 Claude 桌面客户端接入本地数据库

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L7: 🚀 **Connect your local environment directly to Claude.** This lightweight, high-performance gateway implements Anthr
> L17: * 🌐 **Full MCP Compliance:** Seamlessly integrates with Claude's native developer tools and desktop configurations.

## 星数曲线

```mermaid
xychart-beta
    title "CatbirdBulwark/claude-mcp-gateway-server 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ccd69bd11586` · [字段定义](../../DATASET.md)*
