# IvanMurzak/GameDev-MCP-Server

⭐ 28 · C# · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/IvanMurzak/GameDev-MCP-Server) · [官网](https://ai-game.dev) · 个人维护

**连接 AI 代理与 Unity/Godot/Unreal 编辑器插件的 MCP 服务器**

作为 Unity-MCP、Godot-MCP 和 Unreal-MCP 三个编辑器插件共用的 Model Context Protocol 服务器，以 ASP.NET Core 宿主封装 NuGet 包 com.IvanMurzak.McpPlugin.Server。AI 代理通过 stdio 或 streamable HTTP 以 MCP 协议接入，服务器经 SignalR 将工具、提示与资源调用转发到引擎插件。支持 none/token/oauth 三种认证模式、7 个平台可执行文件、Docker 镜像与 .NET 全局工具安装；可用 REDIS_URL 让 HTTP 会话跨重启保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一服务器二进制同时服务 Unity、Godot、Unreal 三个引擎插件
- stdio 与 streamable HTTP 两种传输方式，支持 token/oauth 认证
- 提供 7 平台可执行文件、Docker 镜像与 .NET 全局工具
- configure --agent 命令可生成指定的客户端配置

## 适用场景

- 让 AI 代理通过 MCP 操作游戏引擎编辑器
- 在 Docker 或独立服务器上托管 MCP 服务
- 为多个引擎插件复用同一套 MCP 服务器部署

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **GameDev MCP Server** is the one Model Context Protocol server behind the Unity-MCP, Godot-MCP and Unreal-MCP plugi
> L7: An AI agent talks MCP over stdio or streamable HTTP to gamedev-mcp-server, which forwards each call over SignalR to 

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/GameDev-MCP-Server 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-27 22 → 2026-12-26 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1235d0297759` · [字段定义](../../DATASET.md)*
