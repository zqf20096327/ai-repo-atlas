# youichi-uda/godot-mcp-pro

⭐ 657 · GDScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护

**MCP 服务器+Godot 4 插件：让 AI 助手构建场景、写脚本、试玩游戏**

面向 Godot 4.4+ 的 MCP 服务器与编辑器插件组合：AI 助手可在打开的编辑器中创建场景与节点、读写 GDScript/C#、启动游戏并用模拟输入试玩、读取截图与错误日志并修复问题。免费版提供 63 个工具，覆盖场景、脚本、tilemap、动画、输入模拟等；带 History 撤销面板与连接诊断命令。通过 setup 脚本安装到项目并写入 MCP 客户端配置，服务器本地运行、仅监听本机。另有 $15 一次性付费完整版，含 208 个工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个免费工具覆盖场景/节点/脚本/输入模拟/错误读取
- History 面板记录 AI 改动并支持文件级回滚
- check_connection 与 setup.cmd doctor 诊断连接问题
- 服务器本地运行，无账号无遥测，支持多个客户端并发

## 适用场景

- 让 AI 助手在 Godot 中搭建关卡并自动试玩验证
- 让 AI 读取编辑器报错并修复脚本与场景
- 多客户端（Claude Code/Cursor 等）同时连接同一编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A free MCP server and editor plugin for Godot 4.4 and later. Your AI assistant works in the Godot editor you have op
> L9: - Works with Claude Code, Codex, Claude Desktop, Cursor, VS Code, Antigravity, Gemini CLI, Windsurf, Junie, OpenCode
> L97: How it works: the client starts the server (stdio). The server listens on the first free port from 6505 to 6509 on 

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19"]
    y-axis "stars" 646 --> 659
    line [647, 648, 649, 650, 651, 650, 649, 650, 652, 653, 656, 658, 657]
```

2026-11-20 647 → 2026-12-19 657（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `be73903319c8` · [字段定义](../../DATASET.md)*
